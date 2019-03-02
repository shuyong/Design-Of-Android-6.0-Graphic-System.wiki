# Surface & GraphicBuffer的设计

缓冲区系统是闭环的。在闭环路径中，存在从消费者返回到生产者的缓冲区路径。 

类 BufferQueue 有一个静态的工厂方法，BufferQueue::createBufferQueue，用于创建 BufferQueue 实例。 

类 BufferQueue 只是类 BufferQueueCore 的一个很薄的外观(facade)。BufferQueueCore 包含实际的实现逻辑。为了简化讨论，我不会区分这些类。 

使用 BufferQueue 相当简单。首先，生产者和消费者连接到缓冲队列。 

* 生产者从 BufferQueue 中取出一个“空”缓冲区（dequeueBuffer） 
* 生产者（例如照相机）将图像或图形数据复制到缓冲器中。 
* 生产者将“已填充好”的缓冲区返回到 BufferQueue（queueBuffer）。 
* 消费者接收到“已填充好”的缓冲区的存在（通过回调函数）的指示。 
* 消费者从 BufferQueue（acquireBuffer）中获取此缓冲区。 
* 当消费者完成消费时，缓冲区被释放回到 BufferQueue（releaseBuffer）。 

直接用图 

生产者和消费者可以驻留在不同的进程中，总是使用 Binder 达成目的。 

BufferQueueProducer 是 IGraphicBufferProducer 后面做粗活的类。BufferQueueProducer 与 BufferQueueCore 保持密切关系，并直接访问其成员变量，包括互斥体、条件和其他重要成员（例如其指向 IGraphicBufferAlloc 的指针）。就我个人而言，我不喜欢这个实现——它既混乱又脆弱。 

当 BufferQueue 被生产者使用 dequeueBuffer 请求提供一个空白缓冲区时，它试图从 BufferQueueCore 那里获取一个缓冲区。BufferQueueCore 维护着一组缓冲区及其状态（DEQUEUED、QUEUED、ACQUIRED、FREE）。如果在缓冲区数组中找到空闲槽，但是这个槽不包含缓冲区，或者如果生产者被明确地要求重新分配缓冲区，那么 BufferQueueProducer 使用 BufferQueueCore 的方法来分配新的缓冲区。 

直接用图 

最初，所有的 dequeueBuffer 调用都会导致新缓冲区的分配。但是，因为这是一个闭环系统，缓冲区使用者在缓冲区消耗完内容后会返回缓冲区（通过调用 releaseBuffer），我们将看到系统在很短的时间内达到平衡。请注意，尽管 BufferQueueCore 可以维护可变大小的 GraphicBuffer 对象数组，但是将所有缓冲区设置为相同大小是明智的。否则，每个调用 dequeueBuffer 可能需要分配一个新的 GraphicBuffer 实例。 

类 BufferQueueCore 不直接存储 GraphicBuffer ——它使用类 BufferItem，其中包含指向 GraphicBuffer 实例的指针，包含有各种其他元数据。 

异步通知接口 IConsumerListener 和 IProducerListener 用于向侦听器报警事件，例如缓冲区已准备好可以消费（IConsumerListener::onFrameAvailable）或一个空缓冲区已可用（IProducerListener::onBufferReleased）。这些回调接口也使用Binder，并且可以跨越进程边界。 

# Graphic & Surface的设计
类图
协作图

# Graphic & Surface的实现
从C语言接口到C++对象的调用

# 算法
各大模块的算法

# 参考文件
1. [Android's Graphics Buffer Management System (Part II: BufferQueue)](https://www.codeproject.com/Articles/990983/Androids-Graphics-Buffer-Management-System-Part-II)
