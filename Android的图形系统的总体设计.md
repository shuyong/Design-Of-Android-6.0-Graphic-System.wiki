
要了解 Android 图形系统，需首先了解后台的 BufferQueue 和 gralloc HAL。

# BufferQueue的设计


# Surface / GraphicBuffer的设计

# VSYNC模块的设计

# 基于接口(interface)的设计

跨越进程/线程的接口(interface)
* IConsumerListener
* IDisplayEventConnection
* IGraphicBufferAlloc
* IGraphicBufferConsumer
* IGraphicBufferProducer
* IProducerListener
* ISurfaceComposerClient
* ISurfaceComposer

Surface Client / Server Component Diagram
* IGraphicBufferProducer
* ISurfaceComposerClient
* ISurfaceComposer
* IDisplayEventConnection

BufferQueue Component Diagram
* IGraphicBufferProducer
* IGraphicBufferConsumer
* IGraphicBufferAlloc
* IProducerListener
* IConsumerListener
* Surface
* ANativeWindow
* GraphicBuffer
* ANativeWindowBuffer

VSYNC Component Diagram
* IDisplayEventConnection
* ISurfaceComposer

Surface / Layer Component Diagram???

SurfaceFlinger Component Diagram

from SurfaceFlingerConsumer to FramebufferSurface Component Diagram???

from Surface to FramebufferSurface Component Diagram???

# 内容的流动与同步栅栏

图形和媒体管道可以认为是一条挂载着多个摆弄缓冲区(Buffer)的设备的流水线。在这条流水线上，有的设备，典型的有GPU，在不同的地点上还多次被使用。
内容(content)做为乘客(passenger)，是如何在流水线里移动的？
举例，A/B/C三个窗口？


协作图
序列图
算法？

# 参考文件
1. [The Android Graphics microconference](https://lwn.net/Articles/569704/)
1. [Android's Graphics Buffer Management System (Part II: BufferQueue)](https://www.codeproject.com/Articles/990983/Androids-Graphics-Buffer-Management-System-Part-II)
