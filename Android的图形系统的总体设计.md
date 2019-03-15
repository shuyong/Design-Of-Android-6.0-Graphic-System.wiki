
# 背景知识
要了解 Android 图形系统，需首先了解后台的 BufferQueue 和 gralloc HAL。

Gralloc：需要使用图形内存分配器 (Gralloc) 来分配图像生产方请求的内存。 

BufferQueue 将可生成图形数据缓冲区的组件（生产者）连接到接受数据以便进行显示或进一步处理的组件（消费者）。通过供应商专用 HAL 接口实现的 gralloc 内存分配器将用于执行缓冲区分配任务。 

SurfaceFlinger 接受来自多个源的数据缓冲区，然后将它们进行合成并发送到显示屏。Hardware Composer HAL (HWC) 确定使用可用硬件合成缓冲区的最有效的方法。 

Surface 可生成一个通常由 SurfaceFlinger 使用的缓冲区队列。当渲染到 Surface 上时，结果最终将出现在传送给消费者的缓冲区中。 

SurfaceFlinger 的作用是接受来自多个来源的数据缓冲区，对它们进行合成，然后发送到显示设备。 

# BufferQueue 的设计

## 基本的设计思想

BufferQueue 类是 Android 中所有图形处理操作的核心。它的作用很简单：将生成图形数据缓冲区的一方（生产方）连接到接受数据以进行显示或进一步处理的一方（消费方）。几乎所有在系统中移动图形数据缓冲区的内容都依赖于 BufferQueue。 

BufferQueue 连接着生产方和消费方。因此基本用法很简单：生产方请求一个可用的缓冲区 (dequeueBuffer())，并指定一组特性，包括宽度、高度、像素格式和用法标记。生产方填充缓冲区并将其返回到队列 (queueBuffer())，并且向 IConsumerListener 发送 onFrameAvailable() 消息。随后，消耗方获取该缓冲区 (acquireBuffer()) 并使用该缓冲区的内容。当消耗方操作完毕后，将该缓冲区返回到队列 (releaseBuffer())。 

最新的 Android 设备支持“同步框架”，这使得系统能够在与可以异步处理图形数据的硬件组件结合使用时提高工作效率。例如，生产方可以提交一系列 OpenGL ES 绘制命令，然后在渲染完成之前将输出缓冲区加入队列。该缓冲区伴有一个栅栏，当内容准备就绪时，栅栏会发出信号。当该缓冲区返回到空闲列表时，会伴有第二个栅栏，因此消耗方可以在内容仍在使用期间释放该缓冲区。该方法缩短了缓冲区通过系统时的延迟时间，并提高了吞吐量。 

用于显示 Surface 的 BufferQueue 通常配置为三重缓冲；但按需分配缓冲区。因此，如果生产方足够缓慢地生成缓冲区 - 也许是以 30fps 的速度在 60fps 的显示屏上播放动画 - 队列中可能只有两个分配的缓冲区。这有助于最小化内存消耗。 

## 从 GraphicBuffer 的应用看 BufferQueue 的设计

从 BufferQueue 管理的对象(GraphicBuffer)看 BufferQueue 的功能，更容易理解 BufferQueue 的设计。

在 android 系统里，gralloc 内存分配器会为 GraphicBuffer 进行缓冲区分配，并通过供应商特定的 HAL 接口来实现。在底层，gralloc 模块分成2个功能模块：
* gralloc_module_t
  - registerBuffer()
  - unregisterBuffer()
  - lock()
  - unlock()
* alloc_device_t
  - alloc()
  - free()

对应的上层封装就是：
* GraphicBufferMapper
* GraphicBufferAllocator

对于本地申请的 GraphicBuffer，主要用于生成 EGLImage，并绑定到某个 Texture ID 上。

![GraphicBuffer - native](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Graphic%20Buffer%20Alloc%20Component%20Diagram%20-%20native.svg)
 
考虑到跨进程的 Client / Server 应用模式，android 系统提供了一个 IGraphicBufferAlloc 接口：

![GraphicBuffer - Client-Server](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Graphic%20Buffer%20Alloc%20Component%20Diagram%20-%20Client-Server.svg)

但是上图的应用方式有一个问题：如果客户端改变了 GraphicBuffer 的属性(width / height / format)，服务端无法自动感知对方属性的变化，因此管理起来就很麻烦。因此在 android 代码里没有跨进程方式的 IGraphicBufferAlloc 接口的应用，而是为了便于管理，提供给 Surface 使用的 GraphicBuffer，都集中到 BufferQueue 中进行统一申请和管理。

因此，从下面的协作图可以得知，客户端软件对 Surface 下面的 GraphicBuffer 的使用，是通过 IGraphicBufferProducer 接口与 BufferQueue 交互实现的，这就包括了属性(width / height / format)的修改。

![Buffer Queue - Graphic Buffer Alloc](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Buffer%20Queue%20Component%20Diagram%20-%20Graphic%20Buffer%20Alloc.svg)

相对应的，服务端软件 GraphicBuffer 的使用，是通过 IGraphicBufferConsumer 接口与 BufferQueue 交互实现的。因此，从以 BufferQueue 为中心的协作图来看，BufferQueue 是一种很对称的设计，这既包括了Producer-Consumer设计模式，也包括了Observer设计模式。

## BufferQueue 的系统设计

以 BufferQueue 为中心的缓冲区系统是有界且是闭环的。所谓有界，就是指 Buffer Pool 里的 GraphicBuffer 个数是有限的。有限的个数会制约生产和消费的速率。所谓闭环，就是指在闭环路径中，存在从消费者返回到生产者的缓冲区路径。 

类 BufferQueue 有一个静态的工厂方法，BufferQueue::createBufferQueue，用于创建 BufferQueue 实例。这里应用了工厂设计模式。

类 BufferQueue 只是类 BufferQueueCore 的一个很薄的外观(facade)。这里应用了外观(facade)设计模式。BufferQueueCore 包含实际的实现逻辑。后面为了简化讨论，除非特别指明，我不会区分这些类。 

使用 BufferQueue 相当简单。首先，生产者和消费者连接到缓冲队列。 
* 生产者从 BufferQueue 中取出一个“空”缓冲区（dequeueBuffer） 
* 生产者（例如照相机）将图像或图形数据复制到缓冲器中。 
* 生产者将“已填充好”的缓冲区返回到 BufferQueue（queueBuffer）。 
* 消费者接收到“已填充好”的缓冲区的存在（通过回调函数）的指示。 
* 消费者从 BufferQueue（acquireBuffer）中获取此缓冲区。 
* 当消费者完成消费时，缓冲区被释放回到 BufferQueue（releaseBuffer）。 

文档[[BufferQueue](https://www.codeproject.com/Articles/990983/Androids-Graphics-Buffer-Management-System-Part-II)]给出了一个简化交互图，显示了照相机（图像缓冲区生产者）和显示器（图像缓冲区消费者）之间的协作关系。

![BufferQueue - sample](https://4.bp.blogspot.com/-Tb1SF0rztvo/VTKmJ0BLmCI/AAAAAAAATE0/gdjePoXPGXc/s1600/gfx-sample_flow.png)

在图中，生产者和消费者可以分布在不同的进程中，并使用 Binder 接口完成跨进程的交互。 

BufferQueueProducer 是 IGraphicBufferProducer 后面做粗活的类。BufferQueueProducer 与 BufferQueueCore 保持密切关系，并直接访问其成员变量，包括互斥体、条件和其他重要成员（例如其指向 IGraphicBufferAlloc 的指针）。就我个人而言，我不喜欢这个实现——它既混乱又脆弱。 

当 BufferQueue 被生产者使用 dequeueBuffer 请求提供一个空白缓冲区时，它试图从 BufferQueueCore 那里获取一个缓冲区。BufferQueueCore 维护着一组缓冲区及其状态（DEQUEUED、QUEUED、ACQUIRED、FREE）。如果在缓冲区数组中找到空闲槽(Free Slot)，但是这个槽不包含缓冲区，或者如果生产者被明确地要求重新分配缓冲区，那么 BufferQueueProducer 使用 BufferQueueCore 的方法来分配新的缓冲区。 

下图是在 BufferQueue 中申请 GraphicBuffer 的序列图。 
![BufferQueue - allocator](https://4.bp.blogspot.com/-r1cOrB9Tpwo/VTKy6JAmfuI/AAAAAAAATFo/NggW0ocLRU4/s1600/gfx-allocator_flow.png)

最初，所有的 dequeueBuffer 调用都会导致新缓冲区的分配。但是，因为这是一个闭环系统，缓冲区使用者在缓冲区消耗完内容后会返回缓冲区（通过调用 releaseBuffer），我们将看到系统在很短的时间内达到平衡。请注意，尽管 BufferQueueCore 可以维护可变大小的 GraphicBuffer 对象数组，但是将所有缓冲区设置为相同大小是明智的。否则，每次调用 dequeueBuffer 可能需要分配一个新的 GraphicBuffer 实例。 

类 BufferQueueCore 不直接存储 GraphicBuffer —— 它使用类 BufferItem，其中包含指向 GraphicBuffer 实例的指针，包含有各种其他元数据。 

异步通知接口 IConsumerListener 和 IProducerListener 用于向侦听器报警事件，例如缓冲区已准备好可以消费（IConsumerListener::onFrameAvailable）或一个空缓冲区已可用（IProducerListener::onBufferReleased）。这些回调接口也使用 Binder，所以可以跨越进程边界。 

下图是文档[[BufferQueue](https://www.codeproject.com/Articles/990983/Androids-Graphics-Buffer-Management-System-Part-II)]给出的类 BufferQueueCore 的协作图。
![](https://1.bp.blogspot.com/-xr2slfzKBXM/VTKn0NLp38I/AAAAAAAATFA/MXN3G59cs2U/s1600/gfx-buffer_queue_classes.png)

## 从全局看 BufferQueue 的设计

BufferQueue 是 Android 图形系统的核心之一。我们将从全局视角看更详细一些的 BufferQueue 相关的设计思路。

下图是创建 BufferQueue 以及 GraphicBuffer 时所涉及的接口和类的协作图。

![Buffer Queue - Create](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Buffer%20Queue%20Component%20Diagram%20-%20Create.svg)

从图中我们可以看到一系列对称关系：
* BufferQueue 的设计是对称的。
  - Producer-Consumer 设计模式对应的是2个跨进程接口(interface)：IGraphicBufferProducer & IGraphicBufferConsumer。
  - Observer 设计模式对应的是2个跨进程接口(interface)：IProducerListener & IConsumerListener。
* 为 Producer-Consumer 设计模式所设计的类是对称的。
  - 在客户端的类是 Surface，对应的服务端的类是 Layer。
  - 也就是，一对 Surface-Layer，就是一对 Producer-Consumer 关系，中间存在一个 BufferQueue。
* 对 BufferQueue 的操控是对称的。
  - 在客户端是 Surface 调用 IGraphicBufferProducer 接口操控 BufferQueue。最常用的就是 dequeueBuffer() & queueBuffer() 这2个方法。
  - 在服务端是 SurfaceFlingerConsumer 侦听 IConsumerListener 接口的消息，然后调用 IGraphicBufferConsumer 接口操控 BufferQueue。最常用的就是 acquireBuffer() & releaseBuffer() 这2个方法。
  - 类 SurfaceFlingerConsumer 由类 Layer 所创建，一个 Surface 对应一个 SurfaceFlingerConsumer。

我们再稍微简化一下协作图，从日常工作看 BufferQueue 的应用。具体的说明见后面的章节。

![Buffer Queue - Client-Server](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Buffer%20Queue%20Component%20Diagram%20-%20Client-Server.svg)

## Listener 消息的流动

在 BufferQueue 的设计中，Observer 设计模式是对称的：IProducerListener & IConsumerListener。但在实际应用中，并没有使用IProducerListener 接口。消费端侦听 IConsumerListener 消息是为了能及时消费 Frame。而消费端有其它更好的方法影响生产端的生产速率。一是在有限和闭环的模型中，当消费速率跟不上生产速率，Buffer Pool 中的 Free Buffer 为空，自然就阻塞了生产。二是 Android 图形系统的显示(消费)，由 VSYNC 信号所驱动。VSYNC 信号由 IDisplayEventConnection 接口传递回应用上层，由应用上层控制生产速率，这样更合理一些。这就是 Choreographer 项目要解决的问题。

所以下面我们主要分析 IConsumerListener::onFrameAvailable() 的传输路径。下图是相关的协作图。当客户端调用 IGraphicBufferProducer::queueBuffer() 将包含内容的 Frame 放回 Buffer Pool 时，最终在 Binder thread 中调用了服务端的 IGraphicBufferProducer 接口的实现类 BufferQueueProducer，由此开始了 onFrameAvailable() 消息的旅行。

![ConsumerListener Component](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/ConsumerListener%20Component%20Diagram.svg)

代码的调用次序如下：
```C++
onFrameAvailable() - Binder thread
00) BufferQueueProducer::queueBuffer()
  01) IConsumerListener::onFrameAvailable() == BnConsumerListener::onFrameAvailable() == BufferQueue::ProxyConsumerListener::onFrameAvailable()
    02) ConsumerListener::onFrameAvailable() == ConsumerBase::onFrameAvailable() 
      03) ConsumerBase::FrameAvailableListener::onFrameAvailable() == SurfaceFlingerConsumer::ContentsChangedListener::onFrameAvailable() == Layer::onFrameAvailable()
        04) Vector<BufferItem> mQueueItems;
        04) mQueueItems.push_back(item);
        04) SurfaceFlinger::signalLayerUpdate()
          05) // sends INVALIDATE message at next VSYNC
          05) MessageQueue::invalidate()
            06) IDisplayEventConnection::requestNextVsync() == BnDisplayEventConnection::requestNextVsync() == EventThread::Connection::requestNextVsync() - registered by mSFEventThread
              07) EventThread::requestNextVsync()
                08) Condition::broadcast()

mSFEventThread
00) EventThread::threadLoop()
  01) EventThread::waitForEvent()
  01) Connection::postEvent()
```

下图是相关调用的序列图：
![ConsumerListener Sequence](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/ConsumerListener%20Sequence%20Diagram.svg)

从上面的一系列图可知关于 GraphicBuffer 的 Producer-Consumer 模式的工作流程如下：
* 当生产端的 Surface 调用 IGraphicBufferProducer::queueBuffer() 时，意味着有新帧产生。
* BufferQueueProducer::queueBuffer() 会发送 IConsumerListener::onFrameAvailable() 出来。
* 最终是在消费端对应 Surface 的类 Layer 收到了经过2次跳转的 onFrameAvailable() 消息。
* 类 Layer 记录下新帧编号，并向 mSFEventThread 发送 requestNextVsync() 消息。然后返回。
* mSFEventThread 在下一个 VSYNC 信号到达时会向 SurfaceFlinger 发送 INVALIDATE 信号。然后返回。
* SurfaceFlinger 收到 INVALIDATE 信号后，通过 SurfaceFlingerConsumer 调用 IGraphicBufferConsumer::acquireBuffer() 方法获得该 Layer 的新帧，与其它 Layer 的新帧一起合成并显示出去。
* 上述步骤是异步执行的，queueBuffer() 位于 Binder thread，处理 VSYNC 信号位于 mSFEventThread，合成操作位于 Main thread。也就是，生产端的新帧的生成时机，由应用软件决定。消费端的合成与显示，由 VSYNC 信号所驱动。当然，两者如果能协调速率，则界面显示就更顺滑。这就是 Choreographer 项目要解决的问题。

## BufferQueue 的工作原理

BufferQueue 的实现，采用不少技巧。

BufferQueue 只存在于服务端。具体的 Buffer Pool，由 BufferQueueCore::mSlots 指向和管理。另外有几个成员协作管理：
* mDefaultMaxBufferCount: 本 BufferQueue 实例中能管理多少个 GraphicBuffer。
* mQueue: 保存新帧的向量，state = QUEUED。
* mFreeBuffers: 保存 Free Buffer 的向量，state = FREE。
* mFreeSlots: 保存 Free Slot 的向量，state = FREE。和上一个成员不同的地方在于 Free Slot 中没有申请 GraphicBuffer。

客户端的 Surface 通过 IGraphicBufferProducer 接口操控 BufferQueue。但它也同样有一个指针 Surface::mSlots，保存 BufferQueue 里面 GraphicBuffer 的申请状态：NULL or ALLOC。
 
BufferQueue 的具体实现，还需要考虑很多问题。下面我们通过一个具体的例子来进行说明。

### 假设

假设有一个 BufferQueue 实例：
* mDefaultMaxBufferCount: 原本为4个，生产端刚刚扩充为8个。原本的生产负荷很重，所以从 Surface::mSlots 角度看，[00# ~ 03#].state = ALLOC，新扩展的 [04# ~ 07#].state = NULL。
* mQueue: [00#, 01#]，state = QUEUED，size = 2。注意：如果生产端为 EGL 模块，则只允许保存一个新帧。这也许是为了严格保证 FIFO 的特性吧。这里按照一般情况讨论。
* mFreeBuffers: [03#]，state = FREE，size = 1。
* mFreeSlots: [04#, 05#, 06#, 07#]，state = FREE，size = 4。
* 生产端刚刚调用过 dequeueBuffer(): [02#]，state = DEQUEUED。

![BufferQueue-00](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/BufferQueue-00.svg)

### 第1个使用瞬间

在这个时间片里：
* 生产端调用 queueBuffer()，跨进程调用 IGraphicBufferProducer::queueBuffer()，[02#]，state = QUEUED。
* 接着生产端调用 dequeueBuffer()，跨进程调用 IGraphicBufferProducer::dequeueBuffer()。
  - 从 mFreeBuffers 中最小的编号选取：[03#]，state = DEQUEUED。
* 消费端收到 onFrameAvailable() 消息，在下一个 VSYNC 信号到达时调用 IGraphicBufferConsumer::acquireBuffer()，按照 FIFO 要求，[00#]，state = ACQUIRED。

![BufferQueue-01](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/BufferQueue-01.svg)

所以 BufferQueue 此时的状态是：
* mQueue: [01#, 02#]，state = QUEUED，size = 2。
* mFreeBuffers: empty，size = 0。
* mFreeSlots: [04#, 05#, 06#, 07#]，state = FREE，size = 4。
* [03#], state = DEQUEUED。
* [00#]，state = ACQUIRED。

### 第2个使用瞬间

在这个时间片里：
* 生产端调用 queueBuffer()，跨进程调用 IGraphicBufferProducer::queueBuffer()，[03#]，state = QUEUED。
* 接着生产端调用 dequeueBuffer()，跨进程调用 IGraphicBufferProducer::dequeueBuffer()。
  - 从 mFreeBuffers 中最小的编号选取。因为 mFreeBuffers: empty，失败，进入下一个选择。
  - 从 mFreeSlots 中最小的编号选取。接着服务端调用 IGraphicBufferProducer::requestBuffer() 申请 GraphicBuffer，并同步回生产端。
  - Surface::mSlots[04#]，state = ALLOC。
  - BufferQueueCore::mSlots[04#]，state = DEQUEUED。

![BufferQueue-02](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/BufferQueue-02.svg)

所以 BufferQueue 此时的状态是：
* mQueue: [01#, 02#, 03#]，state = QUEUED，size = 3。
* mFreeBuffers: empty，size = 0。
* mFreeSlots: [05#, 06#, 07#]，state = FREE，size = 3。
* [04#], state = DEQUEUED。
* [00#]，state = ACQUIRED。

### 第3个使用瞬间

在这个时间片里：
* 消费端完成合成任务的提交，调用 IGraphicBufferConsumer::releaseBuffer()，[00#]，state = FREE。
* 消费端收到 onFrameAvailable() 消息，在下一个 VSYNC 信号到达时调用 IGraphicBufferConsumer::acquireBuffer()，按照 FIFO 要求，[01#]，state = ACQUIRED。

![BufferQueue-03](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/BufferQueue-03.svg)

所以 BufferQueue 此时的状态是：
* mQueue: [02#, 03#]，state = QUEUED，size = 2。
* mFreeBuffers: [00#]，size = 1。
* mFreeSlots: [05#, 06#, 07#]，state = FREE，size = 3。
* [04#], state = DEQUEUED。
* [01#]，state = ACQUIRED。

### 第4个使用瞬间

* 生产端调用 queueBuffer()，跨进程调用 IGraphicBufferProducer::queueBuffer()，[04#]，state = QUEUED。
* 接着生产端调用 dequeueBuffer()，跨进程调用 IGraphicBufferProducer::dequeueBuffer()。
  - 从 mFreeBuffers 中最小的编号选取：[00#]，state = DEQUEUED。
* 消费端完成合成任务的提交，调用 IGraphicBufferConsumer::releaseBuffer()，[01#]，state = FREE。
* 消费端收到 onFrameAvailable() 消息，在下一个 VSYNC 信号到达时调用 IGraphicBufferConsumer::acquireBuffer()，按照 FIFO 要求，[02#]，state = ACQUIRED。

![BufferQueue-04](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/BufferQueue-04.svg)

所以 BufferQueue 此时的状态是：
* mQueue: [03#, 04#]，state = QUEUED，size = 2。
* mFreeBuffers: [01#]，size = 1。
* mFreeSlots: [05#, 06#, 07#]，state = FREE，size = 3。
* [00#], state = DEQUEUED。
* [02#]，state = ACQUIRED。

### BufferQueue 实现的特点

所以 BufferQueue 的具体实现，除了完成 Producer-Consumer 模型的功能，还需要实现几个特别的功能：
* 对于生产端，在 Free Resource Pool 中按照 GraphicBuffer Slot 的最小编号选取。
  - 这可以使得申请的 GraphicBuffer 的个数最小。
  - 相应的，也使得已申请的 GraphicBuffer 尽快被复用到，使得新帧可以尽快被显示出去，延时最小。
  - 如果消费速率远大于生产速率，则可以变成 Single-Buffer 模式，消耗内存最少。
  - 一般情况下，消费速率与生产速率相当，就变成 Double-Buffer 模式。
  - 偶尔有性能的波动，消费速率小于生产速率，就变成 Triple-Buffer 模式。用空间换时间，减少生产端的阻塞。
  - Triple-Buffer 模式有一个缺点：新帧需要多一个 VSYNC 周期才能显示出去，所以显示延时会变大。当过一段时间，消费速率与生产速率相当以后，根据最小编号选取的算法，BufferQueue 又会变成 Double-Buffer 模式，减少显示延时。
* 对于生产端，软件可以连续多次调用 IGraphicBufferProducer::dequeueBuffer()，获得多个 GraphicBuffer 进行并行图像处理，然后随机调用 IGraphicBufferProducer::queueBuffer() 将 GraphicBuffer 送回 BufferQueue中。
  - 这种应用特例在 Camera 软件中会应用到。例如连拍功能，先取出多个 GraphicBuffer 保存原始图像后，在后台进行并行图像处理。最后，完成处理的次序不一定是原来的顺序。
  - BufferQueue 需要处理这种情况，将送回来的 GraphicBuffer 按照编号重新排序，并在恰当的时机发送 onFrameAvailable() 消息。
* 对于消费端，对于 Frame，要严格保证 FIFO 的顺序。
* 对于消费端，要处理 Frame 超时等异常情况。这在视频播放中会遇到。及时抛弃超时的 Frame，可以减轻系统的负荷。

## GraphicBuffer 有限状态机

下图是在 Surface 中所使用的 GraphicBuffer 的对应于生命周期的有限状态机。可以看到，从 Producer-BufferQueue-Consumer 这三者来看，不同的视角(Viewport)有不同的有限状态机。最终就是使得在有限资源有限时间条件下，新帧能从生产端流动到消费端。

![GraphicBuffer Statemachine](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Graphic%20Buffer%20Statemachine%20Diagram%20-%20Producer-Queue-Consumer.svg)

# VSYNC 模块的设计

设备显示会按一定速率刷新，在手机和平板电脑上通常为每秒 60 帧。如果显示内容在刷新期间更新，则会出现撕裂现象；因此，请务必只在周期之间更新内容。在可以安全更新内容时，系统便会收到来自显示设备的信号。由于历史原因，我们将该信号称为 VSYNC 信号。 

刷新率可能会随时间而变化，例如，一些移动设备的刷新率范围在 58 fps 到 62 fps 之间，具体要视当前条件而定。对于连接了 HDMI 的电视，刷新率在理论上可以下降到 24 Hz 或 48 Hz，以便与视频相匹配。由于每个刷新周期只能更新屏幕一次，因此以 200 fps 的刷新率为显示设备提交缓冲区只是在做无用功，因为大多数帧永远不会被看到。SurfaceFlinger 不会在应用提交缓冲区时执行显示操作，而是在显示设备准备好接收新的缓冲区时才会被唤醒。 

当 VSYNC 信号到达时，SurfaceFlinger 会遍历它的层列表，以寻找新的缓冲区。如果找到新的缓冲区，它会获取该缓冲区；否则，它会继续使用以前获取的缓冲区。SurfaceFlinger 总是需要可显示的内容，因此它会保留一个缓冲区。如果在某个层上没有提交缓冲区，则该层会被忽略。 

SurfaceFlinger 在收集可见层的所有缓冲区之后，便会询问 Hardware Composer 应如何进行合成。 

以上就是显示内容从应用程序生成、到 SurfaceFlinger 合成、再到显示设备显示的简单过程。其中，VSYNC 信号就是整个 Android 图形系统的工作节拍。因此弄明白 VSYNC 信号的工作流程就显得特别重要。

## 总体的设计

### 涉及的类与线程

在多线程编程中，把对象分为主动对象(Active Object)和被动对象(Passive Object)。主动对象内部包含一个线程，可以自动完成动作或改变状态。而一般的被动对象只能通过被其他对象调用才有所作为。在多线程程序中，经常把一个线程封装到主动对象里面。

在 SurfaceFlinger 代码中总共有5个主动对象类，全部都涉及 VSYNC 信号的处理：
* SurfaceFlinger : HW VSYNC 信号的采集方，以及 SW VSYNC 事件之一(VSYNC-sf)的处理方。
* VSyncThread : 虚拟 VSYNC 信号生成器。因为现在的移动设备都能产生 HW VSYNC 信号，所以很少会用到这个类。所以本文不会分析这个类。
* DispSyncThread : 由 DispSync 模型控制的线程类。用途是周期性产生标准的 SW VSYNC 信号，并且根据 EventThread 对象实例注册的相位偏移量，为 EventThread 对象实例发送可用的带相位偏移 SW VSYNC 事件。
* EventControlThread : VSYNC 信号开关。只有一个对外的 setVsyncEnabled() 方法。
* EventThread : 向 DispSyncThread 对象实例注册的相位偏移量，给外界提供带相位偏移的 VSYNC 事件的类。

下图是 EventControlThread 类图：

![Event Control Thread Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Event%20Control%20Thread%20Class%20Diagram.svg)

下图是 DispSyncThread 类图：

![DispSyncThread Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/DispSyncThread%20Class%20Diagram.svg)

下图是 EventThread 类图：

![Event Thread Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Event%20Thread%20Class%20Diagram.svg)

除了(程序里限定的4个) Binder 线程之外，在 SurfaceFlinger 进程里大约有7个线程，全部都涉及 VSYNC 信号的处理：
* HW VSYNC Thread : HWC 的回调接口，由 SurfaceFlinger 对象实现。回调方法被调用时的环境，也许是在主线程里，也许是在单独线程里，由 HWC 的底层实现决定。这里假定为有一个单独线程。
* VSyncThread : 虚拟 VSYNC 信号生成线程。该类只有一个对象实例。因为现在硬件大多数都有 HW VSYNC 信号，所以这个线程不会被启动。所以本文不会分析这个流程。
* DispSyncThread : 由 DispSync 模型控制的线程。该类只有一个对象实例。
* EventControlThread : VSYNC 信号开关线程。该类只有一个对象实例。
* EventThread : 给外界提供带相位偏移的 VSYNC 事件的线程。该类有两个对象实例，一个线程提供一种有名字的 VSYNC 事件。
  * mEventThread : 给外界提供"VSYNC-app"事件。在Android文档里，这个事件又称为"VSYNC"事件。
  * mSFEventThread : 给外界提供"VSYNC-sf"事件。在Android文档里，这个事件又称为"SF VSYNC"事件。
* Main Thread : SurfaceFlinger 对象，只有一个实例。接收"VSYNC-sf"事件，触发合成操作。

另外，还有3个重要的类：
* DispSync : 为显示设备维护基于硬件的、周期性的 VSYNC 事件的模型，并使用该模型在硬件 VSYNC 事件的特定相位偏移处周期性执行回调。在 SurfaceFlinger 进程里只有一个对象实例。
* DispSyncSource : 桥接类型的类，是VsyncSource接口(interface)的实现。该类用于桥接DispSyncThread线程和EventThread线程，并由该类提供特定的相位偏移。有两个对象实例：
  * vsyncSrc : 为mEventThread提供"VSYNC-app"事件。
  * sfVsyncSrc : 为mSFEventThread提供"VSYNC-sf"事件。
* MessageQueue : 从mSFEventThread注册回调函数，将"VSYNC-sf"事件发送给 surfaceflinger 主线程。

下图是 DispSync 类图：

![DispSync Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/DispSync%20Class%20Diagram.svg)

下图是 DispSyncSource 类图：

![DispSyncSource Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/DispSyncSource%20Class%20Diagram.svg)

下图是 MessageQueue 类图：

![MessageQueue Class Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Message%20Queue%20Class%20Diagram.svg)

下图是涉及 VSYNC 信号的各个类的协作图：

![VSYNC Component Diagram](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/VSYNC%20Component%20Diagram.svg)

### VSYNC 消息的流动

因为封装了线程，换个角度看，一个主动对象会分两个部分：
* 线程循环部分，完成该对象的设计目标。
* 对外接口部分，外届可以从这些接口中得到或修改内部状态。

在对于 VSYNC 信号的处理过程中，各个线程和各个相关类就互相牵扯，在一个主动对象里的线程循环部分调用另外一个主动对象的对外接口部分，这是很频繁的事情。这也因此完成了线程间的信息传递。在上面的协作图顺着信号传递的路径走，才能比较容易理解 VSYNC 模块的设计。

做为 HW VSYNC 的开关，EventControlThread类的接口很简单，也分成内外两个部分。
```C++
HW VSYNC enable/disable

EventControlThread outside portion:
called from other thread:
EventControlThread::setVsyncEnabled(true/false)

EventControlThread inside portion:
00) EventControlThread::threadLoop()
  01) SurfaceFlinger::eventControl(HWC_DISPLAY_PRIMARY);
    02) HWComposer::eventControl()
      03) // Use HW VSYNC signal
      03) hwc_composer_device_1::eventControl()
      03) // Or use Fake VSYNC signal
      03) HWComposer::VSyncThread::setEnabled()
```

在 HW VSYNC 线程，对于 HW VSYNC 信号的接收路径如下：
1. HWComposer
2. SurfaceFlinger
3. DispSync
4. DispSyncThread

代码调用流程如下：
```C++
HW VSYNC signal path

HW VSYNC thread: HW VSYNC signal / hwc_procs interface implemented in HWC module
00) hwc_procs_t::vsync(timestamp) == HWComposer::hook_vsync(timestamp)
  01) HWComposer::vsync(timestamp)
    02) SurfaceFlinger::onVSyncReceived(timestamp)
      03) DispSync::addResyncSample(timestamp)
        04) DispSync::updateModelLocked()
          05) DispSyncThread::updateModel(mPeriod, mPhase)
      03) SurfaceFlinger::enableHardwareVsync(timestamp)
        04) DispSync::beginResync()
        04) EventControlThread::setVsyncEnabled(true)

HWComposer::VSyncThread: Fake VSYNC signal
00) HWComposer::VSyncThread::threadLoop(timestamp)
  01) mHwc.mEventHandler.onVSyncReceived(timestamp) == SurfaceFlinger::onVSyncReceived(timestamp)
    02) SurfaceFlinger::onVSyncReceived(timestamp)
      03) DispSync::addResyncSample(timestamp)
        04) DispSync::updateModelLocked()
          05) DispSyncThread::updateModel(mPeriod, mPhase)
      03) SurfaceFlinger::enableHardwareVsync(timestamp) 
        04) DispSync::beginResync()
        04) EventControlThread::setVsyncEnabled(true)
```

在 DispSyncThread 线程，发送 SW VSYNC 信号流程如下：
1. DispSyncThread
2. DispSync::Callback(可以注册多个带相位偏移的事件发生源)
3. DispSyncSource(两个带相位偏移的事件发生源：vsyncSrc & sfVsyncSrc)
4. EventThread(两个带相位偏移的事件发生源线程。mEventThread & mSFEventThread)

代码调用流程如下：
```C++
SW VSYNC trigger
DispSync thread:
00) DispSyncThread::threadLoop()
  01) DispSyncThread::fireCallbackInvocations()
    02) DispSync::Callback::onDispSyncEvent(nsecs_t when)
      03) DispSyncSource::onDispSyncEvent(nsecs_t when) -> (vsyncSrc & sfVsyncSrc)
        04) EventThread::onVSyncEvent(nsecs_t timestamp) -> (mEventThread & mSFEventThread)
          05) mVSyncEvent[0].header.type = DisplayEventReceiver::DISPLAY_EVENT_VSYNC;
          05) mVSyncEvent[0].header.id = 0;
          05) mVSyncEvent[0].header.timestamp = timestamp;
          05) mVSyncEvent[0].vsync.count++;
```

在 EventThread(mEventThread & mSFEventThread) 线程，发送带相位偏移的 SW VSYNC ("VSYNC-app" & "VSYNC-sf") 事件流程如下：
1. EventThread
2. DisplayEventReceiver
3. BitTube

代码调用流程如下：
```C++
Event thread(mEventThread & mSFEventThread):
00) EventThread::threadLoop()
  01) EventThread::waitForEvent()
    02) EventThread::Connection::postEvent()
      03) DisplayEventReceiver::sendEvents()
        04) BitTube::sendObjects()
          05) BitTube::write()
            06) ::send()
```

回到上面的协作图，从类的继承关系看，最终是客户端的 DisplayEventReceiver::getEvents() 方法收到了"VSYNC-app"或"VSYNC-sf"事件：
```
Server side
EventThread::Connection --|> BnDisplayEventConnection --|> IDisplayEventConnection

Client side
IDisplayEventConnection <|-- BpDisplayEventConnection <--- DisplayEventReceiver

Server side                                                      Client side
DisplayEventReceiver::sendEvents() --(cross process / thread)--> DisplayEventReceiver::getEvents()
```

对于 SurfaceFlinger 主线程，也是使用 MessageQueue 类引用 IDisplayEventConnection 接口获得"VSYNC-sf"事件。
```C++
mEventQueue.setEventThread(mSFEventThread);
```

MessageQueue 对象发送和接收"VSYNC-sf"事件的代码调用流程如下：
```C++
Main Thread: MessageQueue as server side
00) MessageQueue::cb_eventReceiver()
  01) MessageQueue::eventReceiver()
    02) MessageQueue::Handler::dispatchInvalidate()
      03) Looper::sendMessage(MessageQueue::INVALIDATE)
```

在下一次事件接收循环里，SurfaceFlinger 主线程接收"VSYNC-sf"事件的代码调用流程如下：
```C++
Main Thread: SurfaceFlinger as client side
00) SurfaceFlinger::run()
  01) SurfaceFlinger::waitForEvent()
    02) MessageQueue::waitMessage()
      03) Looper::pollOnce(-1)
        04) epoll_wait
        04) MessageQueue::Handler::handleMessage(MessageQueue::INVALIDATE)
          05) SurfaceFlinger::onMessageReceived(MessageQueue::INVALIDATE)
```

至此，就完成了 HW VSYNC 信号向 SW VSYNC 信号的转换和发射，以及 VSYNC 信号的最终用户(app & sf)的接收过程。

这样，应用程序、SurfaceFliner 和显示设备三者就在 VSYNC 信号指挥下按照统一的节拍进行工作，这就是 Choreographer 项目的目标。Choreographer ，翻译过来就是编舞者，项目如其名。

因为在文档里用到 VSYNC 的术语比较多，下面对本文里的 VSYNC 术语做一个总结：
* HW VSYNC : 由显示设备提供的硬件信号，表示缓冲区里的内容可以安全送往显示设备上。在 Android 文档里也成为 HW_VSYNC_0。
* SW VSYNC : 由软件生成的、和上述 HW VSYNC 同步的信号。之所以有 SW VSYNC 信号，是因为如果常开 HW VSYNC 信号，对功耗有影响。而且有些古老的硬件也不提供 HW VSYNC。在 Android 的文档里没有提到这个术语。这个 SW VSYNC 信号就是由 DispSync 模型控制的 DispSyncThread 线程周期性产生。
* VSYNC & SF VSYNC : 相对于 SW VSYNC 信号有一个人为的相位偏移的事件。在 Android 文档里，事件和信号这两个术语的意思相差无几。这个事件由 EventThread 线程向 DispSyncThread 线程订阅相位偏移后，被 DispSyncThread 线程定时唤醒，然后对外发布事件。Android 文档里如果没有特别的说明( HW / SW )，指的就是这两个术语。
  - VSYNC : 指示应用软件开始为绘图工作了。这是应用得最多的事件。在 Android 文档里大多数也指的是这个事件。但其实在代码和 Systrace 的输出里，这个事件被命名为"VSYNC-app"。
  - SF VSYNC :  指示 SurfaceFlinger 开始为合成工作了。但其实在代码和 Systrace 的输出里，这个事件被命名为"VSYNC-sf"。

## DispSync 

DispSync 维护显示设备基于硬件的周期性 VSYNC 事件的模型，并使用该模型在硬件 VSYNC 事件的特定相位偏移处周期性执行回调。 

DispSync 实质上是一个软件锁相回路 (PLL)，它可以生成由 Choreographer 和 SurfaceFlinger 使用的 VSYNC 和 SF VSYNC 信号，即使没有来自硬件 VSYNC 的偏移也是如此。
 
DispSync 流程见下图：

![DispSync flow](https://source.android.com/devices/graphics/images/dispsync.png)

DispSync 具有以下特点： 
* 参考。HW_VSYNC_0。 
* 输出。VSYNC 和 SF VSYNC。在代码和Systrace的输出中，这两个事件分别被命名为"VSYNC-app" / "VSYNC-sf"。
* 反馈。来自 Hardware Composer 的退出栅栏(Retire fence)有信号状态的时间戳。  

DispSync 和模型计算相关的方法和成员有这么几类：
* 与退出栅栏(Retire fence)相关的方法。
* 计算模型的方法。
* 存储计算值的成员。

### 与退出栅栏(Retire fence)相关的方法
addPresentFence() 向 DispSync 对象添加一个用于验证当前 VSYNC 事件模型的退出栅栏(Retire fence)。当调用 addPresentFence() 时，无需检查 Fence 信号。当 Fence 发出信号时，其时间戳应该对应于硬件 VSYNC 事件。与 addResyncSample() 方法不同，连续的 Fence 的时间戳不需要对应于连续的硬件 VSYNC 事件。

当 SurfaceFlinger 调用到 HwComposer 对象中每个会影响显示的方法的时候，该方法将传入退出栅栏(Retire fence)参数。

### 计算模型的方法
三个方法：beginResync() / addResyncSample() / endResync()，被用来从硬件 VSYNC 事件中重新同步 DispSync 的模型。重新同步过程，首先调用 beginResync()，接着用一系列的连续的硬件 VSYNC 事件时间戳参数调用 addResyncSample()，最后，当 addResyncSample() 返回'false'值，指示不再需要更多的样本时，调用 endResync()。

每当显示器打开时（即打开后立即执行一次），以及每当 addPresentFence() 返回true时（指示模型已偏离硬件 VSYNC 事件），都应执行此重新同步过程。

### 存储计算值的成员

这些值都以纳秒计：
* 估计值：mPeriod，也就是 DispSync 模型里的 SW VSYNC 的时钟周期。
* 相位偏差：mPhase，也就是 SW VSYNC 与 HW VSYNC 的偏差值。
* 估计值和观测值的误差：mError。
* 观测值：mResyncSamples，也就是通过 addResyncSample() 加入的 HW VSYNC 的时间戳。当底层系统不发送 HW VSYNC 时，该值为 Fake VSYNC 的时间戳。
* 校验值：mPresentFences / mPresentTimes。退出栅栏(Retire fence)发出信号时的时间戳。该时间戳一定是 HW VSYNC 的时间戳，所以可以校验估计值。当误差值超过阈值，则启动重新同步流程，直到误差值低于阈值为止。

## VSYNC 偏移 

本节讨论的是EventThread发送的 VSYNC 事件。该事件(VSYNC-app or VSYNC-sf)相对于标准的 SW VSYNC 信号有一个人为的相位偏移。这是因为当 HW VSYNC 信号发生时，系统正在往显示设备传送内容，系统处于忙碌状态。所以App绘制触发事件(VSYNC-app)和 Surfaceflinger 的合成绘制触发事件(VSYNC-sf)有不同的相位偏移，能使三者错开时间运行。这样可以使得整个系统的负载均衡，从而提高用户体验。

应用和 SurfaceFlinger 渲染循环应同步到硬件 VSYNC。在 VSYNC 事件中，显示设备开始显示帧 N，而 SurfaceFlinger 开始为帧 N+1 合成窗口，应用处理等待的输入并生成帧 N+2。 

与 VSYNC 同步会实现一致的延迟时间。它可以减少应用和 SurfaceFlinger 中的错误，以及相位内外显示设备之间的漂移。但是，这要假定应用和 SurfaceFlinger 的每帧时间没有很大变化。尽管如此，延迟至少为两帧。 

为了解决此问题，可以通过使应用和合成信号与硬件 VSYNC 相关，从而利用 VSYNC 偏移减少输入设备到显示设备的延迟。这是有可能的，因为应用加合成通常需要不到 33 毫秒的时间。 

VSYNC 偏移的结果是具有相同周期和偏移相位的三个信号： 
* HW_VSYNC_0。显示设备开始显示下一帧。 
* VSYNC。应用读取输入内容并生成下一帧。在代码和Systrace的输出中，该事件名为"VSYNC-app"。
* SF VSYNC。SurfaceFlinger 开始为下一帧进行合成。 在代码和Systrace的输出中，该事件名为"VSYNC-sf"。

通过 VSYNC 偏移，SurfaceFlinger 接收缓冲区并合成帧，而应用处理输入内容并渲染帧，所有这些操作都在一个时间段内完成。 

注意：VSYNC 偏移会缩短可用于应用和合成的时间，因此增加了出错几率。具体见算法里的分析。

## VSYNC 和 SF_VSYNC 偏移 

VSYNC_EVENT_PHASE_OFFSET_NS 和 SF_VSYNC_EVENT_PHASE_OFFSET_NS 根据高负载用例进行了保守设置，例如在窗口过渡期间进行部分 GPU 合成或 Chrome 滚动显示包含动画的网页。这些偏移允许较长的应用渲染时间和较长的 GPU 合成时间。 

超过一两毫秒的延迟时间是非常明显的。因此建议集成彻底的自动化错误测试，以便在不显著增加错误计数的前提下最大限度减少延迟时间。 

在 frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp 里，这两个宏被赋予两个固定的静态变量：
```C++
static const int64_t vsyncPhaseOffsetNs = VSYNC_EVENT_PHASE_OFFSET_NS;
static const int64_t sfVsyncPhaseOffsetNs = SF_VSYNC_EVENT_PHASE_OFFSET_NS;
```

## VSYNC/退出偏移 

退出栅栏(Retire fence)的有信号状态时间戳必须与 HW VSYNC 相符，即使在不使用偏移相位的设备上也是如此。否则，实际造成的错误会严重得多。智能面板通常有一个增量：退出栅栏(Retire fence)是对显示设备内存进行直接内存访问 (DMA) 的终点，但是实际的显示切换和 HW VSYNC 会晚一段时间。 

PRESENT_TIME_OFFSET_FROM_VSYNC_NS 在设备的 BoardConfig.mk Makefile 中设置。它基于显示控制器和面板特性。从退出栅栏(Retire fence)时间戳到 HW VSYNC 信号的时间是以纳秒为单位进行测量。

## 偏移算法

DispSync 维护一个定期的基于硬件的 VSYNC 事件的模型。可使用该模型在硬件 VSYNC 事件的特定相位偏移处周期性地执行回调。该模型是通过 addResyncSample() 方法向 DispSync 对象提供连续的硬件事件时间戳来构建的。

该模型通过使用经过 addPresentFence() 方法传递给 DispSync 对象的退出栅栏(Retire fence)对象的时间戳来验证。这些 Fence 时间戳应该与硬件 VSYNC 事件相符，但它们不必是连续的硬件 VSYNC 时间。如果此方法确定当前模型准确地表现了硬件事件的时间周期，就返回'false'以指示重新同步(通过addresynchsample)过程停止。

因为有两个 SW VSYNC 事件源(vsyncSrc & sfVsyncSrc)，所以就有两个相对于标准 SW VSYNC 信号的相位偏移量：
* vsyncPhaseOffsetNs
* sfVsyncPhaseOffsetNs

### vsyncPhaseOffsetNs

这是应用软件 VSYNC 事件相对于 HWComposer 上报的 HW VSYNC 事件的相位偏移量（以纳秒计）。在 SurfaceFlinger 和基于 Choreographer 特性的应用程序在运行每一帧时，应用软件 VSYNC 事件都会产生。

此相位偏移允许最小延迟的调整，范围从应用程序（被 Choreographer 系统）唤醒的时间，到窗口图像最终结果被显示的时间。该值可以是正值（在 HW VSYNC 之后）或负值（在 HW VSYNC 之前）。将其设置为'0'将导致两个 VSYNC 周期的最小延迟，因为 App 和 Surfaceflinger 将在 HW VSYNC 到达时同时运行。将其设置为正数将导致最小延迟为：
```C++
(2 * VSYNC_PERIOD - (vsyncPhaseOffsetNs % VSYNC_PERIOD))
```

请注意，减少这延迟量会使应用程序更可能没有及时准备好窗口内容映像。当这种情况发生时，延迟将最终导致增加一个额外的 VSYNC 周期，动画将停顿。因此，应该保守地调整这延迟量（或者至少在意识到正在进行权衡的情况下）。

在Nexus 5项目里该值为：
```C++
vsyncPhaseOffsetNs = 7500000;
```

### sfVsyncPhaseOffsetNs

sfVsyncPhaseOffsetNs 是 SurfaceFlinger 执行合成操作时的相位偏移。

在Nexus 5项目里该值为：
```C++
sfVsyncPhaseOffsetNs = 5000000;
```

### 偏移算法说明

DispSync 模型里对于 VSYNC 信号，关注的是周期时间(period)。也就是 SW VSYNC 的周期时间与 HW VSYNC 的周期时间之间的误差要控制在一定的阈值以内。然后两者之间的关系，用相位偏移(phase offset)来表示。

为了简化设计，DispSync 模型做了如下假设：
* 时间"0"点是发生第一个 HW VSYNC 信号的时间点。
* 不管 HW VSYNC 信号发生的周期如何抖动，都假定当前计算出来的周期，是从时间"0"点起一直运行到现在的。所以在算法里大量地使用了整数的除法运算"/"和求余"%"运算。
* 也就是对于 HW VSYNC 真实发生的时间点，DispSync 模型实际上并不关心。而是假设，HW VSYNC 信号应该就发生被周期时间(period)整除，或余数(误差)很小的时间点上。于是 SW VSYNC 信号的发生就定在这个时间点上。
* 于是，相位偏移(phase offset)就简化为求 SW VSYNC 的周期时间与 HW VSYNC 的周期时间之间的偏差。

计算周期时间(period)和相位偏移(phase offset)的算法在DispSync::updateModelLocked()里。

计算周期时间 mPeriod，至少需要3个采样点，能生成2个时间段(duration)，这样才能求平均值。至多需要8个采样点，能生成7个时间段(duration)。按照物理实验的基本要求，需要6个及以上的实验值才能使得误差分布符合6δ要求。现在有7个，足够了。

```C++
        mPeriod = durationSum / (mNumResyncSamples - 1);
```

计算偏差 mPhase 的算法有点意思。
* 它将一个周期时间 mPeriod 映射(放大)到一个半径为"1"的圆周里，
* 每个样本求余数，也就是相对于"0"点偏差。
* 所有样本的偏差通过三角函数加和求平均，就是平均偏差，也就是 mPhase。
* 这样的算法可以避免开方"sqrt()"运算。也许在计算机系统里，三角函数的运算速度比开方"sqrt()"快。

```C++
        double sampleAvgX = 0;
        double sampleAvgY = 0;
        double scale = 2.0 * M_PI / double(mPeriod);
        for (size_t i = 0; i < mNumResyncSamples; i++) {
            size_t idx = (mFirstResyncSample + i) % MAX_RESYNC_SAMPLES;
            nsecs_t sample = mResyncSamples[idx];
            double samplePhase = double(sample % mPeriod) * scale;
            sampleAvgX += cos(samplePhase);
            sampleAvgY += sin(samplePhase);
        }

        sampleAvgX /= double(mNumResyncSamples);
        sampleAvgY /= double(mNumResyncSamples);

        mPhase = nsecs_t(atan2(sampleAvgY, sampleAvgX) / scale);
```

![DispSync phase offset](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/DispSync-01.svg)

mPhase 做为平均偏差值，代表着 mPeriod 的变化趋势：
* 在系统平稳的情况下，mPhase 的值应该趋向于"0"。也就是，各个样本在"0"点(理想的信号发生时间点)左右来回抖动，但均值为"0"。
* 如果 mPhase > 0，则代表着 mPeriod 有变大的趋势，意味着系统变慢，刷新频率在下降。
* 反之，则代表着 mPeriod 有变小的趋势，意味着系统变快，刷新频率在上升。

每次 DispSync 模型计算完mPeriod & mPhase，都会用 DispSyncThread::updateModel(mPeriod, mPhase) 方法同步到 DispSyncThread 线程里。

## 校准算法

校验算法在DispSync::updateErrorLocked()里。该算法是用最小二乘法，求最小均方误差。
```C++
    int numErrSamples = 0;
    nsecs_t sqErrSum = 0;

    for (size_t i = 0; i < NUM_PRESENT_SAMPLES; i++) {
        nsecs_t sample = mPresentTimes[i];
        if (sample > mPhase) {
            nsecs_t sampleErr = (sample - mPhase) % period;
            if (sampleErr > period / 2) {
                sampleErr -= period;
            }
            sqErrSum += sampleErr * sampleErr;
            numErrSamples++;
        }
    }
```

每次 DispSync 模型被外部用 DispSync::addPresentFence() 添加退出栅栏(Retire fence)时，都会用 Fence 的时间戳来校验相位偏移(mPhase)。如果最小均方误差大于阈值，则打开 HW VSYNC，启动重新同步过程，直到误差小于阈值，停止重新同步过程。

## VSYNC 和 SF VSYNC 的生成与应用

### 事件的生成

DispSyncThread 线程的工作原理很简单：就是睡眠，直到已注册的离当前最近的事件时间点到来；给感兴趣的回调函数发送完事件后，接着进入下一个睡眠循环。

```C++
    virtual bool threadLoop() {
        status_t err;
        nsecs_t now = systemTime(SYSTEM_TIME_MONOTONIC);
        nsecs_t nextEventTime = 0;

        while (true) {
            Vector<CallbackInvocation> callbackInvocations;

            nsecs_t targetTime = 0;

            { // Scope for lock
                Mutex::Autolock lock(mMutex);

                if (mStop) {
                    return false;
                }

                if (mPeriod == 0) {
                    err = mCond.wait(mMutex);
                    if (err != NO_ERROR) {
                        ALOGE("error waiting for new events: %s (%d)",
                                strerror(-err), err);
                        return false;
                    }
                    continue;
                }

                nextEventTime = computeNextEventTimeLocked(now);
                targetTime = nextEventTime;

                bool isWakeup = false;

                if (now < targetTime) {
                    err = mCond.waitRelative(mMutex, targetTime - now);

                    if (err == TIMED_OUT) {
                        isWakeup = true;
                    } else if (err != NO_ERROR) {
                        ALOGE("error waiting for next event: %s (%d)",
                                strerror(-err), err);
                        return false;
                    }
                }

                now = systemTime(SYSTEM_TIME_MONOTONIC);

                if (isWakeup) {
                    mWakeupLatency = ((mWakeupLatency * 63) +
                            (now - targetTime)) / 64;
                    if (mWakeupLatency > 500000) {
                        // Don't correct by more than 500 us
                        mWakeupLatency = 500000;
                    }
                    if (kTraceDetailedInfo) {
                        ATRACE_INT64("DispSync:WakeupLat", now - nextEventTime);
                        ATRACE_INT64("DispSync:AvgWakeupLat", mWakeupLatency);
                    }
                }

                callbackInvocations = gatherCallbackInvocationsLocked(now);
            }

            if (callbackInvocations.size() > 0) {
                fireCallbackInvocations(callbackInvocations);
            }
        }

        return false;
    }
```

![VSYNC 唤醒时机](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/DispSync-04.svg)

VSYNC 和 SF VSYNC 的生成的算法在 DispSyncThread::computeListenerNextEventTimeLocked() 里：
```C++
        nsecs_t phase = mPhase + listener.mPhase;
        nsecs_t t = (((ref - phase) / mPeriod) + 1) * mPeriod + phase;
```
变量的含义很简单：
```
mPhase          : VSYNC 周期时间的偏差值。一般为"0"。
listener        : vsyncSrc or sfVsyncSrc
listener.mPhase : 同步事件源期望相对于 SW VSYNC 信号的偏移值。
                  vsyncPhaseOffsetNs   = 7500000
                  sfVsyncPhaseOffsetNs = 5000000
                  mPeriod              =16666667
phase           : 发生同步事件时相对于 SW VSYNC 信号的实际偏移值。
t               : 下次发生同步事件的绝对时间点。
```
另外还有一些数值记录在这里：
```
mWakeupLatency    <=  500000 在 VSYNC 事件发生的理想时间点和实际时间点有延迟。评价 Linux real-time 性能用。 
kErrorThreshold    =  400000 最小均方误差阈值。
kPresentTimeOffset = PRESENT_TIME_OFFSET_FROM_VSYNC_NS = 0 退出栅栏(Retire fence) 的时间戳和 HW VSYNC 时间点有偏移。
```

下面我们看看 VSYNC 和 SF VSYNC 事件的应用。

### 理想情况下相位偏移量的设置

在 Android 的模拟器代码分支里：
```C++
VSYNC_EVENT_PHASE_OFFSET_NS    = 0
SF_VSYNC_EVENT_PHASE_OFFSET_NS = 5000000
```
就是期望有下面这样理想的情况：

![VSYNC 理想情况](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/DispSync-02.svg)

在这种情况里，应用软件绘制的工作在 SurfaceFliner 合成工作开始前完成，这样，应用绘制的内容就可以在下一个 HW SYNC 信号到达时得到显示。这样的延迟最小。

### 实际项目里相位偏移量的设置

上一节所讲的是理想情况。但实际项目不能这样考虑。能在几个毫秒里完成绘制工作的一定是小程序，内容简单，人们也不会在乎它是否流畅。而人们在乎的那些软件，往往就是高负载的软件，例如，大型游戏、VR游戏、视频播放器等等。因此相位偏移量需要从高负载的场景进行设置。

在 Android Nexus5 的代码分支里：
```C++
VSYNC_EVENT_PHASE_OFFSET_NS    = 7500000
SF_VSYNC_EVENT_PHASE_OFFSET_NS = 5000000
```

![VSYNC 通常情况](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/DispSync-03.svg)

因为高负载的软件，很可能在一个周期时间里是完不成绘制一帧的工作的。因此在实际项目里，要确保的是 SurfaceFlinger 的合成工作，在系统高负载的情况下，在一个周期时间里一定能完成。这样，在多进程/线程的工作环境里，在上一个周期时间能提交新的绘制内容的窗口，将在下一次 HW VSYNC 信号到达时能显示出去。所以，SurfaceFlinger 的合成工作，比应用的绘制工作要先启动，这样合成操作在一个周期时间里有更多的工作时间和资源。

所以，应用软件预测现在开始绘制的帧要显示到屏幕上的最小延迟为：
```C++
(2 * VSYNC_PERIOD - (vsyncPhaseOffsetNs % VSYNC_PERIOD))
```

所以，在一个 VSYNC 事件中，显示设备开始显示帧 N，而 SurfaceFlinger 开始为帧 N+1 合成窗口，应用处理等待的输入并生成帧 N+2。这是通常情况。

# 基于接口(interface)的设计

从 HAL 到 Framework，Android 系统就是围绕着接口(interface)进行设计与实现。因此弄清楚 HAL & Framework 中的接口(interface)的功能与关系就显得十分重要。而接口(interface)如同工业管线里的管道阀门，控制着数据的流量和流向。理解了接口(interface)的功能和作用，基本上就理解了系统的运作模式。

## 接口(Interface)列表与主要功能(Function)

### 跨越进程/线程的接口(Interface)

相关接口(interface)的定义，位于"frameworks/native/include/gui/"目录。除了 ISensorEventConnection & ISensorServer 这2个接口没用到，SurfaceFlinger 都有应用到其它所有接口：
* IConsumerListener
  - onFrameAvailable()
  - onFrameReplaced()
  - onBuffersReleased()
  - onSidebandStreamChanged()
* IDisplayEventConnection
  - getDataChannel()
  - setVsyncRate()
  - requestNextVsync()
* IGraphicBufferAlloc
  - createGraphicBuffer()
* IGraphicBufferConsumer
  - acquireBuffer()
  - releaseBuffer()
* IGraphicBufferProducer
  - dequeueBuffer()
  - queueBuffer()
* IProducerListener
  - onBufferReleased()
* ISurfaceComposerClient
  - createSurface()
  - destroySurface()
* ISurfaceComposer
  - createConnection()
  - createGraphicBufferAlloc()
  - createDisplayEventConnection()
  - createDisplay()
  - destroyDisplay()

| No. | Interface               | Realized                | Usage                  |
|:---:|-------------------------|-------------------------|------------------------|
| 1   | IConsumerListener       | ProxyConsumerListener   | BufferQueueProducer    |
| 2   | IDisplayEventConnection | EventThread::Connection | DisplayEventReceiver   |
| 3   | IGraphicBufferAlloc     | GraphicBufferAlloc      | BufferQueueProducer    |
| 4   | IGraphicBufferConsumer  | BufferQueueConsumer     | SurfaceFlingerConsumer |
| 5   | IGraphicBufferProducer  | BufferQueueProducer     | Surface                |
| 6   | IProducerListener       | DummyProducerListener   |                        |
| 7   | ISurfaceComposerClient  | Client                  | SurfaceFlinger         |
| 8   | ISurfaceComposer        | SurfaceFlinger          | SurfaceFlinger         |


### 与 Graphic Buffer 相关的接口(interface)
* ANativeWindow
  - dequeueBuffer()
  - queueBuffer()
* ANativeWindowBuffer
  - handle : buffer_handle_t
* alloc_device_t
  - alloc()
  - free()
* gralloc_module_t
  - registerBuffer()
  - unregisterBuffer()
  - lock()
  - unlock()

| No. | Interface           | Realized      | Usage                  |
|:---:|---------------------|---------------|------------------------|
| 1   | ANativeWindow       | Surface       | EGLSurface             |
| 2   | ANativeWindowBuffer | GraphicBuffer | EGLImage               |
| 3   | alloc_device_t      | HAL plugin    | GraphicBufferAllocator |
| 4   | gralloc_module_t    | HAL plugin    | GraphicBufferMapper    |

### BufferQueue 相关的接口(interface)
* ConsumerBase
  - SubClass ConsumerListener
  - Create ProxyConsumerListener
  - Required IGraphicBufferConsumer
  - Required FrameAvailableListener
* ConsumerListener
  - onFrameAvailable()
  - onFrameReplaced()
  - onBuffersReleased()
  - onSidebandStreamChanged()
* ContentsChangedListener
  - SubClass FrameAvailableListener
  - onSidebandStreamChanged()
* FrameAvailableListener
  - onFrameAvailable()
  - onFrameReplaced()

| No. | Interface               | Realized                | Usage                  |
|:---:|-------------------------|-------------------------|------------------------|
| 1   | IGraphicBufferProducer  | BufferQueueProducer     | Surface                |
| 2   | IGraphicBufferConsumer  | BufferQueueConsumer     | SurfaceFlingerConsumer |
| 3   | IProducerListener       | DummyProducerListener   |                        |
| 4   | IConsumerListener       | ProxyConsumerListener   | BufferQueueProducer    |
| 5   | ConsumerListener        | ConsumerBase            | IConsumerListener      |
| 6   | FrameAvailableListener  | ContentsChangedListener | ConsumerListener       |
| 7   | ContentsChangedListener | Layer                   | ConsumerListener       |
| 8   | ConsumerBase            | SurfaceFlingerConsumer  | SurfaceFlinger         |
| 9   | IGraphicBufferAlloc     | GraphicBufferAlloc      | BufferQueueProducer    |

### 与 Display 相关的接口(interface)
* DisplaySurface
  - beginFrame()
  - prepareFrame()
  - compositionComplete()
  - advanceFrame()
  - onFrameCommitted()
* RenderEngine
* hwc_composer_device_1
  - prepare()
  - set()
* hwc_procs
  - invalidate()
  - vsync()
  - hotplug()

| No. | Interface             | Realized           | Usage          |
|:---:|-----------------------|--------------------|----------------|
| 1   | DisplaySurface        | FramebufferSurface | SurfaceFlinger |
| 2   | RenderEngine          | GLES20RenderEngine | SurfaceFlinger |
| 3   | hwc_composer_device_1 | HAL plugin         | HWComposer     |
| 4   | hwc_procs             | HWComposer         | SurfaceFlinger |

## 责任(Responsibility)与关系(Relationship)

在 Android 图形系统中，主要就是 Producer-Consumer 模式。体现 Producer-Consumer 模式的类就是 BufferQueue。而大多数接口(Interface)，基本上就是位于生产端/消费端这两端，定义着各种抽象功能，从而定义了数据的流向。

同时，Android 图形系统根据功能域的划分，将整个图形处理的流水线划分为多个阶段(stage)。每个阶段的核心，都是 BufferQueue，而两端就是接口(Interface)的实现。这就体现了在不同阶段，对图像数据的不同处理。通过分析 BufferQueue 消费端的 ConsumerBase 接口(Interface)的具体实现，也就是管道的终点(endpoint)，就可以知道该 BufferQueue 所处的阶段。

典型的，显示在 LCD/HDMI 上面的界面就是两阶段(2-stage)的 Producer-Consumer 模式。而虚拟显示，则是多阶段的 Producer-Consumer 模式。

而 ConsumerBase 接口(Interface)的具体实现有：

* Stage-1 Realized

| No. | Realized           | Usage                  |
|:---:|--------------------|------------------------|
| 1   | BufferItemConsumer | Camera Input Stream    |
| 2   | CpuConsumer        | ScreenCapture          |
| 3   | GLConsumer         | SurfaceFlingerConsumer |
| 4   | GrallocConsumer    | renderscript           |
| 5   | RingBufferConsumer | Camera ZSL Stream      |

* Stage-2 Realized

| No. | Realized              | Usage         |
|:---:|-----------------------|---------------|
| 1   | FramebufferSurface    | DisplayDevice |
| 2   | VirtualDisplaySurface | DisplayDevice |

本文主要讨论普通应用 UI 的显示流程，也就是第一阶段的 GLConsumer/SurfaceFlingerConsumer 这个端点，以及第二阶段的 FramebufferSurface 这个端点。

### Client / Server 之间的接口(Interface)

从 UI 程序的角度看，最先需要理解的是 Client / Server 程序之间的跨进程接口(Interface)。Android 图形系统，Client / Server 程序之间其实是互为 Producer-Consumer 的模式。具体见下面的类协作图：

![Surface - Client-Server](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Surface%20Component%20Diagram%20-%20Client-Server.svg)

图的上半部分，是 Surface 的 Client / Server 协作图，涉及3个跨进程接口(Interface)：
* IGraphicBufferProducer
* ISurfaceComposerClient
* ISurfaceComposer

这其实就是内容(Content)的 Producer-Consumer 的传输路径，从 Surface 生产，经过 IGraphicBufferProducer 到达 Layer，最后到达 SurfaceFlinger + HWComposer 进行消费。

图的下半部分，是 VSYNC 的 Client / Server 协作图，涉及2个跨进程接口(Interface)：
* ISurfaceComposer
* IDisplayEventConnection

这其实就是 VSYNC 信号的 Producer-Consumer 的传输路径，从 SurfaceFlinger + HWComposer 生产，经过 IDisplayEventConnection 到达 Application 进行消费。

这张图还体现了 Client / Server 两端类的对称设计。同时各层级类的生成和调用关系也是对称的。

| No. |   Client's Class      | Interface               | Server's Class |
|:---:|-----------------------|-------------------------|----------------|
| 1   | Surface               | IGraphicBufferProducer  | Layer          |
| 2   | SurfaceComposerClient | ISurfaceComposerClient  | Client         |
| 3   | ComposerService       | ISurfaceComposer        | SurfaceFlinger |
| 4   | DisplayEventReceiver  | IDisplayEventConnection | EventThread    |

### Stage-1 两端的接口(Interface)

一般分析 BufferQueue 的应用，大多数就是分析图形流水线的第一阶段，就是内容(Content) 从 Surface 到达 SurfaceFlingerConsumer 这一个生产循环。这在前面已经详细分析过。这里不再重复，只贴出 BufferQueue 的协作图做对比：

![Buffer Queue - Client-Server](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Buffer%20Queue%20Component%20Diagram%20-%20Client-Server.svg)

这阶段的 BufferQueue 的协作图，涉及到大多数图形相关的接口(Interface)：
* IGraphicBufferProducer
* IGraphicBufferConsumer
* IGraphicBufferAlloc
* IProducerListener
* IConsumerListener
* ANativeWindow
* ANativeWindowBuffer

相关的功能前面已经详细分析过，这里不再重复。这里需要再次说明一点，这一阶段的内容生产的节拍由 Application 来决定，也就是调用 eglSwapBuffers() 的频率。例如玩游戏时，键盘鼠标的输入，传感器的输入，网络上传来的队友和对手的消息，都将引发游戏引擎生产新的游戏画面，然后调用 eglSwapBuffers() 来刷新屏幕。游戏引擎对输入的反馈越灵敏越好。

### Stage-2 两端的接口(Interface)

图形流水线的第二阶段，就是内容(Content) 从 DisplayDevice 到达 DisplaySurface 这一个消费循环。

这阶段的 BufferQueue 的协作图，涉及到的接口(Interface)和前面差不多，只新增了2个接口：
* DisplaySurface
* hwc_composer_device_1

DisplaySurface 接口(Interface)的主要功能：
- beginFrame() : 在确定合成配置之前，在合成循环的开头调用 beginFrame。DisplaySurface 应该做任何它需要做的事情，以使 HWComposer 能够决定如何合成帧(frame)。我们传递进来的参数 mustRecompose，是为了让 VirtualDisplaySurface 的状态机保持快乐，而不必在没有任何变化的情况下去排队等待缓冲区。
- prepareFrame() : prepareFrame 在合成配置确定之后，但在合成发生之前调用。DisplaySurface 可以使用合成类型来决定如何管理关于此帧的在 GLES 和 HWC 之间的缓冲流。
- compositionComplete() : 应当在帧的合成渲染完成时调用（但不一定已经调用了 eglSwapBuffers）。某些旧驱动程序要求用此方法进行同步。如果不再支持 HWC 1.0 版本，此方法将被废弃。
- advanceFrame() : 通知 Surface，此帧的 GLES 合成已完成，Surface 应确保 HWComposer 具有此帧的正确缓冲区。有些实现可能只会在发生 GLES 合成时向 HWComposer 推送一个新的缓冲区，而其它实现则是在每一帧上推送一个新的缓冲区。调用 advanceFrame 之后必须跟着调用一次 onFrameCommitted，因为 advanceFrame 可能会再次被调用到。
- onFrameCommitted() : onFrameCommitted 在将帧提交给硬件合成器之后调用。Surface 会收集此帧的缓冲区的释放栅栏(release fence)。

类 DisplayDevice 是 DisplaySurface 接口的代理：

| No. | DisplayDevice            | DisplaySurface        |
|:---:|--------------------------|-----------------------|
| 1   | beginFrame()             | beginFrame()          |
| 2   | prepareFrame()           | prepareFrame()        |
| 3   | swapBuffers()            | advanceFrame()        |
| 4   | compositionComplete()    | compositionComplete() |
| 5   | onSwapBuffersCompleted() | onFrameCommitted()    |
| 6   | setDisplaySize()         | resizeBuffers()       |

这里的类的关系的设计有点复杂：
* 在 SurfaceFlinger 中，一个显示设备对应一条 DisplayDevice-DisplaySurface 管道。图形系统中：
  - 一定会有一个基本显示设备，一般是 LCD。
  - 可能会有一个扩展显示设备，一般是 HDMI。
  - 可能会有0个或多个虚拟显示设备，例如无线屏显。
* 类 DisplayDevice 是 DisplaySurface 接口的代理。
* 同时类 DisplayDevice 和 DisplaySurface 接口之间插入一个 BufferQueue。这是因为：
  - Layer 之间按照 z-order 合成，实际上就是产生了新的内容。这个内容由物理显示设备消费。
  - SurfaceFlinger 在合成时，只和 DisplayDevice 打交道。DisplayDevice 是新内容的生产端。由 DisplayDevice 提供 Surface，并生成 GLES 合成所用的 EGLSurface。一个显示设备一个 Surface。
  - 该 Surface 下面的 GraphicBuffer，由 DisplaySurface 提供相应显示设备的 Framebuffer 构造。最终，合成到 Framebuffer 上面的图像就显示到设备上。所以 DisplaySurface 是新内容的消费端。

这里需要再次说明一点，这一阶段的内容消费的节拍由 VSYNC 信号决定。实际的合成操作在 SurfaceFlinger::handleMessageRefresh() 方法里，这是一个很固定的调用序列：
```C++
* preComposition();     //合成前的准备
* rebuildLayerStacks(); //重新构建layer栈: z-order
* setUpHWComposer();    //HWComposer的设定
* doDebugFlashRegions();//显示调试信息
* doComposition();      //正式合成工作
* postComposition();    //合成的后期工作
```

从 SurfaceFlinger 到 DisplayDevice 到 DisplaySurface 这3级调用序列如下：
```C++
00) SurfaceFlinger::handleMessageRefresh()
  01) preComposition();     //合成前的准备
  01) rebuildLayerStacks(); //重新构建layer栈: z-order
  01) setUpHWComposer();    //HWComposer的设定
    02) DisplayDevice::beginFrame()
      03) DisplaySurface::beginFrame()
    02) HWComposer::prepare()
      03) hwc_composer_device_1::prepare()
    02) DisplayDevice::prepareFrame()
      03) DisplaySurface::prepareFrame()
  01) doDebugFlashRegions();//显示调试信息
  01) doComposition();      //正式合成工作
    02) doDisplayComposition()
      03) DisplayDevice::swapBuffers()
        04) eglSwapBuffers()
        04) DisplaySurface::advanceFrame()
    02) DisplayDevice::compositionComplete()
      03) DisplaySurface::compositionComplete()
    02) postFramebuffer()
      03) HWComposer::commit()
        04) hwc_composer_device_1::set()
      03) DisplayDevice::onSwapBuffersCompleted()
        04) DisplaySurface::onFrameCommitted()
  01) postComposition();    //合成的后期工作
    02) DisplayDevice::onSwapBuffersCompleted()
      03) DisplaySurface::onFrameCommitted()
```

调用序列图如下：
![DisplayDevice-DisplaySurface](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/SurfaceFlinger%20Sequence%20Diagram%20-%20DisplayDevice-DisplaySurface.svg)

DisplaySurface 接口有2个实现：
* FramebufferSurface
* VirtualDisplaySurface

下面就简单分析这两种实现的设计。

#### FramebufferSurface 的设计

下图是 DisplayDevice-FramebufferSurfac 的类协作图：

![DisplayDevice-FramebufferSurface](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Buffer%20Queue%20%20Component%20Diagram%20-%20DisplayDevice-FramebufferSurface.svg)

因为 FramebufferSurface 管理的是物理显示设备的 Framebuffer。可以认为 FramebufferSurface 是 Android 图形流水线的终点。所以 FramebufferSurface 的设计和前面的图形消费端的类的实现没有什么特别的。
* FramebufferSurface 实现了 ConsumerBase 接口，所以可以调用 IGraphicBufferConsumer 接口的方法。
* FramebufferSurface 重载了 ConsumerBase::onFrameAvailable() 虚函数。所以 onFrameAvailable() 消息传递的路径和第一阶段的有点不一样。

```C++
FramebufferSurface::onFrameAvailable()
00) BufferQueueProducer::queueBuffer()
  01) IConsumerListener::onFrameAvailable() == BnConsumerListener::onFrameAvailable() == BufferQueue::ProxyConsumerListener::onFrameAvailable()
    02) ConsumerListener::onFrameAvailable() == FramebufferSurface::onFrameAvailable()
      03) HWComposer::fbPost()
        04) HWComposer::setFramebufferTarget()
```

调用序列图如下：
![DisplayDevice-FramebufferSurface](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/SurfaceFlinger%20Sequence%20Diagram%20-%20DisplayDevice-FramebufferSurface-HWComposer.svg)

#### VirtualDisplaySurface 的设计

VirtualDisplaySurface 管理的是普通的 GraphicBuffer。图形流水线到此，既是结束，也是开始。所以 VirtualDisplaySurface 的设计有点复杂，既需要调用 IGraphicBufferConsumer 接口，也需要调用 IGraphicBufferProducer 接口。因为相关内容太多，这里不再展开讨论。

下图是 DisplayDevice-VirtualDisplaySurface 的协作图：
![DisplayDevice-VirtualDisplaySurface](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Buffer%20Queue%20%20Component%20Diagram%20-%20DisplayDevice-VirtualDisplaySurface.svg)

下图是 DisplayDevice-VirtualDisplaySurface 的调用序列图：
![DisplayDevice-VirtualDisplaySurface](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/SurfaceFlinger%20Sequence%20Diagram%20-%20DisplayDevice-VirtualDisplaySurface-HWComposer.svg)

### 两阶段之间的连接

阶段一和阶段二之间的连接，可以从下面的 Layer-DisplayDevice 协作图看出来。
![Stage Linker](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/Buffer%20Queue%20%20Component%20Diagram%20-%20Linker.svg)

在 SurfaceFlinger 中，合成工作分成两个步骤完成：
* handleMessageInvalidate() : 处理 VSYNC 信号。但不进行实际的合成操作，而是在事件队列里插入一个 REFRESH 信号，触发下一步的操作。
* handleMessageRefresh() : 处理 REFRESH 信号，进行实际的合成操作。

这是一个典型的 Command Pattern。与两阶段之间的连接相关的调用顺序如下：
```C++
00) SurfaceFlinger::handleMessageInvalidate()
  01) SurfaceFlinger::handlePageFlip()
    02) Layer::latchBuffer()
      03) SurfaceFlingerConsumer::updateTexImage()
        04) SurfaceFlingerConsumer::acquireBufferLocked()
          05) GLConsumer::acquireBufferLocked()
            06) ConsumerBase::acquireBufferLocked()
        04) GLConsumer::updateAndReleaseLocked()
          05) GLConsumer::releaseBufferLocked()
            06) ConsumerBase::releaseBufferLocked()
        04) GLConsumer::bindTextureImageLocked()

00) SurfaceFlinger::handleMessageRefresh()
  01) SurfaceFlinger::doComposition()
    03) SurfaceFlinger::doDisplayComposition()
      04) SurfaceFlinger::doComposeSurfaces()
        05) Layer::draw()
          06) Layer::onDraw()
            07) SurfaceFlingerConsumer::bindTextureImage()
              08) GLConsumer::bindTextureImageLocked()
            07) Layer::drawWithOpenGL()
```

相关的调用序列图如下：
![Stage Linker](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/general-design/SurfaceFlinger%20Sequence%20Diagram%20-%20Linker.svg)

前面强调过：内容生产阶段的节拍由 Application 来决定的；内容消费阶段的节拍由 VSYNC 信号决定。那两个阶段的工作节拍的协调，就是编舞者(Choreographer) 项目要解决的问题。如同在一条有多个红绿灯的交通大道，红绿灯之间要协调，才能使得车流顺畅不阻塞。只有流水线上各个工作节拍相协调，才能使得流水线不会出现大的阻塞和性能抖动情况。

回过头看，Application 要想 UI 显示顺滑，就要适应 VSYNC 的工作模式。VSYNC 以 60HZ 频率工作，Application 以 120HZ 频率生产内容是没有意义的。同时，具有复杂 UI 内容的 Application，如动作游戏，如果生产一帧的内容时间太长，最好使内容生产分段，每段的时间控制在 16.67ms 以内，则 UI 显示就会顺滑很多。


# 小结

图形和媒体管道可以认为是一条挂载着多个摆弄缓冲区(Buffer)的设备的流水线。同时，Android 图形系统根据功能域的划分，将整个图形处理的流水线划分为多个阶段(stage)。每个阶段的核心，就是 BufferQueue。从应用软件生产显示内容(Content)到 SurfaceFlinger 消费内容，通常的操作，就是一个两阶段的生产-消费循环。

生产循环，将一个窗口某个时段的内容从应用软件，也就是客户端(Client side)，送达服务端(Server side)，也就是 SurfaceFlinger。从 Surface 类开始，最后到达 Layer 类。每一对 Surface-Layer 对应一个 BufferQueue。因为系统中有多个应用软件，每个软件有多个 Surface。每个进程/线程不可能协调一致，所以每个承载着内容(Content)的 GraphicBuffer，也就是帧(Frame)的到达，是异步和随机的。

消费循环，将所有在显示区域能看到内容的 Layer 进行合成。从 DisplayDevice 类开始，最后到达 DisplaySurface 接口(Interface)的实现。每个显示设备对应一个 BufferQueue。这阶段的工作节拍就是定时的 VSYNC 信号。FramebufferSurface 类是 DisplaySurface 接口(Interface)的一个实现。LCD 显示设备就是用 DisplayDevice-FramebufferSurface 这一对生产-消费关系来表达。

因为内容的生产是随机和异步的，而内容消费，也就是显示设备的工作原理是基于 VSYNC 信号的，是定时的。如果生产和消费在一个循环里，则有可能内容的到达会打断合成操作，从而造成显示内容的撕裂；也有可能耗时的合成操作阻塞了内容的到达，从而阻塞了生产。所以为了显示顺滑，将生产-消费分成了两个阶段。同时为了显示更顺滑，生产循环和消费循环的工作节拍要用 VSYNC 信号协调，如同大马路上的红绿灯要协调一样。这就是编舞者(Choreographer) 项目要解决的问题。

为了在多核异构系统中提高并行的效率，Android 系统引入了显式同步机制。在图形系统中，主要有这3类同步栅栏(Fence):
* 获取栅栏(Acquire fence)。每层(Layer)一个。代表着该 GraphicBuffer 承载的内容生成结束，HWComposer 可以进行读取。
* 释放栅栏(Release fence)。每层(Layer)一个。代表着 HWComposer 对内容读取完毕，该 GraphicBuffer 可以交给应用进行写入。
* 退出栅栏(Retire fence)。整个图形框架就一个。代表着当前合成完的 framebuffer 已经由 HWComposer 显示到屏幕上。

所以合成服务器(HWComposer)是内容汇总的地方，同时也是同步栅栏(Fence)集中处理的地方。

| No. | Fence         | Producer                                               | Consumer                                                |
|:---:|---------------|--------------------------------------------------------|---------------------------------------------------------|
| 1   | Acquire fence | eglSwapBuffers() / before ANativeWindow::queueBuffer() | HWComposer::commit() / hwc_composer_device_1::set()     |
| 2   | Release fence | HWComposer::commit() / hwc_composer_device_1::set()    | eglSwapBuffers() / after ANativeWindow::dequeueBuffer() |
| 3   | Retire  fence | HWComposer::commit() / hwc_composer_device_1::set()    | DispSync::addPresentFence()                             |

所以从总的架构看，客户端(Client side)和服务端(Server side)互为 Producer-Consumer 关系。

# 参考文件
1. [The Android Graphics microconference](https://lwn.net/Articles/569704/)
1. [Graphics](https://source.android.com/devices/graphics/index.html)
1. [BufferQueue and gralloc](https://source.android.com/devices/graphics/arch-bq-gralloc)
1. [Android's Graphics Buffer Management System (Part II: BufferQueue)](https://www.codeproject.com/Articles/990983/Androids-Graphics-Buffer-Management-System-Part-II)
1. [Implementing the Hardware Composer HAL](https://source.android.com/devices/graphics/implement-hwc)
1. [Implementing VSYNC](https://source.android.com/devices/graphics/implement-vsync)
1. [Android SurfaceFlinger 学习之路(五)----VSync 工作原理](http://windrunnerlihuan.com/2017/05/25/Android-SurfaceFlinger-%E5%AD%A6%E4%B9%A0%E4%B9%8B%E8%B7%AF-%E4%BA%94-VSync-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86/)

