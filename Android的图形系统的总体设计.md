
要了解 Android 图形系统，需首先了解后台的 BufferQueue 和 gralloc HAL。

# BufferQueue的设计


# Surface / GraphicBuffer的设计

# VSYNC模块的设计

## 总体的设计

对象分为主动对象和被动对象，主动对象内部包含一个线程，可以自动完成动作或改变状态，而一般的被动对象只能通过被其他对象调用才有所作为。在多线程程序中，经常把一个线程封装到主动对象里面。

SurfaceFlinger
DispSyncThread
EventControlThread
EventThread

class VSyncThread : 虚拟VSYNC事件生成器

class DispSyncThread: 使用DispSync模型
class EventControlThread: Vsync信号开关
class EventThread : public Thread, private VSyncSource::Callback {}
  vsyncSrc   -> "app" -> mEventThread   -> 生成VSYNC-app信号
  sfVsyncSrc -> "sf"  -> mSFEventThread -> 生成VSYNC-sf信号

DispSync
DispSync 维护显示设备基于硬件的周期性 VSYNC 事件的模型，并使用该模型在硬件 VSYNC 事件的特定相位偏移处执行周期性回调。
在Android系统中,只有一个DispSync。

DispSyncSource
用DispSync模型实现VsyncSource接口。会callback到其相应的EventThread。vsyncSrc/sfVsyncSrc

EventThread
VSYNC event处理线程。在系统中有两个EventThread(mEventThread/mSFEventThread)，一个用于VSYNC-app，另一个用于VSYNC-sf。其记录App和SurfaceFlinger的requestnextVsync()请求。EventThread线程因此给App和SurfaceFlinger发送VSYNC event。

MessageQueue
主要处理surfaceflinger的Vsync请求和发送VSYNC事件给surfaceFlinger。只有一个MessageQueue -> mSFEventThread。




类图
协作图
消息的流动

## DispSync 

DispSync 维护显示设备基于硬件的周期性 VSYNC 事件的模型，并使用该模型在硬件 VSYNC 事件的特定相位偏移处周期性执行回调。 

DispSync 实质上是一个软件锁相回路 (PLL)，它可以生成由 Choreographer 和 SurfaceFlinger 使用的 VSYNC 和 SF VSYNC 信号，即使没有来自硬件 VSYNC 的偏移也是如此。
 
DispSync 流程见下图：

![DispSync flow](https://source.android.com/devices/graphics/images/dispsync.png)

DispSync 具有以下特点： 
* 参考。HW_VSYNC_0。 
* 输出。VSYNC 和 SF VSYNC。 
* 反馈。来自 Hardware Composer 的退出栅栏(Retire fence)有信号状态的时间戳。  

## VSYNC 偏移 

应用和 SurfaceFlinger 渲染循环应同步到硬件 VSYNC。在 VSYNC 事件中，显示设备开始显示帧 N，而 SurfaceFlinger 开始为帧 N+1 合成窗口。应用处理等待的输入并生成帧 N+2。 

与 VSYNC 同步会实现一致的延迟时间。它可以减少应用和 SurfaceFlinger 中的错误，以及相位内外显示设备之间的漂移。但是，这要假定应用和 SurfaceFlinger 的每帧时间没有很大变化。尽管如此，延迟至少为两帧。 

为了解决此问题，您可以通过使应用和合成信号与硬件 VSYNC 相关，从而利用 VSYNC 偏移减少输入设备到显示设备的延迟。这是有可能的，因为应用加合成通常需要不到 33 毫秒的时间。 

VSYNC 偏移的结果是具有相同周期和偏移相位的三个信号： 
* HW_VSYNC_0。显示设备开始显示下一帧。 
* VSYNC。应用读取输入内容并生成下一帧。 
* SF VSYNC。SurfaceFlinger 开始为下一帧进行合成。 

通过 VSYNC 偏移，SurfaceFlinger 接收缓冲区并合成帧，而应用处理输入内容并渲染帧，所有这些操作都在一个时间段内完成。 

注意：VSYNC 偏移会缩短可用于应用和合成的时间，因此增加了出错几率。

## VSYNC 和 SF_VSYNC 偏移 

VSYNC_EVENT_PHASE_OFFSET_NS 和 SF_VSYNC_EVENT_PHASE_OFFSET_NS 根据高负载用例进行了保守设置，例如在窗口过渡期间进行部分 GPU 合成或 Chrome 滚动显示包含动画的网页。这些偏移允许较长的应用渲染时间和较长的 GPU 合成时间。 

超过一两毫秒的延迟时间是非常明显的。因此建议集成彻底的自动化错误测试，以便在不显著增加错误计数的前提下最大限度减少延迟时间。 

## VSYNC/退出偏移 

退出栅栏(Retire fence)的有信号状态时间戳必须与 HW VSYNC 相符，即使在不使用偏移相位的设备上也是如此。否则，实际造成的错误会严重得多。智能面板通常有一个增量：退出栅栏(Retire fence)是对显示设备内存进行直接内存访问 (DMA) 的终点，但是实际的显示切换和 HW VSYNC 会晚一段时间。 

PRESENT_TIME_OFFSET_FROM_VSYNC_NS 在设备的 BoardConfig.mk Makefile 中设置。它基于显示控制器和面板特性。从退出栅栏(Retire fence)时间戳到 HW VSYNC 信号的时间是以纳秒为单位进行测量。 

## 算法说明

### 偏移算法

DispSync维护一个定期的基于硬件的vsync事件的模型。可使用该模型在硬件vsync事件的特定相位偏移处周期性地执行回调。该模型是通过addResyncSample方法向DispSync对象提供连续的硬件事件时间戳来构建的。

该模型通过使用经过addPresentFence方法传递给DispSync对象的Fence对象的时间戳来验证。这些Fence时间戳应该与硬件vsync事件相符，但它们不必是连续的硬件vsync时间。如果此方法确定当前模型准确地表现了硬件事件时间周期，就返回false以指示重新同步(通过addresynchsample)是不必要的。

addPresentFence添加了一个用于验证当前vsync事件模型的Fence。当调用addPresentFence时，无需检查Fence信号。当Fence发出信号时，其时间戳应该对应于硬件vsync事件。与addResyncSample方法不同，连续Fence的时间戳不需要对应于连续的硬件vsync事件。

当每个HwComposer集合调用会影响显示的时候，该方法将和退出Fence(retire fence)被调用到。

beginResync/addResyncSample/endResync被用来从硬件vsync事件中重新同步DispSync的模型。重新同步过程，首先调用beginResync，接着用一系列的连续的硬件vsync事件时间戳参数调用addResyncSample，最后，当addResyncSample返回'false'值，指示不再需要更多的样本时，调用rendResync。

每当显示器打开时（即打开后立即执行一次），以及每当addPresentFence返回true时（指示模型已偏离硬件vsync事件），都应执行此重新同步过程。

相位偏差
nsecs_t mPhase;
估计值和观测值的误差
nsecs_t mError;
观测值mResyncSamples，校验值mPresentFences/mPresentTimes

这是软件vsync事件相对于HWComposer上报的vsync事件的相位偏移量（以纳秒计）。在SurfaceFlinger和基于Choreographer特性的应用程序在运行每一帧时，软件vsync事件都会产生。

此相位偏移允许最小延迟的调整，从应用程序（被Choreographer系统）唤醒的时间，到窗口图像最终结果被显示的时间。该值可以是正值（在HW vsync之后）或负值（在HW vsync之前）。将其设置为0将导致两个vsync周期的最小延迟，因为app和surfaceflinger将在HW vsync到达时同时运行。将其设置为正数将导致最小延迟为：
```
(2 * VSYNC_PERIOD - (vsyncPhaseOffsetNs % VSYNC_PERIOD))
```

请注意，减少这延迟量会使应用程序更可能没有及时准备好窗口内容映像。当这种情况发生时，延迟将最终导致增加一个额外的vsync周期，动画将停顿。因此，应该保守地调整这延迟量（或者至少在意识到正在进行权衡的情况下）。
vsyncPhaseOffsetNs = 7500000

SurfaceFlinger组合操作运行时的相位偏移
sfVsyncPhaseOffsetNs = 5000000

```
DispSync
nsecs_t phase = mPhase + listener.mPhase;
mPhase          : VSYNC周期时间的偏差值。一般为"0"。
listener.mPhase : 同步事件信号源期望相对于VSYNC事件的偏移值。
                  vsyncPhaseOffsetNs   = 7500000
                  sfVsyncPhaseOffsetNs = 5000000
                  mPeriod              =16666667
                  mWakeupLatency      <=  500000
                  kErrorThreshold      =  400000 均方误差
                  kPresentTimeOffset   = PRESENT_TIME_OFFSET_FROM_VSYNC_NS = 0
phase           : 发生同步事件信号时相对于VSYNC事件的实际偏移值。

```

画图说明

### 校准算法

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
1. [Graphics](https://source.android.com/devices/graphics/index.html)
1. [Implementing the Hardware Composer HAL](https://source.android.com/devices/graphics/implement-hwc)
1. [Implementing VSYNC](https://source.android.com/devices/graphics/implement-vsync)
1. [Android's Graphics Buffer Management System (Part II: BufferQueue)](https://www.codeproject.com/Articles/990983/Androids-Graphics-Buffer-Management-System-Part-II)
1. [Android SurfaceFlinger 学习之路(五)----VSync 工作原理](http://windrunnerlihuan.com/2017/05/25/Android-SurfaceFlinger-%E5%AD%A6%E4%B9%A0%E4%B9%8B%E8%B7%AF-%E4%BA%94-VSync-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86/)

