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

| No. | Participant     | Class                       |
|:---:|-----------------|-----------------------------|
| 1   | Proxy           | Client                      |
| 2   | MethodRequest   |                             |
| 3   | ActivationQueue | MessageQueue                |
| 4   | Scheduler       | SurfaceFlinger(main thread) |
| 5   | Servant         | SurfaceFlinger              |
| 6   | Future          | MessageBase                 |









画图。参见文档。

# SurfaceFlinger与Hardware Composer

两段BufferQueue???
SurfaceTexture / EGL image ?
Surface / EGL Surface ?


SurfaceFlinger Component Diagram ???


# 算法
合成流程中的算法

如果超时了怎么办？

# 参考文件
1. [SurfaceFlinger and Hardware Composer](https://source.android.com/devices/graphics/arch-sf-hwc)
1. [SurfaceTexture](https://source.android.com/devices/graphics/arch-st)
1. [Java多线程编程实战指南（设计模式篇）15.1 模式与模式间的联系](http://www.broadview.com.cn/book/506)


