# LVGL App Kit 学习笔记｜从一次温度设置读懂框架

第 1～8 项 · C / Linux · [LAK 0.1.0，源码 882d97f](https://github.com/LeanderPeng/lvgl_app_kit/tree/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed) · [LVGL 9.6.0](https://github.com/lvgl/lvgl/tree/80ca777e37a2b176770726a02e07a6fb79ef0b39)

> **先想一个问题。** 设置页从 26.0°C 调到 27.5°C，松手后立刻返回首页。设备稍后才回复。设置页已经销毁，谁还记得 27.5°C？再次打开设置页，屏幕应该显示什么？

投递成功后，应用模型保存请求值 `275`，队列或发送缓冲接手要传输的数据。设备回复匹配后，GUI 线程中的应用工作器更新模型。新页面在 `before_show` 读取模型。中途页面可以销毁，后续处理不依赖旧滑条或那次回调的地址。

**阅读路线**　初读先走第 1～3 节看页面，第 4～7 节追字节和线程，第 8 节看 Linux。排错直接翻到文末的“按现象查断点”。源码链接固定在本课版本，函数名也可在本地搜索。图用纯文本，整份 Markdown 可单独导入 Notion。

| 需要解决的问题 | 对应章节 | 可以动手验证的内容 |
| --- | --- | --- |
| 第一次接触这套框架，从哪儿开始？ | 0　快速运行、数据流、组装、C 基础 | PING/PONG、无页面接收、返回首页 |
| 用户松手后，275 经过谁？ | 1　Action 和确认状态 | 拖动滑条、修改预设 |
| 收到回复，为什么页面没有刷新？ | 2　事件分发 | 跟踪 consumed、历史页和重显 |
| 请求入队成功，为什么仍停在原页？ | 3　导航与异常 | 附录 A · 故意让新页创建失败 |
| 一帧分两次到，数组还绕了一圈怎么办？ | 4　字节环 | 附录 B · 手算并打印 r、w、used |
| 哪里复制数据，哪里只是借用地址？ | 5　帧队列与通道 | 手算容量 2 的 FIFO |
| GUI 为什么卡住，哪个线程能销毁队列？ | 6　线程与 GUI | 推演等待、唤醒、关闭和退出 |
| TX 空了为何对端仍收不全？ | 7　链路与故障恢复 | 附录 C · 一条 SET 分四轮写 |
| 更换硬件，该改哪一层？ | 8　Linux 移植 | 五道移植场景及答案 |

**复习方法**　每节先读问题，遮住表格的结果列，手写一次变量变化，再回源码找决定该结果的条件。文末依次是排错索引、18 道闭卷题及答案、三个可直接执行的实验。想核对原始记录时可看[项目验证记录](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/docs/validation.md)、[Action 专题](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/docs/action-practice.md)和[外部项目接入说明](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/docs/integration.md)。

## 0　先跑一次，再看数据经过哪里

### 0.1　最小运行路径

在 Linux 上进入 LAK 仓库根目录。需 CMake 3.16 及以上、C99/C++17 工具链、pthread 和已初始化的 LVGL 子模块。若缺少 `external/lvgl/CMakeLists.txt`，先执行 `git submodule update --init --recursive`。

```sh
cmake -S . -B build-headless -DLAK_BACKEND=HEADLESS -DLAK_BUILD_DEMO=ON -DLAK_BUILD_COMM_EXAMPLE=ON
cmake --build build-headless --target lak_comm_echo lak_demo -j 4
./build-headless/lak_comm_echo --fragment
./build-headless/lak_demo --tour --fragment --snapshot build-headless/tour.ppm
```

| 看什么 | 如何判断 |
| --- | --- |
| `lak_comm_echo` | 主机发出 PING，模拟设备解码并回 PONG，主机解码后打印 `Round trip complete.` |
| `lak_demo --tour` | 尚无页面就收到第一笔数据，首页隐藏时模型再次更新，返回首页显示最新温度，最后打印 `Layered walkthrough complete` |
| `--fragment` | 本地 socket 两端每次读写最多 2 字节，适合观察半帧与短写 |
| `--snapshot` | HEADLESS 输出 PPM。`--frames N` 限制主循环迭代次数，不能用它统计屏幕实际刷新次数 |

`--tour` 走的是**温度查询**。验证手动设置时，在有桌面和 SDL2 开发环境的机器上运行第 1 节的操作。两套示例各有自己的协议，PING/PONG 和温度命令都由示例定义。

### 0.2　数据流全图

```text
用户 → LVGL 控件 → View 产生 Action → Page 调用注入接口
                                           ↓
                                  应用 Worker → Service
                                           ↓
                            TX 通道〔一条条 comm_frame_t〕
                                           ↓
                              link 编码 → output → fd 写
                                           ↓
                                    设备处理并回复
                                           ↓
                         fd 读 → input 字节环 → link 解码
                                           ↓
                            RX 通道〔一条条 comm_frame_t〕
                                           ↓
                   GUI Worker 定时取帧 → 应用 receive → Model
                                                          ↓
屏幕 ← flush ← LVGL 绘制 ← View ← refresh_page ← 页面通知或重新显示
```

TX 表示本端发，RX 表示本端收。模拟设备也有自己的 TX/RX。主机 TX 的下一站是对端的接收链路。画在不同方框里的组件可以运行在同一线程。

| 读源码时想回答的问题 | 先从这里进 |
| --- | --- |
| 谁创建对象、连接回调、决定退出顺序？ | [demo_app_run](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/app/demo_app.c) |
| 控件值怎样变成命令？页面怎样恢复？ | [demo_view.c](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/presentation/views/demo_view.c)、[demo_pages.c](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/presentation/pages/demo_pages.c) |
| 谁决定接纳、确认、超时？谁持有状态？ | [demo_gui_worker.c](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/application/demo_gui_worker.c)、[demo_model.h](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/domain/demo_model.h) |
| 哪部分能跨产品复用？ | `include/lak` 与 `src` 管导航和 GUI 消息调度，`communication` 管通用通信，`ports/linux` 管 Linux 适配 |
| 产品特有规则放哪里？ | 参考 `examples/linux` 中的模型、页面、协议、设备初始化。新产品在自己的工程实现 |

[示例主循环](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/app/demo_app.c#L174) 在**一个线程**依次轮询两端链路、运行模拟设备、调用 `lv_timer_handler()`、检查业务超时，再按返回建议休眠 1～10 ms。使用 pthread 队列不会自动启动通信线程。独立通信线程的交接方式见第 6 节。

### 0.3　从 main 找到“到底是谁调用了这个函数”

以阅读回调为例。搜索函数定义只能找到它做什么。还要找它被赋给了哪个字段、谁读取这个字段、当时传入了哪个对象。示例中有两种 Worker，沿着类型追踪就不会混淆。

| 名称 | 对象与工作 | 没有当前页面时 |
| --- | --- | --- |
| `lak_gui_worker_t` | LAK 通用定时接收器。知道 RX、预算和一个处理函数，不解释温度 | 仍可取帧并调用 handler |
| `demo_gui_worker_t` | 产品工作器。持有通用接收器、模型、服务和通知回调，处理请求与应答 | 仍可更新模型 |
| `lak_comm_bridge_t` | 兼容旧接法，直接把帧转为页面事件 | 无当前页时不取帧。不要与上述 Worker 竞争同一条 RX |

拿 `receive` 做练习。先在产品的 `demo_gui_worker_init` 找到 `lak_gui_worker_init(&worker->receiver, rx, receive, worker, 5, 4)`。第三个参数传函数地址，第四个参数传实例地址。再去 [src/gui_worker.c](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/src/gui_worker.c)，找 `worker->handler = handler` 和 `worker->handler(worker->context, &frame)`。这样就能把两份源码接起来。即使全仓搜索 `receive(` 没找到直接调用，也不能断言它没执行。

**启动顺序。** [demo_app_run](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/app/demo_app.c#L148) 中的局部变量 `app` 在整个主循环和退出清理期间存在。这里把多个模块连起来，称为应用的组装入口。

1. 零初始化 app，调用 `lv_init`，创建显示、输入和时钟适配。
2. 创建本地连接、模拟设备，初始化 model、service。service 持有主机 TX 通道的地址。
3. 初始化导航器，给 `app.pages` 填入 model 指针、查询函数、设置函数及 `&app.worker`，注册页面定义。注册时没有创建任何业务页面。
4. 把主机 RX、model、service 交给应用 Worker，并注入 `model_changed` 和 `&app`。至此收发两条路径都已接好。
5. 发起首次查询。普通模式创建首页，`--tour` 则故意等模型收到第一笔数据才打开首页。两者都进入同一个主循环。
6. 退出时停止调度，按对象仍可能访问谁的顺序拆开依赖。详见第 8 节。

**本次运行对照。** 复习时用现有 Linux HEADLESS 构建跑过普通和分段 PING/PONG、分段巡演，均正常退出。巡演两次温度为 251、252，对应模型修订号 2、4。返回首页报告 252，生成 800 × 480 的 P6 图像。每次查询开始、收到结果各会增加一次 revision，所以两次查询一共增加四次。这里没有真机串口或触摸屏参与。

### 0.4　先补齐四个 C 语言判断

**① 指针变量、指向的对象、函数返回值分别看。** 假定 malloc 成功，分配到的地址用 0x2000 表示。这个数字只用来推演。

```c
#include <stdio.h>
#include <stdlib.h>

int *make_value(void)
{
    int *p = malloc(sizeof *p);
    if (!p) return NULL;
    *p = 275;
    return p;
}

int main(void)
{
    int *result = make_value();
    if (!result) return 1;
    printf("%d\n", *result);
    free(result);
    return 0;
}
```

`p` 的值是地址 0x2000，`*p` 的值是 275。执行 `return p` 后，调用者把地址保存在 `result`。局部变量 p 消失，分配的内存仍在，本例约定由调用者释放。仅凭函数返回指针还不能判断所有权，要读接口约定。若把函数里的 `return p` 改成 `return NULL`，调用者收到的就是 NULL。如果这是失败分支且没有其他所有者，先 `free(p)` 再返回。若先 free 再把 p 交出去，调用者解引用已失效的地址会产生未定义行为。

**② 赋值做了哪种复制？** 每次看到等号，先看两边类型。

| 表达式 | 复制了什么 | 原对象变化后 |
| --- | --- | --- |
| `int b = a` | 一个整数值 | 改 a 不会改 b |
| `int *q = p` | 地址 | 改 p 本身不会改 q；通过 q 写入会改变两者原先共同指向的对象 |
| `slot = *frame` | 一个结构体的值，包含结构体内嵌的数组 | 本例改原帧不影响队列副本。若别的结构体含指针字段，赋值只复制该字段的地址 |
| `channel->context = queue` | 后端对象地址 | queue 必须一直有效；把 channel 改成 static 也不能延长局部 queue 的寿命 |
| `transport->fd = fd` | 文件描述符的整数编号 | 修改变量不关闭设备；关闭资源也不会替所有变量改值 |

**③ 从 `->` 读对象关系。** `view->context` 等价于 `(*view).context`。`state->context->model` 可拆成“页面状态 → 组装时交给它的上下文 → 应用模型”。一个 `void *` 只携带地址，接收端必须按绑定时的真实类型解释它。

**④ 区分三种动作。** `lv_tick_set_cb(lak_linux_tick_ms)` 登记取时间的函数地址；`lak_linux_tick_ms()` 立即取时间；`lv_timer_handler()` 检查到期定时器并执行回调。类似地，设置 flush 回调、调用 flush、报告 flush 完成也分三个时刻。

**读代码的固定做法。** 在纸上分三栏写“当前变量的值”“它指向或代表的资源是否仍有效”“现在执行到哪一行”。遇到 `if (!p)` 先代入 p 的实际值。遇到 `return` 立刻回到调用点，只把 return 后的结果代入，跳过本函数剩余语句。第 8 节的触摸初始化失败正好能练习这一步。

## 1　Action 实战｜把 27.5°C 从滑条送到服务

### 1.1　先分清三个数

假设上一次确认值是 260，实测值是 251。单位都是 0.1°C。示例允许的目标范围是 160～300。

| 操作完成到哪一步 | 选择值或请求值 | 已确认目标 | 实测值 |
| --- | --- | --- | --- |
| 拖动到 27.5°C，尚未松手 | View 预览 275 | 260 | 251 |
| 松手，服务成功投递 | `requested_target_tenths = 275`，等待设置确认 | 260 | 251 |
| 写完 `SET:275\n` | 仍等待确认 | 260 | 251 |
| 收到匹配的 `TARGET:275\n` | 结束等待 | 275 | 251 |

`target_temperature_tenths` 要结合 `has_target_temperature` 判断。还没有确认值时，示例显示 `Confirmed: --.- C`，滑条可先显示默认选择 250。`temperature_tenths` 表示实测温度，由查询回复更新。

### 1.2　沿着一条调用链跟踪函数和实例

```text
LV_EVENT_VALUE_CHANGED → slider_event → 更新 Selection，返回
LV_EVENT_RELEASED      → slider_event → 取 lv_slider_get_value() 得 275
  → view->action(view->context, &action)              即 page_action(state, &action)
  → state->context->set_target_temperature(command_context, 275)
  → demo_app.c 的 set_target_temperature(&app.worker, 275)
  → demo_gui_worker_set_target_temperature           检查范围及单请求限制
  → demo_service_set_target_temperature              构造局部 frame
  → demo_protocol_make_set_target → comm_frame_channel_push(tx, &frame, 0)
```

[控件回调](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/presentation/views/demo_view.c#L69) 把输入翻译成动作。[页面](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/presentation/pages/demo_pages.c#L50) 调用注入的函数指针。[应用入口](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/app/demo_app.c#L158) 把函数与实例连起来。[服务](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/application/demo_service.c) 投递消息。预设按钮经 `button_clicked` 构造同一种 Action。

```c
demo_view_action_t action = {DEMO_VIEW_SET_TARGET_TEMPERATURE, value};
if (view->action) view->action(view->context, &action);
```

**函数指针决定执行哪段代码，context 决定操作哪个实例。**

| 名称 | 实际指向 | 可以用到什么时候 |
| --- | --- | --- |
| `&action` | 当前控件回调的局部结构体 | 仅借给本次同步调用。需要延后使用就复制字段 |
| `view->context` | 这一页的 `demo_page_state_t` | View 及其回调仍可能使用时，state 必须有效 |
| `state->context` | `&app.pages` | 应覆盖所有相关页面的生命周期 |
| `command_context` | `&app.worker` | 应覆盖页面提交命令的时间 |
| `button_binding_t` | 嵌在 View 中，包含动作和值 | 控件删除之后才能释放持有绑定的 View |

**动手题**　把预设从 26°C 改为 28°C，需要改什么？修改 View 的按钮文案和 binding 的 `temperature_tenths` 为 280。`view->context` 仍指向页面状态。增加旋钮或数字键盘时，只要产生同一动作，页面下游无需识别设备类型。

### 1.3　回包后才有确认值

[模拟设备](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/simulation/demo_device.c) 解析 `SET`、保存目标并回复 `TARGET`。主机 GUI Worker 从 RX 取帧，[应用 receive](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/application/demo_gui_worker.c#L10) 检查 `request_pending`、`pending_kind`、消息类型和值。匹配后执行 `demo_model_target_received → changed → model_changed → demo_pages_notify`。

- 查询与设置共用一个待处理名额。非法范围或已有请求时直接拒绝。TX 投递失败会记录失败，保留旧确认值。
- 等待 275 时收到 `TEMP:275\n` 或 `TARGET:280\n`，都不能结束这次等待。示例在 2 秒超时后标记失败，保留旧确认值。超时只能证明本地未及时获得匹配确认。
- 该协议没有事务序号。连续两次设置相同值时，仅凭类型和值无法区分迟到的旧回复。
- 返回首页的命令真正执行后，设置页、View、控件和 state 可以销毁。已入队的消息按值保存，模型仍归 app。重新进入时，若还在等设置确认，显示请求值；否则使用确认值或默认值。

**运行验证**　进入 `Pages`，把滑条拖到 27.5°C 并松手，等待确认，再按 `Set 26 C`。比较日志中的 `Set target queued` 和 `Target confirmed`，核对先后顺序与数值。课上模拟指针驱动真实滑条，5 次数值变化、1 次松开，只产生 1 次参数为 275 的 Action。

```sh
cmake -S . -B build-sdl -DLAK_BACKEND=SDL -DLAK_BUILD_DEMO=ON
cmake --build build-sdl --target lak_demo -j 4
./build-sdl/lak_demo --fragment
```

## 2　GUI 事件分发｜谁收到，在哪里停

### 2.1　先看变量类型

| 类型 | 代表什么 | 谁处理 |
| --- | --- | --- |
| `lv_event_t` | 控件按下、松开、数值改变等 LVGL 事件 | 控件事件回调，如 `slider_event` |
| `demo_view_action_t` | 用户希望设置目标温度 275 | 页面 `page_action` |
| `lak_nav_action_t` | 入栈、返回、替换等导航操作 | 导航请求队列及执行器 |
| `lak_event_t` | 应用显式分发的框架事件，如模型变更 | 过滤器和页面的 `event` 回调 |

一条触摸输入不会自动经过 LAK 的所有过滤器。先找是谁调用了 [lak_nav_dispatch](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/src/navigation.c)，以及传进去的第三个参数。

```text
system_filter → overlay_filter → 当前页 → 较新的历史页 → 更早的历史页
       每一步先检查 consumed              只有 through_history 为 true 才继续
```

**推演**　栈从底到顶为 A、B、C。假设每层都注册了回调。

| 条件 | 实际收到事件的顺序 |
| --- | --- |
| 系统过滤器消费 | 系统 |
| 浮层消费，即使允许进入历史页 | 系统 → 浮层 |
| 两个过滤器放行，C 未消费，`through_history=false` | 系统 → 浮层 → C |
| 允许进入历史页，C 未消费，B 消费 | 系统 → 浮层 → C → B |

`lak_nav_dispatch` 正常结束时返回 `event->consumed`。无人消费也可能已经执行了多个回调。参数无效或导航器正忙也会返回 `false`。过滤器只提供处理机会，浮层 UI 由项目构建。

[示例通知](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/presentation/pages/demo_pages.c) 先判断是否有当前页，再发送 `DEMO_EVENT_MODEL_CHANGED`，第三个参数为 `false`。`page_event` 调用 `refresh_page` 后标记已消费。事件本身没有携带温度，页面从模型取值。没有当前页时跳过通知，模型已经更新。

### 2.2　通知被拦截，数值会回滚吗？

假设旧画面显示 26.0°C，模型已确认 27.5°C，浮层消费了通知。旧控件可能仍是 26.0°C，模型仍是 27.5°C。关闭浮层未必触发导航的 `before_show`。若关闭后必须立即同步，由应用安排刷新或重新通知。页面再次经导航显示时，注册的 `before_show = refresh_page` 会读取完整模型。

查日志时还要看另一条路径。`page_action` 调用查询或设置接口后也会直接执行一次 `refresh_page`，因此拦住一条通知并不代表所有刷新路径都中断。调试时区分“提交当下的刷新”和“设备确认后的刷新”。

### 2.3　事件带参数时，复制值还是保存地址？

下面是用于练习的事件，与示例里的无载荷通知分开。发送端和接收端已约定载荷为 `int32_t`，接收端的 `saved_target` 是一个整数成员。

```c
/* 发送端，target 为局部变量 */
int32_t target = 275;
lak_event_t event = {.id = MY_TARGET_EVENT, .data = &target, .size = sizeof(target)};
lak_nav_dispatch(nav, &event, false);
```

```c
/* 接收端，event 在此处是指针 */
if (event->id == MY_TARGET_EVENT && event->data &&
    event->size == sizeof(state->saved_target)) {
    memcpy(&state->saved_target, event->data, sizeof(state->saved_target));
    event->consumed = true;
}
```

`sizeof(target)` 给出整数占用的字节数。`sizeof(&target)` 给出指针大小，两者即使碰巧相等，含义也不同。`memcpy` 把这几个字节写入页面自己的字段。发送方随后把局部变量改成 280，已保存的值仍是 275。若需要跨页面销毁保留数据，选择寿命更长的 Model。

## 3　导航边界｜从一次 PUSH 失败查起

[接口与容量](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/include/lak/navigation.h) · [执行与销毁](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/src/navigation.c) · [页面自己的 create / destroy](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/presentation/pages/demo_pages.c)

### 3.1　分清注册表、命令队列和历史栈

| 容器 | 默认容量 | 装的是什么 | 满了在哪里暴露 |
| --- | --- | --- | --- |
| 注册表 `definitions` | 16 | 按 ID 查找的定义，按值复制，context 仍为借用指针 | 注册新定义时 |
| 命令队列 `commands` | 8 | 等待处理的动作与目标 ID | `lak_nav_request` |
| 历史栈 `stack` | 8 | 已创建的页面实例，栈顶为当前页 | 执行需要新增深度的命令时 |

`request` 先检查参数和所需目标是否已注册，再把命令放入队列。成功只表示排队。通常导航定时器每 5 ms 获得一次处理机会，每次 `process` 最多执行一条。它先出队、再执行、写 `last_result`、调用可选的 `done`，最后解除 `busy`。空队列调用 `process` 也返回 OK，不会触发一次完成回调。

| 操作 | 对已有栈的影响 |
| --- | --- |
| `PUSH` | 新建实例，可重复同一 ID |
| `SINGLE` | 从栈顶查同 ID，找到则回到该实例并移除上层，找不到才新建 |
| `REPLACE` / `RESET` | 分别替换栈顶、建立全新根页。先创建新页，成功后再移除旧页 |
| `BACK` / `ROOT` | 返回一层或回到原根页。深度不足 2 时返回 `AT_ROOT` |
| `POP_TO` | 回到最近的指定实例。已注册但栈中没有该页时，执行返回 `NOT_FOUND` |

### 3.2　逐步推演 A → B

```text
A 当前可见 → request(PUSH B) 成功 → process 取走命令 → 创建 B
  成功 → A.before_hide → 栈顶更新 → B.before_show → 加载 B
  失败 → 清理 B 已取得的资源 → CREATE_FAILED → A 一直可见
```

普通 PUSH 成功后 A 仍在栈中。随后 BACK 先隐藏 B，恢复 A 并加载其屏幕，最后销毁 B。A 无须重跑 `create`。若目标已经在栈顶，`SINGLE` 可以直接成功返回，不会强制刷新页面。

**失败清理要看失败点。** 连页面结构都未申请成功时没有用户对象可销毁。根屏幕创建失败时框架释放页面结构。进入项目的 `create` 后返回 false，框架会先调已注册的 `destroy`，再删除 screen、释放 page。页面自己的销毁函数必须能处理部分初始化。

```c
demo_page_state_t *state = page->user_data;
if (!state) return;
demo_view_destroy(state->view);
free(state);
page->user_data = NULL;
```

项目尽早把已分配的 state 交给 `page->user_data`。`demo_view_destroy(NULL)` 安全。销毁回调里的 `return` 只结束该回调，外层框架仍会继续清理。页面不要再删除框架拥有的 screen。页面定时器也需要在对应阶段暂停、恢复、删除。

### 3.3　同一个 FULL，处理方式不同

| 故障现场 | 请求后来在哪里 | 下一步 |
| --- | --- | --- |
| 命令队列满，`request` 返回 `LAK_NAV_FULL` | 从未入队，没有该请求的 done | 调用者决定提示或稍后重新申请 |
| 历史栈满，`PUSH` 入队成功，执行返回 FULL | 已出队，原栈保留 | 查深度和导航语义，框架不会自动重试 |
| 回调中 `request` 成功，立即 `process` 返回 BUSY | 仍排在队列中 | 等下一次正常调度 |
| 新页业务创建失败 | 该命令已经执行完，结果为 `LAK_NAV_CREATE_FAILED` | 查创建的失败点和对应清理，旧页无须重建 |

`busy` 用来阻止同一导航器的同步重入。`done`、过滤器和框架页面事件回调执行时仍可能处于 busy。回调中可排队，避免同步切走当前回调所属页面。普通 LVGL 对象回调不一定处在框架的 busy 区间，不能靠它识别所有回调。导航 API 仅在 GUI 线程使用。

## 4　RingBuffer｜先判断哪几个字节有效

[接口和调用者义务](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/include/comm_ringbuffer.h) · [下标推进、分段复制和读写实现](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/src/comm_ringbuffer.c)

### 4.1　跟踪四个量

`capacity` 是总字节数，`read_index` 指向下一个未读字节，`write_index` 指向下一次写的起点，`used` 记录有效字节数。下文简记为 C、r、w、u。调用者提供 storage，负责保证它还活着。RingBuffer 本身没有锁。

```text
可写字节 = C - u                     可读字节 = u
写 n 字节成功后：w = (w + n) % C，u += n
读或丢弃 n 字节后：r = (r + n) % C，u -= n
逻辑第 i 个字节的物理下标 = (r + i) % C，0 ≤ i < u
```

这些是手算公式。实现用“距末尾还有多少”的方式推进，避免大数相加溢出。`r == w` 只说明下标重合。还要看 `u == 0` 表示空，或 `u == C` 表示满，全部容量都可用。

| 操作，省略函数前缀 `comm_ringbuffer_` | 是否复制 | 成功时修改什么 |
| --- | --- | --- |
| `write(&rb, src, n)` | 从 src 复制进环 | w、u |
| `peek(&rb, offset, dst, n)` | 从当前 r 向后偏移 offset，再复制 n 字节 | 不改变下标和 u |
| `discard(&rb, n)` | 不复制 | r、u |
| `read(&rb, dst, n)` | 先从偏移 0 peek，成功后再 discard | r、u |
| `reset(&rb)` | 无须擦除数组 | r、w、u 归零，保留 storage 和容量 |

写不下返回 `COMM_RINGBUFFER_INSUFFICIENT_SPACE`。读、窥视或丢弃的范围超出现有数据则返回 `COMM_RINGBUFFER_INSUFFICIENT_DATA`。这些操作不会先做一半。peek 还要检查 offset，不能只看 n。输入、输出缓冲不要与 storage 重叠。

### 4.2　容量 8，手算一次回绕

| 操作 | 返回或读到的内容 | r | w | u | 逻辑队列 |
| --- | --- | --- | --- | --- | --- |
| 初始化 | 成功 | 0 | 0 | 0 | 空 |
| 写 ABCDEF | 成功 | 0 | 6 | 6 | ABCDEF |
| 读 3 | ABC | 3 | 6 | 3 | DEF |
| 写 GHI | 成功 | 3 | 1 | 6 | DEFGHI |
| 偏移 2，peek 3 | FGH | 3 | 1 | 6 | DEFGHI |
| 读 7 | 数据不足 | 3 | 1 | 6 | DEFGHI |
| 读 4 | DEFG | 7 | 1 | 2 | HI |
| 读 2 | HI | 1 | 1 | 0 | 空 |

写入 GHI 时，尾部只剩两个物理位置。先把 G、H 放进下标 6、7，再把 I 放进下标 0。读完 DEFG 后，可以画出下面的图。点表示逻辑无效，即使那格内存里还看得见旧字符。

```text
物理下标   0   1   2   3   4   5   6   7
有效数据   I   ·   ·   ·   ·   ·   ·   H
               w                       r
顺着 r 读，先拿下标 7 的 H，再拿下标 0 的 I。
```

**为什么常用 peek 再 discard？** 解析器先试读候选帧头与长度，等内容完整、格式有效后再一次性提交消费。提前 read 掉半帧而且没有另存状态，下次字节到来时就丢了前半段。

### 4.3　容量 16，把跨尾、拆包和粘包放在一次实验里

先写入再读走 14 个填充字节，让环在下标 14 处为空。下面直接调用温度示例的 `demo_device_protocol.decode`，每次至多取一帧。`\n` 表示一个 LF 字节，线路中没有 C 字符串结尾的 NUL。

| 操作 | r | w | u | 当前判断 |
| --- | --- | --- | --- | --- |
| 已读走填充数据 | 14 | 14 | 0 | 空 |
| 写入 `SET:27` | 14 | 4 | 6 | 跨尾，尚无换行 |
| decode | 14 | 4 | 6 | MORE，保留前半段 |
| 写入 `5\nSET:280\n` | 14 | 14 | 16 | 满，两条消息连在一起 |
| decode | 6 | 14 | 8 | READY，得到 275，第一条消费 8 字节 |
| 再 decode | 14 | 14 | 0 | READY，得到 280，队列空 |

第一条逻辑消息的物理下标依次是 `14, 15, 0, 1, 2, 3, 4, 5`。第二条在 `6…13`。同一条消息分几次送到属于拆包，一次读到多条消息属于粘包，跨尾则是本地存储布局问题。三种情况可以同时出现。附录实验 B 能逐行打印这张表。

## 5　FrameQueue 与 Channel｜消息复制到哪里，调用最后落在哪里

### 5.1　字节与帧的单位不同

[comm_frame_t](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/include/comm_frame.h) 含 `uint32_t id`、`size_t payload_length` 和内嵌的 `uint8_t payload[COMM_FRAME_MAX_PAYLOAD_SIZE]`，默认可放 256 字节载荷。一个帧槽的实际大小包含元数据和可能的对齐填充。

以温度设置为例，三个地方保存同一含义的不同表示。

| 位置 | 示例内容 | 谁解释它 |
| --- | --- | --- |
| Action 或模型 | 整数 275，单位 0.1°C | 产品业务 |
| `comm_frame_t` | `id=DEMO_MESSAGE_SET_TARGET`，长度 3，载荷是字符 `2`、`7`、`5` | 产品协议的构造和读取函数 |
| 线路字节 | `SET:275\n`，共 8 字节 | `encode`、`decode` 及对端协议 |

直接发送 `sizeof(comm_frame_t)` 个字节会把内存布局、无效载荷区甚至平台差异带上线。项目要明确字段布局和长度。框架没有预设帧头、字节序、校验、序号或自动重试。

### 5.2　为什么函数返回后，局部 frame 仍可安全出队

看 [核心队列 push 和 pop](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/src/comm_frame_queue.c#L143)。这里提取了两条赋值语句，实际实现还会检查状态、推进下标、更新数量。

```c
queue->storage[queue->write_index] = *frame;  /* push，复制进队列槽位 */
*frame = queue->storage[queue->read_index];   /* pop，复制给调用者 */
```

这是结构体按值赋值，内嵌 payload 也随之复制。`payload_length` 说明多少字节有效。入队后原来的局部 frame 可以改写或结束生命周期，队列已有独立副本。核心队列仍借用调用者提供的 storage，不能让 storage 提前结束生命周期。

**手算 FIFO。** 容量 2，索引按帧推进。原 frame 先存 275，入队后复用它构造 280。

| 操作 | r | w | used（帧） | 队首先出 |
| --- | --- | --- | --- | --- |
| push 275 | 0 | 1 | 1 | 275 |
| push 280 | 0 | 0 | 2 | 275、280 |
| push 290 | 0 | 0 | 2 | 满，旧数据没有被覆盖 |
| pop | 1 | 0 | 1 | 返回 275，剩 280 |
| push 290 | 1 | 1 | 2 | 280、290 |
| 再 pop 两次 | 1 | 1 | 0 | 依次得到 280、290 |

核心队列直接返回 `COMM_FRAME_QUEUE_FULL` 或 `COMM_FRAME_QUEUE_EMPTY`。经 pthread 适配器使用 0 等待时，满时 push、空时 pop 通常返回 `COMM_FRAME_CHANNEL_TIMEOUT`。排错先确认你正在看哪一层返回码。

### 5.3　Channel 为什么要存 context 和函数指针

```text
service → comm_frame_channel_push(tx, &frame, 0)
        → channel->push(channel->context, frame, timeout_ms)
        → comm_frame_channel_pthread_push
        → comm_frame_queue_pthread_push      加锁、按条件等待
        → comm_frame_queue_push              检查容量、复制、推进索引
        → 通知 not_empty、解锁、映射结果
```

从 [通用分发](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/src/comm_frame_channel.c#L47) 跳到 [pthread 绑定](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/comm_frame_channel_pthread.c#L72)，再到 [加锁实现](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/comm_frame_queue_pthread.c#L309)。pop 沿同样层次向下走，取出一帧后通知 not_full。

- `comm_frame_channel_pthread_bind(&channel, &queue)` 保存后端地址及 push、pop、close 函数。`void *context` 到了对应适配器才按具体类型使用。
- 若队列是创建函数内的局部变量，函数返回后 channel 将持有失效地址。把 channel 放在全局也无济于事。让队列对象及 storage 归更长寿的连接对象管理。
- 业务层通过统一接口操作，可替换后端。跨线程时所有访问必须遵守同一套同步规则。绕过包装直接动 `queue.core` 会跳过加锁和通知，消费者可能一直等不到唤醒。
- `comm_link_init` 复制 protocol 和 transport 的函数表，借用两组 context 和 RX/TX 通道指针。初始化代码还要保证通道背后的队列、存储、适配器实例在运行期一直有效。

**自检**　局部 frame 可复用，局部后端不可随创建函数返回而失效。判断依据就在赋值号右边，一处是 `*frame`，另一处是后端指针。

## 6　pthread 与 GUI 交接｜谁在等，谁能退出

[队列对象与契约](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/comm_frame_queue_pthread.h) · [push / pop / close / destroy 实现](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/comm_frame_queue_pthread.c) · [GUI 定时接收器](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/src/gui_worker.c)

### 6.1　两个线程为什么还要锁住同一条队列

初始 used 为 1。假如生产者和消费者各读到 1，生产者计划写回 2，消费者计划写回 0，正确净结果本应为 1。这个推演帮助理解丢失更新，真实 C 程序的未同步并发读写还会构成数据竞争。只保护读写下标，留下 used、槽位、closed 或统计信息在锁外，仍可能破坏一致性。

互斥锁保护一段完整的检查与更新。条件变量让暂时无法继续的线程交出锁并等待。锁只约束遵守同一把锁的访问路径。不同队列各有自己的 mutex。

| 操作 | 哪种状态需要等待 | 成功后通知 |
| --- | --- | --- |
| push | 未关闭且已满，等待 `not_full` | 写入一帧，通知 `not_empty` |
| pop | 未关闭且为空，等待 `not_empty` | 取走一帧，通知 `not_full` |

`timeout_ms=0` 时不等数据或槽位，条件不满足就返回 TIMEOUT。它仍然需要获取 mutex。有限等待使用单调时钟计算截止时间。`COMM_FRAME_CHANNEL_WAIT_FOREVER` 可一直等到条件满足、队列关闭或出错。

### 6.2　手动调度一次生产者和消费者

1. 消费者 C 取得 mutex，检查队列，发现为空且未关闭。
2. C 执行 `pthread_cond_wait(&q->not_empty, &q->mutex)`，释放 mutex 并进入等待。若一直持锁，生产者就无法入队。
3. 生产者 P 取得同一把锁，写入一帧，推进索引、增加 used，发出 signal。此时 P 可能仍持有 mutex。
4. C 被唤醒并尝试重新获取锁。P 解锁后，C 还有可能与别的消费者竞争。`pthread_cond_wait` 成功返回时，C 已重新持有 mutex。
5. C 回到 **while** 再检查。可能是虚假唤醒，也可能另一位消费者先取走了消息。若仍为空、未关闭且仍可等待，就继续等。

`signal` 不会把消息指定给某个线程，也不会替调用者执行 push。持久的依据是队列内容和 closed 状态。若某次零等待 push 已返回 TIMEOUT，随后有人 pop 腾出位置，原来的 push 也不会自行恢复。第 7 节的 RX 重试就依赖这个区别。

### 6.3　通信与 GUI 怎样交接

```text
GUI 线程                                       通信线程（若产品拆分）
用户操作 → service → TX.push(0) ─────────────→ TX.pop(0) → 编码 → 写 fd
model ← receive ← GUI worker ← RX.pop(0) ←── RX.push(0) ← 解码 ← 读 fd
```

- 每个 `comm_link_t` 只给一个通信任务推进。通信侧不要持有页面控件指针，不跨线程调用 LVGL。
- 当前示例在 GUI 主循环轮询通信。以后若拆出通信线程，TX/RX 的 pthread 队列负责跨线程交接，模型和 LVGL 仍由 GUI 线程访问。队列 mutex 不会在 pop 返回后继续保护 Model。
- 首次使用通用 Worker 前先零初始化。示例的 `5, 4` 表示定时周期 5 ms，每次最多处理 4 帧。它们是调度参数，无法保证每 5 ms 精确运行或一定取到 4 帧。
- `lak_gui_worker_process` 在循环内定义局部 `comm_frame_t frame`，以 0 等待 pop。成功后同步调用 `handler(context, &frame)`。接收方把解析出的整数存进模型，不保留 frame 指针。若改成永久等待，RX 空时整个 GUI 线程可能卡住，触摸、绘制和其他定时器都受影响。
- `dispatching` 防止 Worker 回调中重入。自身回调内请求销毁会被拒绝，应用应在回调返回后清理。`lak_gui_worker_deinit` 删除定时器，不替所有者关闭 RX。

### 6.4　关闭、退出、回收的区别

| 调用 | 实际作用 | 不能由此推断什么 |
| --- | --- | --- |
| `comm_frame_queue_pthread_close` | 加锁置 closed，广播唤醒等待读写的线程 | 无法断言线程已经退出、旧帧已经发送 |
| `pthread_join` 成功 | 指定线程已经终止 | 其他消费者也都停了，或资源已释放 |
| `comm_frame_queue_pthread_destroy` | 销毁条件变量与互斥锁等资源 | 调用者的 storage 也被释放了 |
| `close(fd)` | 关闭这个文件描述符 | 各处保存的整数自动变成 -1 |

例如队列原有 A、B，关闭后再 push C 得 CLOSED，随后 pop 仍可依次得到 A、B，下一次才返回 CLOSED。close 可以唤醒等待者，等待者重新取得锁、检查状态、处理返回值仍需要时间。

**多线程退出推演。** 停止新业务请求 → 按策略发送或放弃遗留消息 → 请求通信任务退出，必要时唤醒等待者 → 成功 join 相关线程 → 停掉 GUI 消费者并确认无人再用资源 → 销毁队列、关闭 fd、释放自有 storage。若要优雅发送，应在通道仍可用时完成，设置合理超时。提前关闭通道可能让仍在 poll 的链路遇到 CHANNEL_ERROR。

**练习**　观察到 TX、RX 都空，能立刻 destroy 吗？不能。线程下一轮仍可能进 pop，条件变量上也可能有人睡眠。应核对最后一个使用者是否已经退出、后续是否还会调用、还有没有等待者。

## 7　通信边界｜把一次 poll 拆开看

[link 结构与接口](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/include/comm_link.h) · [receive_frames / poll / reset](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/src/comm_link.c) · [示例协议](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/protocol/demo_protocol.c) · [本地分段传输](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/platform/demo_connection.c)

### 7.1　先找数据此刻在哪里

| 位置 | 内容 | 判断是否有效 |
| --- | --- | --- |
| TX 通道 | 等待取走的逻辑消息 | 队列中还有多少帧 |
| `link.output` | 已编码的当前帧 | 未写区间为 `[output_offset, output_size)` |
| 传输后端 | 本地系统已接收的字节 | write 的实际返回值，不能证明对端业务执行 |
| `link.input` | 已读进来、尚未被解码器消费的字节 | `comm_ringbuffer_size(&link.input)` |
| `link.received` | 最多一条已解码、等待进入 RX 的消息 | `received_pending == 1` |
| RX 通道 | 已经交给应用、等待取走的完整消息 | 成功 pop 后副本归调用者 |
| Model | 经过业务匹配后保留的值 | 结合 has、pending、failed 等标志解释 |

同一份有效载荷会先后出现在多处。排故时先圈出哪条记录仍有效。数组里保留旧字节、结构体里还有上次的数字，都不能单独证明“这条消息还在等待处理”。

### 7.2　主机的一次 comm_link_poll(link, budget)

```text
参数和 budget 有效？已有 fault？ 有锁存故障就直接返回
  ↓
先处理 input 旧字节或重试 received，受 RX budget 限制
  ↓
有输入空间且没有待投递帧？最多 read 一次，最多 512 字节
  ↓
上一条输出已写完？最多从 TX pop 一帧并 encode
  ↓
仍有待写字节？从 output + offset 开始，最多 write 一次
  ↓
返回本轮状态
```

`budget` 限制接收处理循环，重试旧的 pending 帧也会占一轮。刚读进来的新字节在下一次 poll 才解码。接收逻辑正常遇到背压时本轮仍可向下推进 TX。若提前返回错误，后面的步骤不会执行。`COMM_LINK_OK` 也可能表示没有新数据、只写了一部分或暂时无法投递。

### 7.3　协议负责字节规则，应用负责业务规则

`comm_link_init` 要求提供三种协议回调、读写回调、有效 RX/TX 通道。示例实际注册的函数表名是 `demo_device_protocol`。协议文件里的 `encode`、`decode`、`reset` 都是 static，文件外可通过函数表调用。

| 结果或接口 | 约定 | 示例 |
| --- | --- | --- |
| `COMM_DECODE_MORE` | 还需要数据。半帧留在输入环或协议上下文，可按协议丢掉确定的噪声 | `SET:27` 尚无 LF，本例保留全部字节 |
| `COMM_DECODE_READY` | 输出一条完整帧，必须消费至少一个输入字节，载荷长度不能越界 | `SET:275\n` 消费 8 字节。若声称 READY 却没有推进，link 判协议错误 |
| `COMM_DECODE_ERROR` | 当前协议无法继续，由 link 记录协议故障 | `SET:abc\n` 校验失败，示例未执行 discard |
| `encode` | 返回 0 且输出长度在 1 到传入容量之间 | 正好 8 字节也能放下 `SET:275\n`，无须第 9 字节存 NUL |
| `reset` | 初始化和重置时清理协议自己的状态 | 本例无额外半帧状态，协议 reset 函数体为空 |

示例识别 `QUERY\n`、`TEMP:数值\n`、`SET:数值\n`、`TARGET:数值\n`。数字字段允许一个前导负号及至少一位数字，含符号总长不超过 11，数值须在 int32 范围内。`+275`、`27.5`、空格或带 CR 的字段都会失败。`SET:301\n` 可以满足整数格式，但 301 超过本示例发起设置时的业务上限。协议可解析与产品允许下发要分别检查。

**长度推演。** 示例局部数组 `line[19]` 容纳一条候选行，默认消息载荷上限 256，默认链路输入和输出缓冲各 4096。三个容量限制不同。

| 输入 | 直接调用一次示例 decode 的结果 | 原因 |
| --- | --- | --- |
| `TARGET:-2147483648`，18 字节 | MORE | 还可以等最后一个 LF |
| 上一行再补一个 LF，共 19 字节 | READY | 前缀 7 + 数字 11 + LF 1，恰好完整 |
| 连续 19 个 X，没有 LF | ERROR | 最长候选行里找不到结束符，哪怕环还有空间 |
| 三条 8 字节 SET 连到一起 | READY，剩 16 字节 | 先识别第一条换行。总积压量可以大于一行上限 |

**错误帧后面紧跟好帧。** 从空环一次读到 `SET:abc\nSET:275\n` 共 16 字节。第一次 poll 读入，第二次从坏帧开始，返回 `COMM_LINK_PROTOCOL_ERROR`，环里仍有 16 字节。第三次 poll 看到 fault 就直接返回。reset 后 used 为 0，好帧也失去有效性，下一轮不会从旧数组里自行找回 275。需要跳过坏帧继续处理的产品，应在协议层定义可恢复错误的重同步规则。

### 7.4　RX 满与输入环满，数据分别在哪里

**实验条件**　RX 队列只放一帧，已存 260。对端送来 `SET:275\nSET:280\n`。每次 poll 只给 1 次接收处理预算，暂时没有其他新数据。

| 时刻 | RX 队列 | `received_pending` 和待投递值 | input 中有效字节 |
| --- | --- | --- | --- |
| 第一次 poll 读入后 | 260 | 0 | 两条 SET，16 字节 |
| 第二次 poll 解码 275，投递超时 | 260 | 1，275 | 只剩 `SET:280\n`，8 字节 |
| GUI 还没取，继续 poll | 260 | 1，275 | 仍有 8 字节，暂停新读 |
| GUI pop 260 | 空 | 1，275 | 仍有 8 字节 |
| 通信侧再 poll | 275 | 0 | 仍有 8 字节，本轮预算用于补投 |
| GUI 取走 275，再 poll | 280 | 0 | 0 |

这叫**背压**。慢消费者让生产者暂停推进接收，已经解出的 275 由 link 保住。GUI 取出 260 只腾出槽位。第一次 push 用 0 等待，已经返回了，需下一轮 poll 再执行 push。最终顺序仍是 260、275、280。

**换个条件。** 将链路缓冲缩小为 8 字节，准备一个空 RX，输入 `TARGET:2`，恰好 8 字节且未换行。解码器说 MORE，输入环 free 为 0，link 返回 `COMM_LINK_RX_OVERFLOW`。扩大 RX 帧队列无助于这个故障。应检查单帧最大长度、字节环容量，或设计能把半帧逐步转入协议上下文的解码器。改容量宏要让所有相关目标一致重编。

### 7.5　TX 短写｜第一个 SET 还在哪

TX 里依次为 275、280。第一帧编码结果是 `SET:275\n`。先看一次受控写入序列，传输函数分次返回 3、0、5、8。

| poll | 本轮动作 | offset / size | 待写内容 | TX 里还排着谁 |
| --- | --- | --- | --- | --- |
| 1 | 取出 275，编码，写出 `SET` | 3 / 8 | `:275\n` | 280 |
| 2 | 暂时写不动，返回 0 | 3 / 8 | `:275\n` | 280 |
| 3 | 写出剩余 5 字节 | 8 / 8 | 空 | 280 |
| 4 | 取出并写完 280 | 8 / 8 | 空 | 空 |

`output` 保留整段编码结果。下一次写的起点是 `link->output + link->output_offset`，长度是 `output_size - output_offset`。无需移动或重新编码整帧。检查是否取下一帧的代码在本轮 write 之前，所以第 3 次写完要等第 4 次才取 280。

**为什么写入可能返回 0？** 当对端暂时不读，非阻塞 socket 的本地发送空间可能耗尽。系统调用可能返回 -1 并设 `errno=EAGAIN`，LAK 的 fd 适配器把它映射为 0，表示本轮未推进。课上用本地 socket 填满发送缓冲，等待对端读走数据后，下次写又成功，无须 reset。具体能填多少由系统和环境决定。

附录实验 C 将每次写限制为 2 字节，更容易重复。第 1 次 poll 后就能看到 TX 空、offset 为 2、还差 6 字节。第 4 次后对端读到了完整字节。此时仍未产生业务确认。

### 7.6　故障锁存、断连与重置

| 观察到的结果 | 回到源码里查什么 | 下一步 |
| --- | --- | --- |
| `COMM_LINK_ARGUMENT` | link 是否初始化、budget 是否为 0、注入接口是否完整 | 修正调用参数，参数错误与运行期故障锁存分开看 |
| `COMM_LINK_PROTOCOL_ERROR` | ERROR、READY 无消费、载荷越界、编码失败或输出长度无效 | 记录首个失败帧、边界长度、协议状态 |
| `COMM_LINK_RX_OVERFLOW` | 解码器还需数据，但输入字节环已无空间 | 对照最长合法帧和半帧保存方式 |
| `COMM_LINK_CHANNEL_ERROR` | 实际 push 或 pop 遇到 TIMEOUT 以外的失败，如 CLOSED | 查生命周期及退出顺序。队列关闭后尚有旧帧时 pop 仍可成功 |
| `COMM_LINK_TRANSPORT_ERROR` | 传输回调返回负值，或声称读写量超过请求量 | 记录方向、返回值、有效的 errno、offset、fd 及连接状态 |

**复现断连。** 假定 `SET:275\n` 第一次写出 3 字节，随后 write 返回 -1。执行路径先判错误，再决定是否增加 offset。故障时 offset 仍为 3，`fault` 锁存传输错误。后端即使恢复可写，下一次有效 poll 也先返回同一个故障，不再尝试 I/O。示例主循环遇到链路错误会进入 cleanup，未实现自动重连。

**恢复步骤由连接所有者安排。**

1. 停止旧会话继续产生请求和轮询。记录错误现场、已确认状态、未确认请求，确认旧对象没有在途使用者。
2. 关闭或隔离旧连接，处理旧 RX/TX 队列，按策略排空、舍弃或重建。旧请求是否已被执行可能无法仅靠本地结果判断。
3. [comm_link_reset](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/communication/src/comm_link.c#L32) 复位输入环，清 output_size、output_offset、received_pending 与 fault，调用协议 reset。无需把所有数组逐字节抹零。
4. 由应用重新建立可用的传输和通道绑定。若通道对象、context 或配置变了，要重新绑定或初始化。已关闭队列不能靠 link 的 reset 再次开放。
5. 按产品协议查询实际状态，或在确认重发安全后提交完整新消息。旧连接传过的 `SET` 不能充当新连接的前缀。reset 不替你重开 fd、清空通道、找回已 pop 的帧或决定重发。

### 7.7　用三条证据区分延迟、失败和显示问题

- `Set target queued=275` 能证明服务接纳了消息。查看 TX 之后还要看 `output_offset` 和底层写结果。
- `offset == size` 说明当前没有待写尾部，初始的 0 等于 0 也满足这一条件。要证明某条具体命令发出，还需关联那一帧的编码与写记录。
- `Target confirmed=275` 表示示例的工作器已匹配应答并更新模型。此时若仍显示 26.0°C，优先查通知、当前页面和刷新。若只有写完的记录，先追设备回应、字节接收和解码，不能直接把问题归给显示或设备。

## 8　Linux 移植｜硬件换了，先判断哪一层受影响

[后端选择](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/CMakeLists.txt) · [LVGL 配置](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/config/lv_conf.h) · [时钟、显示和输入](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/linux_display.c) · [fd 适配](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/comm_transport_fd.c)

### 8.1　时间过去了，回调为什么还没跑

```c
lv_tick_set_cb(lak_linux_tick_ms);
```

1. [lv_tick_set_cb](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/tick/lv_tick.c#L95) 保存函数指针。调用 `lv_tick_get()` 时，经该指针调用 `lak_linux_tick_ms()`。
2. Linux 使用 `clock_gettime(CLOCK_MONOTONIC, &now)` 读单调时钟。秒乘 1000，加纳秒除以 1000000，得到以毫秒计的时间，返回类型为 `uint32_t`。计算经过时间时优先使用 `lv_tick_elaps(start)` 来处理计数回绕。本端口无需再用独立线程累加 tick。
3. [lv_timer_handler](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/misc/lv_timer.c#L58) 遍历定时器，检查暂停状态和剩余时间。到期的普通定时器在 [lv_timer_exec](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/misc/lv_timer.c#L339) 记录本次运行时间并调用回调。创建定时器没有创建一个独立线程。
4. `lak_linux_sleep_ms` 通过 nanosleep 暂停调用线程。GUI 休眠时系统时钟继续前进，GUI 线程上的回调要等该线程再次调度。在示例里这还会影响单线程的通信轮询。

**课堂实验。** 创建普通 20 ms 周期定时器，让 GUI 休眠约 100 ms。实验读到经过时间 100 ms，回调计数 0。只取时间仍为 0，调用一次 handler 后计数为 1。不要假设普通周期定时器会自动补跑错过的五次。若要倒计时，应根据经过时间计算，不能简单地把调用次数当成实际时间。

### 8.2　显示从哪里输出

| 编译选项 | 画面去哪里 | 输入由谁提供 |
| --- | --- | --- |
| `LAK_BACKEND=SDL` | 桌面 SDL 窗口 | SDL 鼠标，绑定到当前显示 |
| `LAK_BACKEND=FBDEV` | Linux framebuffer 设备 | 传入 `--input` 时创建 evdev 指针设备 |
| `LAK_BACKEND=HEADLESS` | 内存中的完整画面，可保存 PPM | 本端口默认不建立物理输入，可在实验中注入模拟指针 |

后端由 CMake 选择，运行时传 `--fb` 不能把 SDL 构建切成 FBDEV。HEADLESS 适合服务器验证，SDL 适合交互，FBDEV 路径依赖目标板设备与权限。切换后端建议使用不同构建目录。

**以 HEADLESS 为例。** [端口实现](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/linux_display.c#L92) 分配 `pixels` 保存整屏，另分配 `draw_buffer` 供 LVGL 临时绘制，配置单缓冲 PARTIAL 模式，格式为 XRGB8888，每像素 4 字节。以 320 × 240 为例，整屏需要 307200 字节，绘图缓冲是 320 × 32 × 4 = 40960 字节。32 是全宽时可容纳的行数，局部窄区域可以容纳更多行。

```text
页面更新标签 → LVGL 标出需重绘区域 → 显示定时器到期
→ 把一批像素画入 draw_buffer → headless_flush(display, area, data)
→ 按行 memcpy 到 pixels → lv_display_flush_ready(display) → 可复用该缓冲
```

[headless_flush](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/linux_display.c#L30) 的 `area` 是目标矩形，`data` 指向本批像素。坐标包含两个端点，(10,20) 到 (29,29) 的宽为 20、高为 10。第 y 行的目标偏移是 `y * pixel_width + area->x1` 个像素，源偏移是 `(y - area->y1) * stride` 个字节。stride 表示相邻两行起点的字节距离，需要考虑行对齐。

**课堂实验。** 320 × 64 画面上红下蓝，两批绘制使用同一地址。第一批复制前整屏目标像素为黑色。memcpy 之后、调用 ready 之前已经是红色，ready 后仍是红色。第二批把临时区改成蓝色，最终整屏的上半部分仍保留红色。

| 调用 | 到这一步完成了什么 |
| --- | --- |
| `lv_display_set_flush_cb(display, headless_flush)` | 登记将来需要调用的函数 |
| `memcpy(...)` | 真正把一行像素复制到整屏目标位置 |
| [lv_display_flush_ready](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/display/lv_display.c#L750) | 清除 flushing，表示驱动完成了这一批。单缓冲模式下 LVGL [复用前等待](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/core/lv_refr.c#L1060) |

**换成 DMA 怎么判断？** 假设 DMA 正从绘图缓冲搬运红色像素，LVGL 提前得到完成通知、开始向同一地址画蓝色，DMA 尚未读取的部分就可能变蓝。即便缓冲能放整屏，下一帧也可能覆盖上一帧。让传输完成回调在硬件不再读取该批数据时通知 LVGL。HEADLESS 做的是同步内存复制，这个 DMA 场景属于时序推演。

**为什么偶尔截图落后一页？** 本例主循环有些导航动作发生在当轮 handler 之后，退出前用 `lv_refr_now(app.display)` 再做一次实际刷新，然后从 pixels 输出截图。只改了控件属性，并不保证此时像素已更新。

### 8.3　触摸路径｜先判断初始化走到了哪里

在有实际 framebuffer 和触摸设备的目标系统上，以下命令中的节点要替换成实际路径。

```sh
cmake -S . -B build-fbdev -DLAK_BACKEND=FBDEV -DLAK_BUILD_DEMO=ON
cmake --build build-fbdev --target lak_demo -j 4
./build-fbdev/lak_demo --fb /dev/fb0 --input /dev/input/event2
```

先读 [parse_options](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/app/demo_app.c#L46)。它用 `(demo_options_t){0}` 初始化，给 framebuffer 设置默认 `/dev/fb0`，input 默认仍是 NULL。解析到 `--input` 才取后续路径。这里说的“没有传 input”指第四个实参的值为 NULL，调用仍有四个参数。

```c
/* 以下为 FBDEV 分支中的关键代码 */
if (input) {
    lv_indev_t *touch = lv_evdev_create(LV_INDEV_TYPE_POINTER, input);
    if (!touch) {
        lv_display_delete(display);
        return NULL;
    }
    lv_indev_set_display(touch, display);
}
```

| 假设 framebuffer 已成功打开 | `if (input)` | `if (!touch)` | 上层得到什么 |
| --- | --- | --- | --- |
| 不传 `--input` | 假 | 未执行 | 显示对象有效，此分支没有创建触摸设备 |
| 传 `/dev/input/event99`，节点不存在 | 真，字符串地址存在 | 真，创建设备失败 | 先删除已建 display，再返回 NULL，应用走 cleanup |
| 路径可用且创建成功 | 真 | 假 | 输入绑定显示，返回 display。还需验证设备是否为预期触摸屏和坐标是否正确 |

失败分支中，局部 display 已经有值，`return NULL` 使 `app.display` 收到 NULL。若省掉删除动作，上层无法通过该返回值回收刚建的显示对象。这正是第 0 节指针例子在实战中的应用。

**从输入状态到业务 Action。** [lv_evdev_create](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/drivers/evdev/lv_evdev.c#L618) 打开设备，设置读取回调。默认输入设备有 [读取定时器](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/indev/lv_indev.c#L105)，本项目 `LV_DEF_REFR_PERIOD` 设为 16 ms。

```text
lv_timer_handler → lv_indev_read_timer_cb → lv_indev_read → _evdev_read
→ read(fd, ...) → 坐标 point 和按压状态 state → LVGL 命中控件
→ Slider 把位置换算成数值 → VALUE_CHANGED 预览 → RELEASED 提交
```

`LV_INDEV_STATE_RELEASED` 是输入设备当前状态。`LV_EVENT_RELEASED` 是 LVGL 发送给控件的一次事件。普通拖动松开后，LVGL [清掉本次按压的 act_obj](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/indev/lv_indev.c#L1583)。后续读到 100 次“仍然松开”，不会给同一滑条重复提交 100 次。

| HEADLESS 模拟输入，y 固定为 260 | 滑条值 | 累计 VALUE_CHANGED | 累计 Action |
| --- | --- | --- | --- |
| x=387 按下 | 250 | 0 | 0 |
| 依次移动到 x=405、423、441、459、477 | 255、260、265、270、275 | 5 | 0 |
| x=477 松开 | 275 | 5 | 1 |
| 下一次仍读取到松开 | 275 | 5 | 1 |

这是当前示例布局上的一次指针实验。验证了从 LVGL 输入处理到 View 动作的路径，未覆盖物理面板、内核驱动和设备节点。

### 8.4　串口与 fd｜从谁打开追到谁关闭

Linux 文件描述符 fd 是进程使用的整数编号。成功打开后可用它读写，失败通常得到 -1，0 也可以是有效 fd。复制这个整数不会再打开一次设备。

| 独立情形，初始 `fd = transport.fd = 5` | 局部 fd | transport.fd | 还能通过这次打开的描述符操作吗 |
| --- | --- | --- | --- |
| 只执行 `fd = -1` | -1 | 5 | 能，原描述符仍开着 |
| 只执行成功的 `close(fd)` | 5 | 5 | 不能，变量里的旧编号仍在 |
| 成功 close，再给 fd 赋 -1 | -1 | 5 | 不能，其他副本不会自动改变 |

被关闭的数字以后可能分给别的资源。不要用保留的旧编号再次 close 或做 I/O。示例用 -1 标记所有者槽位已经失效。课堂实验中，将所有者变量暂改为 -1，适配器仍能发送；恢复编号并由所有者关闭后，旧编号在当时用 `fcntl` 检查得到 `EBADF`。

**同样是 fd，为什么关闭者不同？**

- 给 evdev 传入设备路径。驱动自己 open，注册删除回调。LAK 退出时先删除绑定的输入设备，触发 [evdev 删除回调](https://github.com/lvgl/lvgl/blob/80ca777e37a2b176770726a02e07a6fb79ef0b39/src/drivers/evdev/lv_evdev.c#L381) 关闭内部 fd，再删除显示对象。
- 给 [comm_transport_fd_init](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/comm_transport_fd.h#L10) 传入已经打开的 fd。[实现](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/ports/linux/comm_transport_fd.c#L7) 读旧 flags，增加 `O_NONBLOCK`，保存 fd 与 is_socket。调用方负责打开、配置及关闭。示例 [demo_connection_init / deinit](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/platform/demo_connection.c#L56) 用 socketpair 创建两个端点，最后逐个关闭。

| 原始系统调用结果 | 适配层返回给 link | 含义 |
| --- | --- | --- |
| 正数 n | n | 实际传输了 n 个字节 |
| 返回负数且 errno 为 EAGAIN、EWOULDBLOCK 或 EINTR | 0 | 此轮未推进，稍后再试 |
| read 返回 0 | -1 | 适配器按 EOF 或断开处理，不能靠陈旧 errno 判断原因 |
| write 返回 0 | 0 | 暂无写入进度，保留尾部 |
| 其他负值 | -1 | link 收到传输错误，进入故障处理 |

`is_socket=1` 使用 `send(..., MSG_NOSIGNAL)`。`is_socket=0` 走普通 `write`，适合这里的串口接法。配置串口时由产品平台层设置设备路径、波特率、数据位、停止位、校验、raw 模式和 `VMIN=1` 等参数，避免无数据时的零长度读取被此端口当作断开。这是流式传输接口。

### 8.5　五道移植题的参考答案

1. **同接口、同分辨率，从 fb0 换到 fb1。** FBDEV 构建下改传入路径，例如 `--fb /dev/fb1`，确认节点权限。若真实分辨率、方向或触控标定变化，还要检查显示和 View 布局，当前示例有固定坐标。
2. **ttyS1 / 9600 换到 ttyS3 / 115200。** 修改产品连接初始化与串口配置。可从 `demo_connection_init` 找到接入位置。原例实际创建的是 socketpair，没有现成的 UART 波特率项；首次接串口要替换模拟连接，打开和配置串口，绑定普通 fd，安排失败清理与退出。相同线路格式下复用 `comm_link.c` 和协议。
3. **文本改二进制。** 主要替换产品 protocol 的 encode、decode，检查 reset 是否要清半帧状态。重新定义长度、字节序、校验和失步恢复策略。若消息 ID、字段意义、确认规则也变了，再同步调整构帧、解帧和业务匹配。
4. **画面正常，触摸失效。** 确认编译后端、启动参数和实际节点 → 确认节点有读权限且确实上报事件 → 查 `lv_evdev_create`、`lv_indev_set_display` → 查 handler 是否持续运行、`_evdev_read` 是否读到正确坐标和按压状态 → 检查旋转、标定、遮挡、控件禁用、事件注册 → 观察 `slider_event` 和 Action。若应用仍正常运行，按本例的错误分支，传入不存在的节点会使初始化失败，应特别区分“没传路径”和“打开了其他有效设备”。
5. **串口已经写完，设备还没回复。** 保持上次已确认目标，保留待确认请求。等待匹配应答或处理超时。没有足够证据断定设备执行成功或失败。

### 8.6　正常退出和初始化失败都要经过的检查

[单线程示例退出](https://github.com/LeanderPeng/lvgl_app_kit/blob/882d97f96ef552fe7aeea677d4c4d8b0c2ee7aed/examples/linux/app/demo_app.c#L199) 在主循环停止后先停 GUI Worker，随后 deinit 导航，清理连接，销毁显示及输入，最后 `lv_deinit`。导航 deinit 会删除定时器，隐藏当前页，切到临时空白屏，再自栈顶向下销毁页面；空白屏随 display 回收。连接内部先清设备端与主机端的队列，再关闭 fd。示例不保证退出前把所有待发命令送达。

阅读任意初始化函数时，在每个可能失败的 return 前列出已经取得的资源。可由本层立即释放，也可交给有明确所有权的上层清理。若上层只收到 NULL 且没有其他句柄，就不能指望上层找到那个局部对象。多线程时还要先执行第 6 节的停止与等待步骤。

## 复习工具一　按现象查断点

调试前先记录输入值、上一笔已确认值、当前页面、执行线程和时间。每走到一个断点，先预测下一个断点会不会命中。检查运行中的对象时用调试器或合适的只读接口，避免为观察数据额外调用一次 pop 或 read。

| 现场现象 | 最先看什么 | 观察后如何缩小范围 |
| --- | --- | --- |
| 松开后毫无反应 | `slider_event` 的事件码、滑条值、控件禁用状态 | 无事件回看输入；有 RELEASED 看 `view->action` 和页面 context |
| Service 没有被调用 | `demo_gui_worker_set_target_temperature` 的范围判断、`request_pending` | 先确认是否已有查询在等回复，避免把拒绝误当 TX 满 |
| 发送请求被拒绝 | `demo_protocol_make_set_target`、`comm_frame_channel_push` 的返回值 | 区分构帧失败、TIMEOUT、CLOSED 与后端错误。Service 的 bool 已把细节折叠 |
| 已入队但线路没数据 | 是否持续 poll、`link.fault`、offset、size、write 返回值 | 查旧帧尾部、编码器及临时不可写。不要只盯 TX 深度 |
| 读到了数据却没收到完整帧 | `comm_ringbuffer_size`、剩余空间、decode 结果、换行或长度字段 | 刚读入可能要等下一轮；MORE 看缺几字节，ERROR 看第一条坏帧 |
| 解码成功但页面收不到 | `received_pending`、RX push 返回值、Worker 的 `last_result` | 待投递就查消费者；已出队则查消息类型、请求类型和值 |
| 模型正确，控件仍旧 | `changed → model_changed → demo_pages_notify → page_event → refresh_page` | 逐步查当前页、过滤器、consumed、显示字段、控件地址和实际 flush |
| 导航显示成功日志却没切页 | 分开记 request 返回值和 process 完成结果 | 查命令是否执行、busy、目标 ID、栈是否满、create 失败点 |
| 时间走但 UI 停顿 | GUI 线程当前调用栈、上次 handler 时间 | 查永久等待、阻塞 I/O、耗时回调以及显示驱动是否一直未报完成 |
| 断开后恢复连接仍无收发 | `fault`、旧通道状态和 transport context | 后端恢复不解除已有锁存。重置不重建旧通道，也不替换过期 fd |
| 退出时偶现卡死或崩溃 | 等待者、close 通知、线程退出、定时器和借用指针 | 查是否先销毁了还会被回调、线程或设备访问的对象 |

### 一次完整定位示范

反馈为“设置 27.5°C 后页面仍然显示 26.0°C”。先确认看到的是 Selection、Confirmed 还是实测温度。三者来自不同字段。假定说的是 Confirmed。

1. 没有本次 `queued=275`，查滑条事件、页面回调、范围、已有请求及 TX 投递。
2. 已有 queued，没有确认日志，按时间核对 `SET:275\n` 的写入、设备是否收到、回包原始字节、解码、RX、应用 receive。只有超时记录时，设备结果仍未知。
3. 若收到了 `TARGET:280\n`，工作器会拒绝把它当成本次 275 的确认。记录不匹配的原因和原请求的超时点。
4. 若模型 `has_target_temperature=true` 且已确认 275，就沿通知向下查。例如，若断点显示浮层设了 consumed，当前页没收到这次事件，则在浮层关闭后安排重读模型，避免重复发送设置命令。
5. 若 `refresh_page` 格式化出的文字已是 27.5°C，再查更新的 View 是否属于当前屏幕、标签值是否被后续回调覆盖、刷新和传输是否完成。

**记录模板**　下面是一次排查建议保留的字段，示例并没有自动打印所有这些值。

```text
时间 / 线程 / 页面与实例 / 操作类型 / 输入值与单位
request_pending / pending_kind / requested / confirmed / revision
TX 或 RX 操作与返回码 / input.used / received_pending
output_offset / output_size / 本轮读写量 / fault
回包类型与值 / 过滤器及 consumed / refresh_page 最终展示内容
```

## 复习工具二　闭卷自测

先遮住答案。每题尽量写出当前数据在哪、下一个执行者是谁、满足什么条件才算完成。

1. 把按钮文案改成 28°C，binding 仍为 260，设备会收到什么？为什么？
2. 设置页已经 BACK 成功，设备才回 275。旧页面哪些东西消失了，谁负责处理回复？
3. 将局部 target 的地址放入事件。回调后还要使用这个值，如何保留？size 填什么？
4. 栈为 A、B、C，through_history 为 true，C 消费后 B 能收到吗？模型会退回旧值吗？
5. 请求 PUSH B 已经入队，B.create 返回 false。A 是否先隐藏再重建？谁清理 B？
6. 为什么命令队列满和历史栈满都会报 FULL？两者各由哪个函数先报告？
7. done 回调中又 request 一条命令成功，紧接着手动 process 返回 BUSY。新命令还在吗？
8. 容量为 8，r=3、w=1、used=6，有效内容 DEFGHI。先 peek 偏移 2、长度 3，再 read 4，结果是什么？
9. push 一帧 275 后原变量改成 280，为什么队首仍是 275？为什么 channel 指向的局部 queue 不能这样用？
10. 消费者在 cond_wait 中，被 signal 后能马上读取吗？为何用 while？
11. 队列已关闭，但还有 A、B 两帧。后续 push、三次 pop 分别如何？能马上 destroy 吗？
12. GUI Worker 每轮最多处理 4 帧，RX 只有 1 帧。处理完第一帧后用永久等待会怎样？
13. RX 容量 1，已有 260，275 已解码但 push 超时，280 仍未解码。分别在哪里？pop 260 后需要哪一步？
14. 协议返回 MORE，输入字节环正好满，扩大 RX 帧槽能解决吗？
15. 写 `SET:275\n` 已成功 3 字节，接下来依次返回 0、-1。offset 和 fault 如何变化？
16. 20 ms 定时器遇到 GUI 休眠 100 ms。`lv_tick_get` 与 `lv_timer_handler` 分别做什么？
17. 为什么单块整屏绘图缓冲仍要等 DMA 用完？HEADLESS 哪条语句真正复制像素？
18. fd 和 transport.fd 初值都是 5。执行 `fd = -1` 和执行 `close(fd)` 各影响什么？

### 自测参考答案

1. 若本次成功送达，值为 260。按钮回调读 binding，文案只影响显示。要一起改成 280。
2. BACK 移除设置页时销毁控件、View、state 和对应页面。应用 Worker、Model 仍在，receive 匹配回复并改模型，新页显示时重读。
3. 把值复制进长期有效的字段，size 是 `sizeof(target)`。存局部变量的地址无法延长其寿命。
4. B 收不到。允许向历史页传播仍受 consumed 约束。消费通知不会撤销已经发生的模型更新。
5. A 一直可见。B 的 destroy 回调清理已取得的私有资源，框架继续清理 B 的 screen 和 page。
6. `request` 检查待处理命令容量。历史栈满时，新增实例的 PUSH 仍可能排队，稍后 `process` 的执行结果才是 FULL。
7. 还在。重入检查发生在出队之前。稍后的正常处理有机会执行它。
8. peek 得 FGH，状态不动；读得 DEFG，r=7、w=1、used=2，剩 HI。
9. 队列按值复制内嵌载荷。Channel 只保留后端地址，后端必须覆盖所有使用时段。
10. 先重新取得 mutex，再检查条件。虚假唤醒、竞争者提前取走数据、关闭队列都可能改变接下来该做的事。
11. push 得 CLOSED，pop 依次拿 A、B、CLOSED。确认线程、定时器和等待者都不再使用后才可 destroy。
12. 第二次 pop 可能卡住 GUI。预算只规定次数上限，每次取帧依然必须避免无限等待。
13. RX 槽里是 260，link.received 保存待投递的 275，input 里是 280 的原始字节。需要通信侧再 poll 来重试投递。
14. 不能。缺的是输入字节空间。检查单帧长度、环容量与协议分段消费能力。
15. 两次后 offset 均为 3。返回 0 只表示暂时未推进，负值使 TRANSPORT_ERROR 锁存。恢复前不能在新连接只补旧帧后缀。
16. get 读取时间；handler 执行到期回调。该普通定时器的课堂实验在休眠后首次调度执行一次。
17. 下一帧仍能改写同一块尚被 DMA 读取的内存。HEADLESS 用 memcpy 复制，flush_ready 通知完成。
18. 赋值只改局部变量；关闭会使原描述符失效。两种情况下 transport.fd 的整数仍是 5。

Linux 更换屏幕、串口、协议和触摸故障的五道综合题，见第 8.5 节。

## 附录　三个可在 Linux 复现的实验

以下三段 Bash 命令相互独立。每次从 LAK 仓库根目录复制一整段执行。实验 A 需要先按第 0.1 节构建默认配置的 HEADLESS 目标。实验 B、C 直接编译仓库里的通信源码。示例用临时文件，退出时清理。A、B 使用 assert 检查并调用接口，请保留给出的编译选项，勿添加 `-DNDEBUG`。

### 实验 A　页面创建失败，旧屏幕是否还在

**先猜结果。** PUSH B 返回 OK 的瞬间，B.create 调用了几次？故意让 B.create 返回 false，A 的隐藏次数和 B 的销毁次数分别是多少？

```bash
(
set -eu
tmp=$(mktemp -d /tmp/lak-nav.XXXXXX)
trap 'rm -f "$tmp/nav.c" "$tmp/nav"; rmdir "$tmp"' EXIT
cat > "$tmp/nav.c" <<'C'
#include "lak/linux_display.h"
#include "lak/navigation.h"
#include <assert.h>
#include <stdio.h>

enum { A = 1, B = 2 };
static int a_hide, b_create, b_destroy;
static bool create(lak_page_t *p, void *ctx)
{
    (void)ctx;
    if (p->id == A) return true;
    ++b_create;
    return false;
}
static void hide(lak_page_t *p) { if (p->id == A) ++a_hide; }
static void destroy(lak_page_t *p) { if (p->id == B) ++b_destroy; }

int main(void)
{
    lv_init();
    lv_display_t *d = lak_linux_display_create(320, 240, NULL, NULL);
    lak_nav_t nav = {0};
    assert(d && lak_nav_init(&nav, d));
    lak_page_definition_t def = {.id=A, .create=create, .before_hide=hide, .destroy=destroy};
    assert(lak_nav_register(&nav, &def) == LAK_NAV_OK);
    def.id = B;
    assert(lak_nav_register(&nav, &def) == LAK_NAV_OK);
    assert(lak_nav_request(&nav, LAK_NAV_PUSH, A) == LAK_NAV_OK);
    assert(lak_nav_process(&nav) == LAK_NAV_OK);
    lak_page_t *a = lak_nav_current(&nav);
    assert(a && a->id == A && lv_screen_active() == a->screen);

    /* 分开观察请求入队和实际执行。 */
    assert(lak_nav_request(&nav, LAK_NAV_PUSH, B) == LAK_NAV_OK);
    printf("request B: OK, queued=%zu, B.create=%d\n", nav.command_count, b_create);
    assert(lak_nav_process(&nav) == LAK_NAV_CREATE_FAILED);
    printf("process B: CREATE_FAILED, queued=%zu, depth=%zu\n", nav.command_count, nav.depth);
    assert(lak_nav_current(&nav) == a && lv_screen_active() == a->screen);
    printf("active=A, A.hide=%d, B.create=%d, B.destroy=%d\n", a_hide, b_create, b_destroy);
    assert(!a_hide && b_create == 1 && b_destroy == 1);
    assert(lak_nav_deinit(&nav) == LAK_NAV_OK);
    lak_linux_display_destroy(d);
    lv_deinit();
}
C
cc -std=c99 -Wall -Wextra -Werror -Iinclude -Iexternal/lvgl -Iexternal/lvgl/include \
  -DLV_CONF_PATH="\"$PWD/config/lv_conf.h\"" -DLV_KCONFIG_IGNORE -DLV_LVGL_H_INCLUDE_SIMPLE \
  "$tmp/nav.c" build-headless/src/liblak_navigation.a \
  build-headless/ports/linux/liblak_display_linux.a build-headless/external/lvgl/liblvgl.a \
  -lm -o "$tmp/nav"
"$tmp/nav"
)
```

**实测输出**

```text
request B: OK, queued=1, B.create=0
process B: CREATE_FAILED, queued=0, depth=1
active=A, A.hide=0, B.create=1, B.destroy=1
```

**复盘。** 观察值取自 deinit 之前。除了历史栈，实验还检查了 `lv_screen_active()`，确认 LVGL 当前活动屏幕仍为 A。退出 deinit 时 A 会正常隐藏和销毁。代码在主流程直接调用 process，以便一步一步观察，不要把这个写法搬进控件事件回调。

### 实验 B　用真实解码器核对下标

**先猜结果。** 读、写下标都在 14，写入 6 个字节后 w 到哪里？第二批补到满环后，一次 decode 会不会同时拿到两个值？

```bash
(
set -eu
lab_dir=$(mktemp -d /tmp/lak-ring.XXXXXX)
trap 'rm -f "$lab_dir/demo.c" "$lab_dir/demo"; rmdir "$lab_dir"' EXIT
cat > "$lab_dir/demo.c" <<'C'
#include "comm_ringbuffer.h"
#include "demo_protocol.h"
#include <assert.h>
#include <stdio.h>

static void state(const char *step, const comm_ringbuffer_t *rb)
{
    printf("%s: r=%zu w=%zu used=%zu\n", step, rb->read_index, rb->write_index, rb->used);
}
static void ready(comm_ringbuffer_t *rb, int32_t expected)
{
    comm_frame_t frame;
    int32_t value;
    assert(demo_device_protocol.decode(NULL, rb, &frame) == COMM_DECODE_READY);
    assert(demo_protocol_read_set_target(&frame, &value) && value == expected);
    printf("decode READY value=%ld: r=%zu w=%zu used=%zu\n",
           (long)value, rb->read_index, rb->write_index, rb->used);
}
int main(void)
{
    uint8_t storage[16], discarded[14];
    comm_ringbuffer_t rb;
    comm_frame_t frame;
    /* 先写后读填充数据，让下次写入从下标 14 开始。 */
    assert(comm_ringbuffer_init(&rb, storage, sizeof(storage)) == COMM_RINGBUFFER_OK);
    state("init", &rb);
    assert(comm_ringbuffer_write(&rb, (const uint8_t *)"abcdefghijklmn", 14) == COMM_RINGBUFFER_OK);
    state("write filler(14)", &rb);
    assert(comm_ringbuffer_read(&rb, discarded, 14) == COMM_RINGBUFFER_OK);
    state("read filler(14)", &rb);
    assert(comm_ringbuffer_write(&rb, (const uint8_t *)"SET:27", 6) == COMM_RINGBUFFER_OK);
    state("write SET:27(6)", &rb);
    assert(demo_device_protocol.decode(NULL, &rb, &frame) == COMM_DECODE_MORE);
    state("decode MORE", &rb);
    assert(comm_ringbuffer_write(&rb, (const uint8_t *)"5\nSET:280\n", 10) == COMM_RINGBUFFER_OK);
    state("write tail(10)", &rb);
    ready(&rb, 275);
    ready(&rb, 280);
    return 0;
}
C
cc -std=c99 -Wall -Wextra -Werror -Wpedantic \
  -Icommunication/include -Iexamples/linux/protocol \
  "$lab_dir/demo.c" communication/src/comm_ringbuffer.c \
  examples/linux/protocol/demo_protocol.c -o "$lab_dir/demo"
"$lab_dir/demo"
)
```

**实测输出**

```text
init: r=0 w=0 used=0
write filler(14): r=0 w=14 used=14
read filler(14): r=14 w=14 used=0
write SET:27(6): r=14 w=4 used=6
decode MORE: r=14 w=4 used=6
write tail(10): r=14 w=14 used=16
decode READY value=275: r=6 w=14 used=8
decode READY value=280: r=14 w=14 used=0
```

**复盘。** 如果把 storage 减到 15 字节，第一批占 6 后只剩 9 个空位，下一次要写 10 个字节，write 会整体拒绝。试改时同步调整断言，检查返回值和 used，别让后续代码继续假设写入成功。

### 实验 C　TX 队列空了，为什么还要继续 poll

**先猜结果。** 只发一条 8 字节的消息，每轮最多写 2 字节。第几轮队列空？第几轮对端可以拿到完整一行？

```bash
(
set -eu
exe=$(mktemp /tmp/lak-tx.XXXXXX)
trap 'rm -f -- "$exe"' EXIT
cc -std=c99 -D_POSIX_C_SOURCE=200809L -Wall -Wextra -Werror -Wpedantic -pthread \
  -Icommunication/include -Iports/linux -Iexamples/linux \
  communication/src/*.c ports/linux/comm*.c \
  examples/linux/platform/demo_connection.c examples/linux/protocol/demo_protocol.c \
  -o "$exe" -x c - <<'C'
#include "platform/demo_connection.h"
#include "protocol/demo_protocol.h"
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>

int main(void)
{
    demo_connection_t c;
    comm_frame_t f;
    comm_link_t *link = &c.host.link;
    char wire[8];
    int rc = 1;
    if (!demo_connection_init(&c, &demo_device_protocol, true)) return 1;
    if (!demo_protocol_make_set_target(&f, 275) ||
        comm_frame_channel_push(&c.host.tx, &f, 0) != COMM_FRAME_CHANNEL_OK) goto done;
    /* 实验全程只有一个线程，直接读取核心队列深度。 */
    printf("before: TX=%zu\n", comm_frame_queue_size(&c.host.tx_queue.core));
    for (int i = 1; i <= 4; ++i) {
        if (comm_link_poll(link, 1) != COMM_LINK_OK) goto done;
        printf("poll=%d TX=%zu offset=%zu size=%zu left=%zu\n",
               i, comm_frame_queue_size(&c.host.tx_queue.core),
               link->output_offset, link->output_size,
               link->output_size - link->output_offset);
    }
    for (size_t used = 0; used < sizeof wire;) {
        ssize_t n = recv(c.sockets[1], wire + used, sizeof wire - used, MSG_DONTWAIT);
        if (n <= 0) goto done;
        used += (size_t)n;
    }
    if (memcmp(wire, "SET:275\n", 8) != 0) goto done;
    puts("peer: SET:275\\n");
    rc = 0;
done:
    if (!demo_connection_deinit(&c)) return 1;
    return rc;
}
C
"$exe"
)
```

**实测输出**

```text
before: TX=1
poll=1 TX=0 offset=2 size=8 left=6
poll=2 TX=0 offset=4 size=8 left=4
poll=3 TX=0 offset=6 size=8 left=2
poll=4 TX=0 offset=8 size=8 left=0
peer: SET:275\n
```

**复盘。** 这里只推进主机 link，最后由对端 socket 检查 8 个字节。没有执行设备解码、业务处理和回复。读取队列 core 的做法只用于这个无并发的实验。多线程产品要走受同步保护的接口。
