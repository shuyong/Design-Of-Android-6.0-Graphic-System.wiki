# 基于模式(pattern)的设计

对象分为主动对象和被动对象，主动对象内部包含一个线程，可以自动完成动作或改变状态，而一般的被动对象只能通过被其他对象调用才有所作为。在多线程程序中，经常把一个线程封装到主动对象里面。

* SurfaceFlinger
* DispSyncThread
* EventControlThread
* EventThread

pattern
* Thread Pool
* Command Pattern
* Active Object
* Half-Sync/Half-Async

## 架构设计与组合模式
Architecture
Integrated, 
Connected 
Patterns 

Design Patterns for Concurrency
* Producer-Consumer
* Active Object

Architectural Patterns for Concurrency
* Half-Sync/Half-Async

# SurfaceFlinger 的总体设计

如果有谁研读 SurfaceFlinger 程序的代码，不被里面庞杂臃肿的类，还有类之间相互调用的关系所迷惑，那他就没有认真读代码。

要想分析 SurfaceFlinger 程序的设计，从进程/线程间的消息流动，以及基于模式(pattern)的设计这两方面入手，也许能找到一条出路。

## SurfaceFlinger 中消息

SurfaceFlinger 程序的总体设计，是按照 Active Object 模式进行设计的。其中的 MessageQueue 类，就是内部消息汇总和分发的地方，也就是人们常说的消息泵(message pump)。

在 SurfaceFlinger 程序中主要有下列类型的消息：
* 在 Client / Server 模式下，跨进程的消息。接口(Interface)是 MessageBase。从 Binder thread 向 Main thread 发送。
* 由 queueBuffer() 操作触发的 requestNextVsync() 消息。从 Binder thread 向 EventThread 发送。
* 由 EventThread 向 Main thread 发送的 VSYNC(INVALIDATE) 消息。
* Main thread 自己向自己发送的消息：REFRESH & TRANSACTION。这样做主要是为了使得功能区域的边界清晰，所以把处理流程分段。这是应用了 Command Pattern。

MessageBase 的具体实现有:
* MessageCreateLayer
* MessageDestroyGLTexture
* MessageSetActiveConfig
* MessageScreenInitialized
* MessageSetPowerMode
* MessageCaptureScreen
* MessageCleanUpList

由前面的章节分析可知，在 SurfaceFlinger 中，在 Client / Server 模式下，跨越进程/线程的接口(Interface)的应用如下：

| No. |   Client's Class      | Interface               | Server's Class | Running on     | Cross type    |
|:---:|-----------------------|-------------------------|----------------|----------------|---------------|
| 1   | Surface               | IGraphicBufferProducer  | Layer          | Binder thread  | Cross process |
| 2   | SurfaceComposerClient | ISurfaceComposerClient  | Client         | Binder thread  | Cross process |
| 3   | ComposerService       | ISurfaceComposer        | SurfaceFlinger | Binder thread  | Cross process |
| 4   | SurfaceFlinger        | IDisplayEventConnection | EventThread    | mSFEventThread | Cross thread  |


SurfaceFlinger 的最主要的功能就是合成 Layer。代码运行在 SurfaceFlinger's main thread 中。上述运行在其它线程中的对象和主线程里的 SurfaceFlinger 是通过下面的消息和路径进行交互：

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

上述与合成操作相关的消息是串联激发的：

| No. | Caller                                    | Message                         | Message                  |
|:---:|-------------------------------------------|---------------------------------|--------------------------|
| 1   | IGraphicBufferProducer::queueBuffer()     | EventThread::requestNextVsync() | MessageQueue::INVALIDATE |
| 2   | EventThread::Connection::postEvent(VSYNC) | MessageQueue::INVALIDATE        | MessageQueue::REFRESH    |
| 3   | ISurfaceComposer::captureScreen()         | MessageQueue::TRANSACTION       | MessageCaptureScreen     |

* 当 Surface 调用 queueBuffer() 提交新帧的时候，SurfaceFlinger 不是立刻将新帧绘制到显示屏幕上，而是等待下一个 VSYNC 信号到达才开始合成和显示操作。在 Binder thread 中，SurfaceFlinger::signalLayerUpdate() 触发的是 EventThread::requestNextVsync() 消息，影响 mSFEventThread。
* 当下一个 VSYNC 信号到达，mSFEventThread 发送消息给 MessageQueue。在 Main thread，MessageQueue::eventReceiver() 收到 DISPLAY_EVENT_VSYNC 消息，就给自己发送 INVALIDATE 消息。
* 在 Main thread，在 SurfaceFlinger 的下一个消息处理循环，收到 INVALIDATE 消息，先调用 handleTransaction() 处理客户端的事务请求，再调用 handleMessageInvalidate() 锁定各层当前的 GraphicBuffer，最后调用 signalRefresh() 给自己发送 REFRESH 消息。
* 在 Main thread，在 SurfaceFlinger 的下一个消息处理循环，收到 REFRESH 消息，就立刻调用 handleMessageRefresh() 对已经锁定的 Layer 进行实际的合成和显示操作。
* 上述的执行步骤，是一个比较典型的 Command Pattern。

消息相关的各类的协作图：
![MessageQueue Component Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Message%20Queue%20Component%20Diagram.svg)

从 Surface 调用 queueBuffer() 到触发 EventThread::requestNextVsync() 消息的处理流程在前面的[[Listener 消息的流动](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E6%80%BB%E4%BD%93%E8%AE%BE%E8%AE%A1#listener-%E6%B6%88%E6%81%AF%E7%9A%84%E6%B5%81%E5%8A%A8)]章节中已经分析过，这里不再重复。

从 mSFEventThread 发送 VSYNC 消息到 Main thread 处理 INVALIDATE 消息的处理流程在前面的[[VSYNC 消息的流动](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E6%80%BB%E4%BD%93%E8%AE%BE%E8%AE%A1#vsync-%E6%B6%88%E6%81%AF%E7%9A%84%E6%B5%81%E5%8A%A8)]章节中已经分析过，这里不再重复。

MessageBase 接口(Interface)的处理流程的序列图如下：
![MessageBase Sequence Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Message%20Base%20Sequence%20Diagram.svg)

## 按照 Active Object 模式进行设计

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

Active Object 模式的主要参与者之间的关系：
![Active Object Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram.svg)

Active Object 模式的主要参与者的调用序列：
![Active Object Sequence Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20%20Sequence%20Diagram.svg)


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

除了 EventThread::Connection::postEvent() 运行在 mSFEventThread 中，剩下的所有的 Servant::method 都运行在 Main thread 中。



| No. | Participant     | Class                       |
|:---:|-----------------|-----------------------------|
| 1   | Proxy           | Client                      |
| 2   | MethodRequest   |                             |
| 3   | ActivationQueue | MessageQueue                |
| 4   | Scheduler       | SurfaceFlinger(main thread) |
| 5   | Servant         | SurfaceFlinger              |
| 6   | Future          | MessageBase                 |

外部消息相关的类的关系图：
![Active Object Class Diagram - SurfaceComposerClient](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram%20-%20SurfaceComposerClient.svg)

外部消息相关的调用序列图：
![Active Object Sequence Diagram - SurfaceComposerClient](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20%20Sequence%20Diagram%20-%20SurfaceComposerClient.svg)

VSYNC 相关的类的关系图：
![Active Object Class Diagram - EventThread](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram%20-%20EventThread.svg)

VSYNC 相关的调用序列图：
![Active Object Sequence Diagram - EventThread](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Sequence%20Diagram%20-%20EventThread.svg)

内部消息相关的类的关系图：
![Active Object Class Diagram - internal](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Class%20Diagram%20-%20internal.svg)

内部消息相关的调用序列图：
![Active Object Sequence Diagram - internal](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/server-design/Active%20Object%20Sequence%20Diagram%20-%20internal.svg)


## 架构设计与组合模式







画图。参见文档。

# SurfaceFlinger

## SurfaceFlinger 的切分


SurfaceFlinger Component Diagram ???

# Hardware Composer

# RenderEngine


# 算法
合成流程中的算法

如果超时了怎么办？

# 参考文件
1. [SurfaceFlinger and Hardware Composer](https://source.android.com/devices/graphics/arch-sf-hwc)
1. [SurfaceTexture](https://source.android.com/devices/graphics/arch-st)
1. [Android graphic system (SurfaceFlinger) : Design Pattern's perspective](https://www.slideshare.net/BinChen3/android-graphic-system-surface-flinger-patternsperspective-external-version)
1. [Java多线程编程实战指南（设计模式篇）](http://www.broadview.com.cn/book/506)

