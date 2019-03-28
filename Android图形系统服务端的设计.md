[[_TOC_]]

# SurfaceFlinger 的总体设计 #

如果有谁研读 SurfaceFlinger 程序的代码，不被里面众多庞杂臃肿的类，还有类与类之间迷宫一样相互调用的关系所迷惑，那他就没有认真读代码。

要想分析 SurfaceFlinger 程序的设计，从进程/线程间的消息流动，以及基于模式(pattern)的设计这两方面入手，也许能找到一条出路。

## SurfaceFlinger 中消息与传递路径 ##

SurfaceFlinger 程序的总体设计，是按照 Active Object 模式进行设计的。其中的 MessageQueue 类，就是内部消息汇总和分发的地方，也就是开发者常说的消息泵(message pump)。

SurfaceFlinger 程序的主线程，是一个传统的消息处理循环：
```C++
00) SurfaceFlinger::run()
  01) SurfaceFlinger::waitForEvent()
    02) MessageQueue::waitMessage()
      03) Looper::pollOnce(-1)
        04) epoll_wait
        04) MessageQueue::Handler::handleMessage(MessageType)
```

循环代码里表面上只处理3个消息：
* INVALIDATE: 代表 VSYNC 信号到达。主线程先批量处理客户端的事务(transaction)请求，再锁定(latch)各层的 Buffer。最后给自己发送一个 REFRESH 消息。这样做主要是为了使得功能区域的边界清晰，所以把处理流程分段。这是应用了 Command Pattern。
* REFRESH: 主线程进行实际的合成工作。
* TRANSACTION: 通常的事务(transaction)处理是在 VSYNC 信号到达时批量处理。但是客户的 CaptureScreen 请求是异步到达，而事务(transaction)处理也会影响实际的显示效果，所以需要立即处理当前积留的事务(transaction)。主线程就给自己发送一个 TRANSACTION 消息，同步处理完当前积留的事务(transaction)后再截取屏幕内容。

但是，在 Android 提供的 Looper 类中，都是用 Message-MessageHandler 绑定方式的消息处理机制，在每次循环，在 Looper::pollOnce() 方法中得到处理。本质上，继承至 MessageHandler 接口的 MessageBase 与 MessageQueue::Handler 都是用这个机制在主线程的循环里处理消息。

INVALIDATE / REFRESH / TRANSACTION 这3个消息，用的是 MessageQueue::Handler 处理路径。

而跨进程的消息，用的是 MessageBase 处理路径。MessageBase 接口(Interface)的具体实现有:
* MessageCreateLayer
* MessageDestroyGLTexture
* MessageSetActiveConfig
* MessageScreenInitialized
* MessageSetPowerMode
* MessageCaptureScreen
* MessageCleanUpList

最终，再加上 VSYNC 信号的处理，在 SurfaceFlinger 程序中主要有下列类型的消息：
* 在 Client / Server 模式下，跨进程的消息，用 MessageBase 处理路径。从 Binder thread 向 Main thread 发送。
* 由 queueBuffer() 操作触发的 requestNextVsync() 消息。从 Binder thread 向 EventThread 发送。
* 由 EventThread 向 Main thread 发送的 VSYNC(INVALIDATE) 消息。用 MessageQueue::Handler 处理路径。
* Main thread 自己向自己发送的消息：REFRESH & TRANSACTION。用 MessageQueue::Handler 处理路径。

由前面的章节分析可知，在 SurfaceFlinger 中，在 Client / Server 模式下，跨越进程/线程的接口(Interface)的调用路径如下：

| No. |   Client's Class      | Interface               | Server's Class | Running on     | Cross type    |
|:---:|-----------------------|-------------------------|----------------|----------------|---------------|
| 1   | Surface               | IGraphicBufferProducer  | Layer          | Binder thread  | Cross process |
| 2   | SurfaceComposerClient | ISurfaceComposerClient  | Client         | Binder thread  | Cross process |
| 3   | ComposerService       | ISurfaceComposer        | SurfaceFlinger | Binder thread  | Cross process |
| 4   | SurfaceFlinger        | IDisplayEventConnection | EventThread    | mSFEventThread | Cross thread  |

SurfaceFlinger 主线程中的代码的最主要的功能就是合成 Layer，运行在 Main thread 中。上述运行在其它线程中的对象和 SurfaceFlinger 对象就是通过下面11种消息和传递路径进行交互：

| No. | Caller                                            | Callee                                   | Message                         | SurfaceFlinger method              |
|:---:|---------------------------------------------------|------------------------------------------|---------------------------------|------------------------------------|
| 1   | IGraphicBufferProducer::queueBuffer()             | Layer::onFrameAvailable()                | EventThread::requestNextVsync() | signalLayerUpdate()                |
| 2   | IGraphicBufferProducer::~IGraphicBufferProducer() | MonitoredProducer::~MonitoredProducer()  | MessageCleanUpList              | mGraphicBufferProducerList         |
| 3   | ISurfaceComposerClient::createSurface()           | Client::createSurface()                  | MessageCreateLayer              | createLayer()                      |
| 4   | ISurfaceComposerClient::destroySurface()          | Layer::~Layer()                          | MessageDestroyGLTexture         | getRenderEngine().deleteTextures() |
| 5   | ISurfaceComposer::setActiveConfig()               | SurfaceFlinger::setActiveConfig()        | MessageSetActiveConfig          | setActiveConfigInternal()          |
| 6   | ISurfaceComposer::setPowerMode()                  | SurfaceFlinger::setPowerMode()           | MessageSetPowerMode             | setPowerModeInternal()             |
| 7   | ISurfaceComposer::captureScreen()                 | SurfaceFlinger::captureScreen()          | MessageCaptureScreen            | captureScreenImplLocked()          |
| 8   | SurfaceFlinger::init()                            | SurfaceFlinger::initializeDisplays()     | MessageScreenInitialized        | onInitializeDisplays()             |
| 9   | EventThread::Connection::postEvent(VSYNC)         | MessageQueue::eventReceiver(VSYNC)       | MessageQueue::INVALIDATE        | onMessageReceived(INVALIDATE)      |
|10   | SurfaceFlinger::signalRefresh()                   | MessageQueue::refresh()                  | MessageQueue::REFRESH           | onMessageReceived(REFRESH)         |
|11   | ISurfaceComposer::captureScreen()                 | MessageQueue::invalidateTransactionNow() | MessageQueue::TRANSACTION       | onMessageReceived(TRANSACTION)     |

其中与合成操作相关的消息是串联激发的：

| No. | Caller                                    | Message                         | Message                  |
|:---:|-------------------------------------------|---------------------------------|--------------------------|
| 1   | IGraphicBufferProducer::queueBuffer()     | EventThread::requestNextVsync() | MessageQueue::INVALIDATE |
| 2   | EventThread::Connection::postEvent(VSYNC) | MessageQueue::INVALIDATE        | MessageQueue::REFRESH    |
| 3   | ISurfaceComposer::captureScreen()         | MessageQueue::TRANSACTION       | MessageCaptureScreen     |

* 当 Surface 调用 queueBuffer() 提交新帧的时候，SurfaceFlinger 不是立刻将新帧绘制到显示屏幕上，而是等待下一个 VSYNC 信号到达才开始合成和显示操作。在 Binder thread 中，SurfaceFlinger::signalLayerUpdate() 触发的是 EventThread::requestNextVsync() 消息，影响 mSFEventThread。
* 当下一个 VSYNC 信号到达，mSFEventThread 发送消息给 MessageQueue。在 Binder thread，MessageQueue::eventReceiver() 收到 DISPLAY_EVENT_VSYNC 消息，就给 Main thread 发送 INVALIDATE 消息。
* 在 Main thread，在 SurfaceFlinger 的下一个消息处理循环，收到 INVALIDATE 消息，先调用 handleTransaction() 处理客户端的事务请求，再调用 handleMessageInvalidate() 锁定各层当前的 GraphicBuffer，最后调用 signalRefresh() 给自己发送 REFRESH 消息。
* 在 Main thread，在 SurfaceFlinger 的下一个消息处理循环，收到 REFRESH 消息，就立刻调用 handleMessageRefresh() 对已经锁定的 Layer 进行实际的合成和显示操作。
* 上述的执行步骤，是一个比较典型的 Command Pattern。

与消息相关的各类的协作图如下：
![MessageQueue Component Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Message%20Queue%20Component%20Diagram.svg)

从 Surface 调用 queueBuffer() 到触发 EventThread::requestNextVsync() 消息的处理流程在前面的[[Listener 消息的流动](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E6%80%BB%E4%BD%93%E8%AE%BE%E8%AE%A1#listener-%E6%B6%88%E6%81%AF%E7%9A%84%E6%B5%81%E5%8A%A8)]章节中已经分析过，这里不再重复。

从 mSFEventThread 发送 VSYNC 消息到 Main thread 处理 INVALIDATE 消息的处理流程在前面的[[VSYNC 消息的流动](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E6%80%BB%E4%BD%93%E8%AE%BE%E8%AE%A1#vsync-%E6%B6%88%E6%81%AF%E7%9A%84%E6%B5%81%E5%8A%A8)]章节中已经分析过，这里不再重复。

MessageBase 接口(Interface)的抽象处理流程的序列图如下：
![MessageBase Sequence Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Message%20Base%20Sequence%20Diagram.svg)

## 按照 Active Object 模式进行设计 ##

根据[[Java多线程编程实战指南（设计模式篇）](http://www.broadview.com.cn/book/506)]一书第8章的描述，Active Object 模式的主要参与者和职责如下：
* Proxy: 负责对外暴露异步方法接口。
  + asyncService: 该异步方法负责创建与该方法相应的 MethodRequest 参与者实例，并将其提交给 Scheduler 参与者实例。该方法的返回值是一个 Future 参与者实例，客户端代码可以通过它获得异步方法对应的任务的执行结果。
* MethodRequest: 负责将客户端代码对 Proxy 实例的异步方法的调用封装为一个对象。该对象保留了异步方法的名称以及客户端代码传递的参数等上下文信息。它使得 Proxy 的异步方法的调用和执行分离成为可能。
  + call: 根据其所属 MethodRequest 实例所包含的上下文信息调用 Servant 实例的相应方法。
* ActivationQueue: 缓冲区，用于临时存储由 Proxy 的异步方法被调用时所创建的 MethodRequest 实例。
  + enqueue: 将 MethodRequest 实例放入缓冲区。
  + dequeue: 从缓冲区中取出一个 MethodRequest 实例。
* Scheduler: 负责将 Proxy 的异步方法所创建的 MethodRequest 实例存入其维护的缓冲区中，并根据一定的调度策略，对其维护的缓冲区中的 MethodRequest 实例进行执行。其调度策略可以根据实际需要来定，如 FIFO、LIFO 和根据 MethodRequest 中包含的信息所定的优先级等。
  + enqueue: 接收一个 MethodRequest 实例，并将其存入缓冲区。
  + dispatch: 反复地从缓冲区中取出 MethodRequest 实例进行执行。
* Servant: 负责 Proxy 所暴露的异步方法的具体实现。
  + method: 执行 Proxy 所暴露的异步方法对应的任务。
* Future: 负责存储和获取 Active Object 异步方法的执行结果。
  + get: 获取异步方法对应的任务的执行结果。
  + set: 设置异步方法对应的任务的执行结果。

Active Object 模式的主要参与者之间的关系的示意图如下：
![Active Object Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram.svg)

Active Object 模式的主要参与者的常见调用序列如下：
![Active Object Sequence Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20%20Sequence%20Diagram.svg)

对应到前面的11种消息和传递路径，就有如下表格的角色和职责划分。其中的 Servant 角色，除了 EventThread::Connection::postEvent() 运行在 mSFEventThread 中，剩下的所有的 Servant::method，也就是 SurfaceFlinger 中的方法，都运行在 Main thread 中。

| No. | Client                                       | Interface                                         | Proxy                                    | MethodRequest::call                 | ActivationQueue::enqueue    | ActivationQueue::dequeue    | Scheduler::enqueue       | Scheduler::dispatch | Servant::method                                     | Future::get                       |
|:---:|----------------------------------------------|---------------------------------------------------|------------------------------------------|-------------------------------------|-----------------------------|-----------------------------|--------------------------|---------------------|-----------------------------------------------------|-----------------------------------|
| 1   | Surface::queueBuffer()                       | IGraphicBufferProducer::queueBuffer()             | Layer::onFrameAvailable()                | EventThread::requestNextVsync()     | Condition::broadcast()      | Condition::wait()           | pthread_cond_broadcast() | pthread_cond_wait() | EventThread::Connection::postEvent()                | N/A                               |
| 2   | SurfaceComposerClient::destroySurface()      | IGraphicBufferProducer::~IGraphicBufferProducer() | MonitoredProducer::~MonitoredProducer()  | MessageCleanUpList::handler()       | MessageQueue::postMessage() | MessageQueue::waitMessage() | Looper::sendMessage()    | Looper::pollOnce()  | SurfaceFlinger::mGraphicBufferProducerList.remove() | N/A                               |
| 3   | SurfaceComposerClient::createSurface()       | ISurfaceComposerClient::createSurface()           | Client::createSurface()                  | MessageCreateLayer::handler()       | MessageQueue::postMessage() | MessageQueue::waitMessage() | Looper::sendMessage()    | Looper::pollOnce()  | SurfaceFlinger::createLayer()                       | MessageCreateLayer::getResult()   |
| 4   | SurfaceComposerClient::destroySurface()      | ISurfaceComposerClient::destroySurface()          | SurfaceFlinger::deleteTextureAsync()     | MessageDestroyGLTexture::handler()  | MessageQueue::postMessage() | MessageQueue::waitMessage() | Looper::sendMessage()    | Looper::pollOnce()  | RenderEngine::deleteTextures()                      | N/A                               |
| 5   | SurfaceComposerClient::setActiveConfig()     | ISurfaceComposer::setActiveConfig()               | SurfaceFlinger::setActiveConfig()        | MessageSetActiveConfig::handler()   | MessageQueue::postMessage() | MessageQueue::waitMessage() | Looper::sendMessage()    | Looper::pollOnce()  | SurfaceFlinger::setActiveConfigInternal()           | N/A                               |
| 6   | SurfaceComposerClient::setDisplayPowerMode() | ISurfaceComposer::setPowerMode()                  | SurfaceFlinger::setPowerMode()           | MessageSetPowerMode::handler()      | MessageQueue::postMessage() | MessageQueue::waitMessage() | Looper::sendMessage()    | Looper::pollOnce()  | SurfaceFlinger::setPowerModeInternal()              | N/A                               |
| 7   | ScreenshotClient::capture()                  | ISurfaceComposer::captureScreen()                 | SurfaceFlinger::captureScreen()          | MessageCaptureScreen::handler()     | MessageQueue::postMessage() | MessageQueue::waitMessage() | Looper::sendMessage()    | Looper::pollOnce()  | SurfaceFlinger::captureScreenImplLocked()           | MessageCaptureScreen::getResult() |
| 8   | SurfaceFlinger::init()                       | (inside of process)                               | SurfaceFlinger::initializeDisplays()     | MessageScreenInitialized::handler() | MessageQueue::postMessage() | MessageQueue::waitMessage() | Looper::sendMessage()    | Looper::pollOnce()  | SurfaceFlinger::onInitializeDisplays()              | N/A                               |
| 9   | EventThread::Connection::postEvent(VSYNC)    | (inside of process)                               | MessageQueue::eventReceiver(VSYNC)       | MessageQueue::INVALIDATE            | MessageQueue::Handler::dispatchInvalidate()  | MessageQueue::Handler::handleMessage(INVALIDATE)  | Looper::sendMessage() | Looper::pollOnce() | SurfaceFlinger::onMessageReceived(INVALIDATE)  | N/A |
|10   | SurfaceFlinger::signalRefresh()              | (inside of process)                               | MessageQueue::refresh()                  | MessageQueue::REFRESH               | MessageQueue::Handler::dispatchRefresh()     | MessageQueue::Handler::handleMessage(REFRESH)     | Looper::sendMessage() | Looper::pollOnce() | SurfaceFlinger::onMessageReceived(REFRESH)     | N/A |
|11   | ScreenshotClient::capture()                  | ISurfaceComposer::captureScreen()                 | MessageQueue::invalidateTransactionNow() | MessageQueue::TRANSACTION           | MessageQueue::Handler::dispatchTransaction() | MessageQueue::Handler::handleMessage(TRANSACTION) | Looper::sendMessage() | Looper::pollOnce() | SurfaceFlinger::onMessageReceived(TRANSACTION) | N/A |

在 SurfaceFlinger 程序里应用到的 Active Object 模式，是一个根据其应用特点高度定制的 Active Object 模式。在上表里的角色划分可知，有些类在不同的路径中有不同的角色。在 SurfaceFlinger 程序中整个 Active Object 模式的设计，大概有3种模型。

### VSYNC 消息的处理流程 ###

VSYNC 消息的处理流程不是很明显的 Active Object 模式。但是从设计中也可以看到线程的相互间的影响和消息的串联触发关系。

| No. | Participant     | Class                   |
|:---:|-----------------|-------------------------|
| 0   | Client          | Surface                 |
| 1   | Proxy           | Layer                   |
| 2   | MethodRequest   | EventThread             |
| 3   | ActivationQueue | Condition               |
| 4   | Scheduler       | pthread                 |
| 5   | Servant         | EventThread::Connection |
| 6   | Future          | N/A                     |

VSYNC 相关的类的关系图：
![Active Object Class Diagram - EventThread](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram%20-%20EventThread.svg)

VSYNC 相关的类的调用序列图：
![Active Object Sequence Diagram - EventThread](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Sequence%20Diagram%20-%20EventThread.svg)

### 内部消息的处理流程 ###

内部消息的处理流程不是很典型的 Active Object 模式。但是从设计中也可以看到消息的串联触发关系，以及批量处理事务(Commit transaction)的时机，也就是处理外部消息的时机，是在 VSYNC 消息到达之后。

| No. | Participant     | Class                   |
|:---:|-----------------|-------------------------|
| 0   | Client          | EventThread::Connection |
| 1   | Proxy           | MessageQueue            |
| 2   | MethodRequest   | MessageQueue::enum      |
| 3   | ActivationQueue | MessageQueue::Handler   |
| 4   | Scheduler       | Looper                  |
| 5   | Servant         | SurfaceFlinger          |
| 6   | Future          | N/A                     |

内部消息相关的类的关系图：
![Active Object Class Diagram - internal](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram%20-%20internal.svg)

内部消息相关的类的调用序列图：
![Active Object Sequence Diagram - internal](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Sequence%20Diagram%20-%20internal.svg)

### 外部消息的处理流程 ###

跨进程的外部消息的处理流程，也就是事务(transaction)处理流程，是异步处理流程，是最经典的 Active Object 模式。

我们以 MessageCreateLayer 消息处理流程来看 Active Object 模式的设计。其中各类的角色划分如下：

| No. | Participant     | Class                 |
|:---:|-----------------|-----------------------|
| 0   | Client          | SurfaceComposerClient |
| 1   | Proxy           | Client                |
| 2   | MethodRequest   | MessageCreateLayer    |
| 3   | ActivationQueue | MessageQueue          |
| 4   | Scheduler       | Looper                |
| 5   | Servant         | SurfaceFlinger        |
| 6   | Future          | MessageCreateLayer    |

外部消息相关的类的关系图如下：
![Active Object Class Diagram - SurfaceComposerClient](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram%20-%20SurfaceComposerClient.svg)

外部消息相关的类的调用序列图如下：
![Active Object Sequence Diagram - SurfaceComposerClient](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20%20Sequence%20Diagram%20-%20SurfaceComposerClient.svg)

## 架构设计与组合模式 ##

在 SurfaceFlinger 程序里应用了 Active Object 设计模式，主要是考虑到以下几点：
* 在 SurfaceFlinger 程序里最主要的功能就是合成各层的内容。同时这也是最耗时的功能。在操作过程中不可打断，否则显示内容会出问题。
* 同时客户端软件提交的事务请求也需要尽快响应。这些请求数量大，同时又大多是耗时不长的功能。
* 在现代的 SoC 大多是多核异构解决方案，为并发设计提供了可能。同时，GPU 和 HWComposer 硬件的操作特点，最好是批量和同步完成。

Active Object 模式属于并发设计模式(Design Patterns for Concurrency)，对应到并发架构模式(Architectural Patterns for Concurrency)，就是半同步/半异步(Half-sync/Half-async)模式。Active Object 模式和 Half-sync/Half-async 模式，它们两个是对同一件事情不同视角的描述。半同步/半异步(Half-sync/Half-async)模式是一个分层架构。它包含三个层次：异步任务层、同步任务层和队列层。半同步/半异步(Half-sync/Half-async)模式的核心思想是如何将系统中的任务进行恰当的分解，使各个子任务落入合适的层次中。在 SurfaceFlinger 里，Surface 发送来的请求，数量大，又是轻量级，所以需要异步处理，以提高响应度。对合成操作，要求一致性高，又是重量级，所以在同步任务里完成。

再回到设计模式。Android 图形系统最根本的就是 Producer-Consumer 模式。而 Active Object 模式就是 Producer-Consumer 模式的一种变种。同样的， Thread Pool 模式也是 Producer-Consumer 模式的一种变种。在 SurfaceFlinger 程序里同样应用了 Thread Pool 设计模式。

| No. | Thread             | Count |
|:---:|--------------------|------:|
| 1   | Binder thread      | 4     |
| 2   | HW VSYNC(maybe)    | 1     |
| 3   | DispSyncThread     | 1     |
| 4   | EventControlThread | 1     |
| 5   | EventThread        | 2     |
| 6   | Main thread        | 1     |
|     |                    |       |
|     | Total              | 10    |

由此可见，SurfaceFlinger 里面的角色就是采用 Thread Pool 模式来实现。跨进程交互的 Binder 接口被限定为4个线程。此外的其它角色都对应一个线程，每个线程从自己的任务队列里顺序处理任务请求。这样既提高了业务吞吐量又提高了任务的响应能力。

所有这一切，都是为了利用多核异构方案，增加并行的可能。例如：
* 不直接涉及 SurfaceFlinger 类中方法的事务请求，例如生产端循环的 dequeueBuffer / queueBuffer 操作，就是在 Binder thread 中随机到达并完成返回。而消费端循环的 acquireBuffer / releaseBuffer 操作，则是在 Main thread 中定时完成。
* 同样的，直接涉及 SurfaceFlinger 类中方法的事务请求，则是在 Binder thread 中随机到达，在 Main thread 中定时完成。
* 能延后处理的任务就要延后处理，让事务请求尽快返回，尽可能不在 Main thread 中执行与合成无关的操作。例如对 MessageCreateLayer 消息的处理，返回时，并没有为对应的 BufferQueue 申请 GraphicBuffer。只有在需要时，BufferQueue 才会为 Surface-Layer 申请 GraphicBuffer。这时是在 Binder thread 中完成，不会影响 Main thread 中的操作。
* 另外，根据显示是由 VSYNC 信号驱动的特点，协调生产端和消费端的速率，使得两端趋向于同步错位运行。这就是编舞者(Choreographer)项目的目标。

从这里也可以看到[[实际项目里相位偏移量的设置](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E6%80%BB%E4%BD%93%E8%AE%BE%E8%AE%A1#%E5%AE%9E%E9%99%85%E9%A1%B9%E7%9B%AE%E9%87%8C%E7%9B%B8%E4%BD%8D%E5%81%8F%E7%A7%BB%E9%87%8F%E7%9A%84%E8%AE%BE%E7%BD%AE)]一节中所讨论的 SurfaceFlinger 程序的合成操作要先于 Application 程序的渲染操作启动的合理性：
* N# HW_VSYNC 信号到达，HWComposer 模块底层将 Loop N-1 中合成好的 framebuffer N-1 送到显示设备上。
* HW_VSYNC 信号过了 sfVsyncPhaseOffsetNs 纳秒，SurfaceFlinger 程序收到 VSYNC-sf 消息，开始 Loop N，进行合成操作。
  + 从 Loop N-1 看，大多数 Application 程序已经完成了上一帧的渲染操作，在 Binder thread 中开始提交新帧。所以没有多少用户在竞争 GPU。
  + 从当前看，HWComposer 模块底层应该已经向底层硬件提交了显示申请，不会多用 CPU。
  + 合成分成两个阶段。第一阶段是部分 Layer 采用 GPU 进行合成。这时候 SurfaceFlinger 程序的 Main thread 是最主要的 CPU 和 GPU 的用户。
* HW_VSYNC 信号过了 vsyncPhaseOffsetNs 纳秒，各个 Application 程序收到 VSYNC-app 消息，开始进行渲染操作。
  + 因为 vsyncPhaseOffsetNs 晚于 sfVsyncPhaseOffsetNs 启动，所以这时候 SurfaceFlinger 程序采用 GPU 进行合成的任务应该完成了部分，Application 程序可以竞争到一些 GPU 资源。
  + 接着，SurfaceFlinger 程序的合成任务进入第二阶段，采用 HWComposer 模块合成剩下的 Layer。
  + 这时候 GPU 资源主要由 Application 程序使用。而 HWComposer 模块应该完成了显示工作，可以交给 Main thread 用来进行合成工作。
* SurfaceFlinger 程序必须在 N+1# HW_VSYNC 信号到达前完成 framebuffer N 的合成工作。它的合成时间有
  + `16666667 - sfVsyncPhaseOffsetNs` 纳秒
  + 需要让这个值尽可能的大，以便 SurfaceFlinger 程序有更多的时间进行合成。
* 对于 Application 程序程序来说，当前渲染的 frame 要想在 Loop N+1 时能提交合成，它的渲染时间有
  + `16666667 - (vsyncPhaseOffsetNs - sfVsyncPhaseOffsetNs)` 纳秒
  + 需要让这个值尽可能的大，以便 Application 程序有更多的时间进行渲染。
* 但是这两个相位偏移量又不能为"0"，否则显示、合成与渲染任务在同一时间爆发，会让系统负荷更糟糕。所以这两个相位偏移量的选择真是煞费苦心。需要选择很多场景做很多实验，然后要通盘考虑才行。
* 所以，在一个 VSYNC 事件中，显示操作先于合成操作，合成操作先于渲染操作，显示设备开始显示帧 N，SurfaceFlinger 开始为帧 N+1 合成窗口，应用处理等待的输入并生成帧 N+2。这是一个负载均衡的、合理的、可长期运转的方案。

另外，在 SurfaceFlinger 程序的实现细节上，还应用了几种设计模式：
* 跨进程接口(Interface)的实现，应用了 Proxy 模式和 Observer 模式。
* 对 VSYNC 信号的处理，应用了命令模式(Command Pattern)。
* 在 Active Object 模式中，为获取异步任务的结果，应用了 Promise 模式。
* 对应 Active Object 模式，一般同时会应用 Monitor Object 模式。在 SurfaceFlinger 程序里，这个模式并不明显，但也通过 Mutex 类来保护危险区域的代码。保证在多核条件下，在任一时间内，只有唯一的公共的成员方法，被唯一的线程所执行。
* 对于 Thread Pool 模式的结束，应用了 Two-phase Termination 模式。

总之，像 SurfaceFlinger 这样有着复杂需求的大程序里，要根据应用特点，需要应用多种设计模式，才能可靠高效地实现需求。

# SurfaceFlinger 类的设计 #

## SurfaceFlinger 类的切分 ##

对象分为主动对象和被动对象，主动对象内部包含一个线程，可以自动完成动作或改变状态，而一般的被动对象只能通过被其他对象调用才有所作为。在多线程程序中，经常把一个线程封装到主动对象里面。

* SurfaceFlinger
* DispSyncThread
* EventControlThread
* EventThread



SurfaceFlinger Component Diagram ???

# HWComposer 类的设计 #

# RenderEngine 类的设计 #


# 合成流程中的算法 #

这里简单回顾在 Main thread 中合成操作相关的消息处理流程，就是为了处理这3个消息：
* INVALIDATE
* REFRESH
* TRANSACTION
```C++
00) SurfaceFlinger::run() - Main thread
  01) SurfaceFlinger::waitForEvent()
    02) MessageQueue::waitMessage()
      03) Looper::pollOnce(-1)
        04) epoll_wait
        04) MessageQueue::Handler::handleMessage(MessageType)
          05) case INVALIDATE:
          05) case REFRESH:
          05) case TRANSACTION:
```

VSYNC 信号到达后，会进行 INVALIDATE 消息处理，接着会触发 REFRESH 消息，在下一个循环中会进行 REFRESH 消息处理：
```C++
00) MessageQueue::cb_eventReceiver() - Binder thread
  01) MessageQueue::eventReceiver(DISPLAY_EVENT_VSYNC)
    02) MessageQueue::Handler::dispatchInvalidate()
      03) Looper::sendMessage(MessageQueue::INVALIDATE)

next loop: - Main thread
case INVALIDATE:
03) Looper::pollOnce(-1)
  04) epoll_wait
  04) MessageQueue::Handler::handleMessage(MessageQueue::INVALIDATE)
    05) SurfaceFlinger::onMessageReceived(MessageQueue::INVALIDATE)
      06) SurfaceFlinger::handleMessageTransaction()
        07) SurfaceFlinger::handleTransaction()
          08) SurfaceFlinger::handleTransactionLocked()
            09) Traversal of the children, perform the transaction for each of them if needed
            09) Perform display own transactions if needed
            09) Walk through all the layers in currentLayers, and update their transform hint.
            09) Perform our own transaction if needed
            09) some layers might have been removed, so we need to update the regions they're exposing.
            09) SurfaceFlinger::commitTransaction()
              10) // Notify removed layers now that they can't be drawn from
              10) mLayersPendingRemoval[i]->onRemoved();
              10) Condition::broadcast()
          08) // here the transaction has been committed
      06) SurfaceFlinger::handleMessageInvalidate()
        07) // latch a new buffer if available and compute the dirty region.
        07) SurfaceFlinger::handlePageFlip()
          08) dirty layer -> Layer::latchBuffer()
            09) SurfaceFlingerConsumer::updateTexImage()
          08) // Only continue with the refresh if there is actually new work to do
          08) return !layersWithQueuedFrames.empty();
        07) // Returns whether a new buffer has been latched
      06) SurfaceFlinger::signalRefresh()
        07) // sends REFRESH message immediately
        07) MessageQueue::refresh()
          08) MessageQueue::Handler::dispatchRefresh()
            09) Looper::sendMessage(MessageQueue::REFRESH)

next loop: - Main thread
case REFRESH:
03) Looper::pollOnce(-1)
  04) epoll_wait
  04) MessageQueue::Handler::handleMessage(MessageQueue::REFRESH)
    05) SurfaceFlinger::onMessageReceived(MessageQueue::REFRESH)
      06) SurfaceFlinger::handleMessageRefresh()
        07) SurfaceFlinger::preComposition();
        07) SurfaceFlinger::rebuildLayerStacks();
        07) SurfaceFlinger::setUpHWComposer();
        07) SurfaceFlinger::doDebugFlashRegions();
        07) SurfaceFlinger::doComposition();
        07) SurfaceFlinger::postComposition();
```

TRANSACTION 消息会在客户端发送 CaptureScreen 请求时触发。相关的处理流程和 INVALIDATE 消息处理的一段代码一样：
```C++
case TRANSACTION:
03) Looper::pollOnce(-1)
  04) epoll_wait
  04) MessageQueue::Handler::handleMessage(MessageQueue::TRANSACTION)
    05) SurfaceFlinger::onMessageReceived(MessageQueue::TRANSACTION)
      06) handleMessageTransaction()
        07) SurfaceFlinger::handleTransaction()
          08) SurfaceFlinger::handleTransactionLocked()
            09) Traversal of the children, perform the transaction for each of them if needed
            09) Perform display own transactions if needed
            09) Walk through all the layers in currentLayers, and update their transform hint.
            09) Perform our own transaction if needed
            09) some layers might have been removed, so we need to update the regions they're exposing.
            09) SurfaceFlinger::commitTransaction()
              10) // Notify removed layers now that they can't be drawn from
              10) mLayersPendingRemoval[i]->onRemoved();
              10) Condition::broadcast()
          08) // here the transaction has been committed
```

我们这里主要关注页面更新流程算法和合成操作流程算法：
* handleMessageInvalidate()
* handleMessageRefresh()

handleMessageInvalidate() 方法的调用流程如下：
```C++
06) SurfaceFlinger::handleMessageInvalidate()
  07) // latch a new buffer if available and compute the dirty region.
  07) SurfaceFlinger::handlePageFlip()
    08) dirty layer -> Layer::latchBuffer()
      09) SurfaceFlingerConsumer::updateTexImage()
    08) // Only continue with the refresh if there is actually new work to do
    08) return !layersWithQueuedFrames.empty();
  07) // Returns whether a new buffer has been latched
```

handleMessageRefresh() 方法的调用流程如下：
```C++
06) SurfaceFlinger::handleMessageRefresh()
  07) SurfaceFlinger::preComposition();     //合成前的准备
  07) SurfaceFlinger::rebuildLayerStacks(); //重新构建 Layer 栈: z-order
  07) SurfaceFlinger::setUpHWComposer();    //HWComposer的设定
  07) SurfaceFlinger::doDebugFlashRegions();//显示调试信息
  07) SurfaceFlinger::doComposition();      //正式合成工作
  07) SurfaceFlinger::postComposition();    //合成的后期工作
```

## Rect 类与 Region 类的功能 ##

## 页面更新流程算法 ##

## 合成操作流程算法 ##


如果超时了怎么办？

# 参考文件
1. [SurfaceFlinger and Hardware Composer](https://source.android.com/devices/graphics/arch-sf-hwc)
1. [SurfaceTexture](https://source.android.com/devices/graphics/arch-st)
1. [Android graphic system (SurfaceFlinger) : Design Pattern's perspective](https://www.slideshare.net/BinChen3/android-graphic-system-surface-flinger-patternsperspective-external-version)
1. [Java多线程编程实战指南（设计模式篇）](http://www.broadview.com.cn/book/506)

