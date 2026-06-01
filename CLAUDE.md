# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 构建

```bash
mkdir -p build && cd build
cmake .. -DCMAKE_CXX_STANDARD=11
make -j${nproc}
```

产物：`lib/libmuduo_core.so`（动态库）和 `example/testserver`（示例可执行文件）。

开启调试日志：
```bash
cmake .. -DMUDEBUG=ON
```

## 运行示例

```bash
cd ..
./example/testserver
# Echo 服务器监听 0.0.0.0:8080
```

## 架构

这是陈硕 muduo 网络库的精简 C++11 实现，基于 **Multi-Reactor** 模型，遵循 **One Loop Per Thread** 原则。

### Reactor 核心三层（EventLoop → Poller → Channel）

- **EventLoop** — 事件循环。每个线程有且仅有一个 EventLoop（通过 `__thread` 线程局部变量保证）。拥有一个 `Poller` 和一个 `wakeupChannel_`（基于 eventfd）。`loop()` 调用 `poller_->poll()` 获取活跃 Channel，再逐个调用 `channel->handleEvent()` 分发事件。
- **Poller**（抽象基类）/ **EPollPoller**（唯一实现）— 封装 epoll。`updateChannel()`/`removeChannel()` 调用 `epoll_ctl`，`poll()` 调用 `epoll_wait` 并填充活跃 Channel 列表。`Poller::newDefaultPoller()` 默认创建 EPollPoller，仅当设置了环境变量 `MUDUO_USE_POLL` 时才走 poll 分支（当前未实现）。
- **Channel** — 封装文件描述符、感兴趣的事件（`events_`）和 Poller 返回的就绪事件（`revents_`）。持有四个回调（读/写/关闭/错误）。`tie()`/`tie_` 通过 weak_ptr 机制防止 Channel 所属对象（通常是 TcpConnection）销毁后仍执行回调。

### 线程模型与唤醒机制

- **EventLoopThread** — 封装一个运行 EventLoop 的线程。用 mutex + condition_variable 安全地将 loop 指针返回给调用者。
- **EventLoopThreadPool** — 管理 N 个 subLoop 的线程池。`getNextLoop()` 用轮询方式分配新连接到各个 subLoop。
- **唤醒机制** — 当 mainLoop 需要 subLoop 处理新连接时，通过 `queueInLoop()` 将回调入队，并调用 `wakeup()`（向 eventfd 写数据），从而唤醒阻塞在 `epoll_wait` 上的 subLoop。

### 服务端类（TcpServer → Acceptor → TcpConnection）

- **TcpServer** — 对外编程接口。用户设置回调（connection/message/writeComplete），调用 `setThreadNum()` 和 `start()` 启动服务。拥有一个运行在 baseLoop 上的 Acceptor，将新连接通过线程池轮询分发给 subLoop。
- **Acceptor** — 持有 `acceptSocket_` 监听端口。在 baseLoop 上 accept 新连接，回调 `TcpServer::newConnection`。
- **TcpConnection** — 表示一条 TCP 连接。拥有 Socket 和 Channel。维护四种状态（kDisconnected/kConnecting/kConnected/kDisconnecting）。`inputBuffer_` 接收数据，`outputBuffer_` 发送数据。继承 `enable_shared_from_this`，回调中通过 `shared_from_this()` 延长连接生命周期。
- **Buffer** — 双指针缓冲区（`readerIndex_`/`writerIndex_`），底层为 `std::vector<char>`。预留 8 字节 prependable 空间。`readFd()` 使用栈上 readv 实现 scatter-gather I/O，`writeFd()` 从可读区域发送数据。

### 工具类

- **Logger** — 单例，支持 INFO/ERROR/FATAL/DEBUG 四级。通过 `LOG_INFO`/`LOG_ERROR`/`LOG_FATAL`/`LOG_DEBUG` 宏使用。`LOG_DEBUG` 仅在定义 `MUDEBUG` 时编译生效。
- **Socket** — 文件描述符的 RAII 封装。提供 `bindAddress`/`listen`/`accept`/`shutdownWrite` 及 socket 选项设置。
- **InetAddress** — 封装 `sockaddr_in`。
- **Thread** — 封装 `std::thread`，缓存 tid，记录线程名和创建计数。
- **CurrentThread** — 通过 `__thread` 局部变量缓存 `syscall(SYS_gettid)` 获取的 tid，避免频繁系统调用。
- **Timestamp** — 微秒精度时间戳。
- **noncopyable** — 不可拷贝基类，delete 拷贝构造和赋值运算符。

### 新连接数据流

1. mainLoop 的 epoll 检测到监听 fd 可读 → `Acceptor::handleRead()` → `accept()` → 调用 `TcpServer::newConnection()`
2. `TcpServer::newConnection()` 通过轮询获取一个 subLoop，创建 TcpConnection 对象，调用 `subloop->runInLoop()` 将该连接的 Channel 注册到 subLoop 的 epoll 上
3. 如果当前线程不是 subLoop 所在线程，`runInLoop` 内部走 `queueInLoop` + `wakeup()` 唤醒 subLoop
4. subLoop 执行 pending 回调，完成 Channel 在其自身 epoll 上的注册

### 关键正确性机制

- `__thread EventLoop *t_loopInThisThread` 保证一个线程只有一个 EventLoop，在同一线程中创建第二个会触发 `LOG_FATAL`。
- `isInLoopThread()` 检查防止跨线程直接调用 — 非本线程调用会被入队并由目标 loop 唤醒执行。
- `Channel::tie()` 确保 Channel 回调执行期间，其所属的 TcpConnection（shared_ptr）不会被销毁。
- `doPendingFunctors` 在锁外通过 swap 取出回调队列再执行，避免回调内部再次调用 `queueInLoop` 时产生死锁。
