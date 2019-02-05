# 底层接口(Interface)的约定

## 契约式编程

Android 系统大致可以分成上下两个部分。上部是和硬件无关的抽象的平台，下部则是和硬件相关的、需要移植的底层。之间则是用硬件抽象层(Hardware Abstraction Layer / HAL)来划分： 
* Android HAL(硬件抽象层)是硬件和软件之间的桥梁。 
* Android HAL 允许 Android 应用程序/框架与设备驱动程序进行通信，并操控硬件。 
* Android HAL 提供了 C/C++ 层面的接口(interface)，下面是一个基于厂商的特定实现。 
* 大多数基于特定厂商的硬件的设备操控的实现都是在 Android HAL 中完成，而不是在设备驱动程序中完成，其中一个原因就是：设备驱动程序（开源许可证 GPL）和 HAL（Apache 许可证）之间的许可证差异。所以，HAL 的设计可以为厂商提供更多的抽象级别的接口和知识产权保护。 

在 Android 系统的进化过程中，HAL 一直尽可能地保持着稳定。旧接口一般不会修改，而是通过扩展新接口方式保证后向兼容。而且，HAL 还要求保证 C/C++ 编程语言兼容。因为从 Linux 设备驱动到底层的接口库，还有 EGL / OpenGLES，都是 C 语言的函数接口。而 Android framework 是用 C++ 编程。所以为了保证从上到下调用无碍，又要体现面向对象的编程思想，HAL 采用了很多 C/C++ 混编的技巧。其中最典型的技巧就是用 C 语言结构(struct)头部一致的特性来实现单继承，再用函数指针做结构成员实现接口(interface)类，而该接口(interface)类在 C++ 的环境里可以被实现类继承，并实现其中的接口。而且该 C++ 的实现类还可以在 C 语言的代码库里，例如 EGL / OpenGLES，被调用到。上下通畅无碍，这是很值得借鉴的编程经验。

相比之下，Android framework 层的代码变动就大很多。典型的就是 Graphic 相关的类，例如 GraphicBuffer 类和 Surface 类，为了增加新功能和优化显示效率，基本上 Android 每一个大版本的升级都会有大变动。这为代码复用带来了很大的麻烦。同时，在 Android 的文档库里，经常将 HAL 的接口约定和 Framework 层的实现混杂在一起进行说明。这对于分析和理解 Android 本身的代码没有问题。但是如果要复用 HAL 代码而重新实现一套 Framework 层，要将两者区分开，也是一个挑战。

因此，我们不但要知道 HAL 所实现的功能的目标，还需要知道 HAL 完成功能所需要的条件。这些条件，不但包括调用的参数的定义和范围，还包括调用对象的有限状态机，对象间的序列图和协作图，以及各种假设。只有了解了这些，才可以更好地了解 Android 系统的工作方式，以及更好地复用 Android 系统的代码。

## Android 的图形系统的底层接口(interface)类的代码分布 

Android 的图形系统的底层接口(interface)类的声明所涉及到头文件并不多：
``` 
* hardware/libhardware/include/hardware/fb.h 
* hardware/libhardware/include/hardware/gralloc.h 
* hardware/libhardware/include/hardware/hardware.h 
* hardware/libhardware/include/hardware/hwcomposer_defs.h 
* hardware/libhardware/include/hardware/hwcomposer.h 
* hardware/libhardware/include/hardware/power.h 
* system/core/include/cutils/native_handle.h 
* system/core/include/system/graphics.h 
* system/core/include/system/window.h 
* system/core/libsync/include/sync/sync.h 
* system/core/libsync/sync.c 
```

本文只关注接口(interface)的约定，具体的实现将在后面的文章讨论。 

下面是这些文件的功能介绍。 

### HAL 设备通用模型 

在文件 hardware.h 中，声明了 Android HAL 对设备描述的最通用的模型。设备模型被划分为模块接口(hw_module_t)和设备接口(hw_device_t)。模块接口(hw_module_t)一定会有模块方法(hw_module_methods_t)。模块方法(hw_module_methods_t)至少含有一个 open() 方法，以便能打开硬件设备，获得相应的设备接口(hw_device_t)。设备接口(hw_device_t)至少包含一个 close() 方法，以便能关闭硬件设备。 

相关的概念和用法，见后面的类图。

### 图形系统相关设备 

Android 的图形系统的底层会涉及到以下设备： 
* 帧缓冲设备(framebuffer_device_t)，声明于 fb.h，继承自设备接口(hw_device_t)。就是对显示设备(如 LCD / HDMI)的抽象描述。一台 Android 设备，至少有一个物理显示设备(LCD 或 HDMI)。也许会同时存在 LCD / HDMI 两个物理显示设备，同时具有多个虚拟显示设备。每一个显示设备，就对应一个 framebuffer_device_t 对象。 
* 合成器模块(hwc_module_t) / 合成器设备(hwc_composer_device_1_t)，声明于 hwcomposer.h / hwcomposer_defs.h。合成器模块(hwc_module_t)继承自模块接口(hw_module_t)。合成器设备(hwc_composer_device_1_t)继承自设备接口(hw_device_t)。合成器的概念和用途有点复杂。后面会详细讨论。 
* 电源模块 power_module_t，声明于 power.h，继承自模块接口(hw_module_t)。显示设备的开/关，会使用到这个模块接口。 

### 图形设备处理的对象：Buffer 

从 Android 的图形系统底层到应用程序都会应用到的两个最重要的概念：Buffer / Window，声明于 window.h。两个接口(interface)分别是：ANativeWindowBuffer(Android Native Window Buffer) / ANativeWindow(Android Native Window)，名字不言自明。这两者都继承自 Android 本地接口(android_native_base_t)。 

Android 本地接口(android_native_base_t)声明了引用计数接口(reference-counting interface)，可以在 C 语言级别实现智能指针，使得继承它的子类可以具有自我管理生命周期的功能。 

Android 本地资源接口(native_handle_t)，声明于 native_handle.h，用于描述用文件句柄方式跨越进程边界的共享资源。ANativeWindowBuffer 就是一种很典型的需要跨越进程边界的共享资源。Buffer 只有跨越进程边界进行共享，才能实现 zero-copy 功能。所以 ANativeWindowBuffer 就包含有一个 Buffer 资源接口(buffer_handle_t，native_handle_t 的别名)成员。 

图形格式(format)、图形变换(transformation)算法、颜色空间(colorspace)的相关定义，声明于 graphics.h。 

### Buffer 的管理 

Buffer 资源(buffer_handle_t)归属于 gralloc(graphics alloc) 模块，声明于 gralloc.h。gralloc 模块就是对 Buffer 资源的管理模块，参见文档[[gralloc](https://www.codeproject.com/Articles/991640/Androids-Graphics-Buffer-Management-System-Part-I)]。该模块也是很通常地分为两个部分：gralloc_module_t(继承自 hw_module_t) / alloc_device_t(继承自 hw_device_t)。后面对 gralloc 模块的表述，是指整体功能，不区分具体哪个类。 

### 同步机制 

基于 Linux 的原子同步机制，数据结构和函数声明于 sync.h，实现于 sync.c。我们需要某种 OS 级别的原子同步机制来显式地管理内存缓冲区所有权的转移，从而验证内存“所有者”是否看到了内存的一致视图。关于同步机制，在后面有详细的讨论。

# Buffer 的底层设计 

本章所说的 Buffer，与 gralloc buffer 是同一概念，是 Android 里常用的术语。

## ANativeWindowBuffer 与 ANativeWindow 的类图

ANativeWindowBuffer 与 ANativeWindow 都是用 C 语言定义的接口(interface)：

![ANativeWindowBuffer 与 ANativeWindow 的类图](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/Android%20Native%20Window%20and%20Buffer%20Class%20Diagram.svg)

在这其中，结构成员"handle : buffer_handle_t"就是对底层 Buffer 的访问指针。对这种底层 gralloc buffer 设计上的要求，见下面的章节讨论。

ANativeWindow 接口周期性使用的有2个方法：
* dequeueBuffer() 缓冲区出队。
* queueBuffer() 缓冲区入队。

这其实就是暗示着 ANativeWindow 接口背后是一个 BufferQueue。

因为在 Android 文档里对这两个接口(interface)没有太多的说明，对这两个接口的约定需要一点想象力。

## 管理 Buffer 的基本功能

做为 Buffer 的管理模块，gralloc 模块有6个基本功能： 
* 申请 alloc() / 释放 free() 缓冲区。 
* 锁定 lock() / 解锁 unlock() 缓冲区。
  - 锁定 lock() 缓冲区，意味着该缓冲区内存对于当前调用者可用。当前调用者将立即在内存中绘制内容。
  - 解锁 unlock() 缓冲区，意味着当前调用者结束绘制，该缓冲区可以交给其它设备使用。 
* 注册 registerBuffer() / 解除注册 unregisterBuffer() 缓冲区。用于跨进程的操作。
  - 当本进程得到一个别的进程已申请好的 Buffer 时，需要向底层系统注册 registerBuffer()，以便底层系统进行相应的操作，例如映射内存，使得本进程能操作相应的 Buffer。
  - 反之，当本进程不再需要该 Buffer 时，需要进行解除注册 unregisterBuffer() 操作，以便底层系统进行相应的操作，例如解除映射，对象自减计数等等，使得跨进程的 Buffer 对象状态一致，可以进行自我生命周期管理。 

下面是 gralloc 模块的类图：
![gralloc 模块的类图](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/Gralloc%20Class%20Diagram.svg)

## 共享机制

由于 gralloc buffer 跨多个进程共享，必须真正地跨进程共享内容和引用计数。这是一个 gralloc buffer 的概念，它基于文件描述符引用计数。 

把 gralloc buffer 想像为一个文件，存在多个文件描述符共同访问同一个文件。就像 kernel 对待普通文件会发生什么一样，kernel 用打开的文件描述符来跟踪它。要跨进程传输一个 gralloc buffer，你可以使用标准的 kernel 功能，在一个 socket() 带外数据上传输一个文件的描述符。 

因此，在 Android Framebuffer 层的实现里，当一个 gralloc buffer 在两个进程之间共享，每个进程都有它自己的 GraphicBuffer 对象，每个对象都有它自己的引用计数(refcount)，这些都是共享同一个底层的 gralloc buffer（但有不同的打开着的描述符）。共享通过：服务端调用 GraphicBuffer::flatten 序列化发送，和客户端调用 GraphicBuffer::unflatten 反序列化接收它。GraphicBuffer::unflatten 将调用 BufferMapper::registerBuffer，以确保 OS 底层的缓存区句柄的引用计数是正确的。 

当 GraphicBuffer 的引用计数变为零，析构函数会调用 free_handle，名字为 BufferMapper::unregisterBuffer 的方法，它将关闭文件描述符，从而递减 gralloc buffer 的引用计数。 

## 实现 Buffer 时需要考虑的硬件因素 

ANativeWindowBuffer 是一个接口(interface)，对上是屏蔽了硬件细节的抽象的方法。但对于具体实现，需要了解很多底层的硬件特性。 

ANativeWindowBuffer 的设计，有5个基本参数： 
* width 
* height 
* stride 
* format 
* usage 

宽度(width)和高度(height)，代表图形的 2D 尺寸。当描述图形缓冲区的尺寸时，需要注意两点。首先，我们需要理解维度的单位。如果尺寸用像素表示，那么我们需要理解如何将像素转换为位。为此我们需要知道颜色编码格式。 

颜色格式(format)就是用于标识颜色编码格式。常用颜色格式有 RGBA_8888，是每像素32位(每个像素有4个组分：红、绿、蓝和alpha混合，每个8位)，RGB_565 是每个像素16位(5位为红色和蓝色，6位为绿色)。此外，还有YUV格式。 

影响图形缓冲区物理尺寸的第二个重要因素是它的步幅(stride)。有些地方也称为 pitch。为了理解步幅，可见下图。 
 
![buffer stride 1](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/window-01.svg)

我们可以把内存缓冲区看作像素行和列的矩阵排列。列组成行。步幅被定义为所需要的从一条缓冲线(扫描线)的开始计数到下一条缓冲线的像素的数量(或字节，取决于描述的单位)。如上图所示，步幅必须至少等于缓冲区的宽度，但是也可以无碍地大于宽度。步幅和宽度（步幅宽度）之间的差别只是浪费了内存，而由此带来的好处是，用于存储图像或图形的内存可能不是连续的。那么，步幅是从哪里来的呢？由于硬件实现的复杂性、存储器带宽优化和其他限制，访问图形存储器的硬件可能要求缓冲区是若干字节的倍数。例如，如果对于特定的硬件模块，线路地址需要对齐到64字节，那么存储器宽度需要是64字节的倍数。如果此约束导致得到比请求时更长的扫描线，则缓冲步幅与宽度不同。步幅的另一个动机是缓冲区重用：想象一下，你想在另一个图像中引用裁剪图像。在这种情况下，裁剪（内部）图像具有不同于宽度的步幅。见下图。 
 
![buffer stride 2](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/window-02.svg)

已分配的缓冲存储器当然可以通过用户空间的代码，其实就是 CPU，写入或读取，但是首先它由不同的硬件模块写入或读取，例如 GPU (图形处理单元)、照相机、合成引擎、DMA引擎、显示控制器等。在一个经典的片上系统(SoC)中，这些硬件模块来自不同的厂商，对缓冲存储器有不同的约束，如果它们要共享缓冲区，则需要协调这些约束。例如，被 GPU 写入的缓冲器，对显示控制器应该是可读取的。缓冲区上的不同约束不一定是异构组件供应商的结果，也可能是因为优化点不同。在任何情况下，Buffer 都需要确保图像格式和内存布局对图像生产者和消费者都是一致的。这就是 usage 参数发挥作用的地方。 

参数 usage 有3个功能：一是描述软件如何读取缓冲区（从不，很少，经常）；二是描述软件如何写入缓冲区（从不，很少，经常）。三是描述硬件如何使用缓冲区：作为 OpenGL ES 纹理(texture)或 OpenGL ES 渲染(render)目标；由 2D 硬件位块传送器(blitter)、HWComposer、framebuffer 设备或硬件视频编码器写入；或由硬件相机流水线读取；做为零快门延迟相机队列的一部分；做为 RenderScript 分配缓存；在外部显示器上全屏显示；或用作光标。 

显然，颜色格式和 usage 标志之间可能存在某种耦合。例如，如果 usage 参数指示缓冲区由相机写入并由视频编码器读取，则格式必须为两个硬件模块所接受。 

如果软件需要访问缓冲区内容（或读或写），那么 Buffer 需要确保从物理地址空间到CPU的虚拟地址(virtual address)空间的映射以及缓存(cache)保持一致。 

## 影响图形内存布局的其它因素

除了前面介绍的参数以外，还有其他因素影响如何分配图形和图像内存，以及如何存储(内存布局)和访问图像： 

### 对齐(Alignment)

再一次，不同的硬件可能施加或硬或软的内存对齐要求。不遵守硬要求将导致硬件无法执行其功能，而不遵守软要求将导致硬件的不最佳使用（通常体现在功率、发热和性能方面）。 

### 颜色空间，格式和内存布局(Color Space, Formats and Memory Layout)

这里有几种颜色空间，其中最熟悉的是 YCbCr（图像）和 RGB（图形）。在每个颜色空间内，信息可以不同地编码。一些 RGB 编码例子包括 RGB565（16位；红色和蓝色各5位，绿色6位）、RGB888（24位）或ARGB8888（32位；具有α混合通道）。YCbCr 编码格式通常采用色度子采样。参见文档[[gralloc](https://www.codeproject.com/Articles/991640/Androids-Graphics-Buffer-Management-System-Part-I)]的说明。

### 堆砌(Tiling)

如果片上系统(SoC)的硬件使用访问相邻像素块为主的算法，那么安排图像内存布局，使得相邻像素以线状布局，而不是通常的位置的布局，这可能更有效率。这称为平铺。 

一些图形/图像硬件使用更精细的拼接，例如支持两种拼接大小：一组小拼接可以以某种扫描顺序排列在较大的拼接内。参见文档[[gralloc](https://www.codeproject.com/Articles/991640/Androids-Graphics-Buffer-Management-System-Part-I)]的说明。

### 压缩(Compression)

如果生产者和消费者都是同一片上系统(SoC)的硬件组件，则其可以写和读通用的专有压缩数据格式，并动态地解压缩数据(例如，在处理像素数据之前使用芯片内的内存，通常是 SRAM)。 

### 内存连续性(Memory Contiguity)

一些较老的图像硬件模块（相机、显示器等）没有MMU或不支持分散-聚集(scatter-gather)DMA。在这种情况下，设备DMA使用指向一段物理地址连续的内存来编程。这不会影响内存布局，但肯定是gralloc在分配内存时需要注意的特定于平台的约束。 

## 缓冲区所有权管理(Buffer Ownership Management)

内存是一个共享资源。它可以在图形硬件模块和 CPU 之间共享，也可以在两个图形模块之间共享。如果 CPU 正在向图形缓冲区渲染，我们必须确保显示控制器在 CPU 开始读取缓冲存储器之前等待 CPU 完成写入。这是使用系统级同步完成的。但是这种同步不足以确保显示控制器将访问存储器的一致视图。在上面的示例中，CPU 写入的缓冲区的最终更新可能尚未从缓存刷新到系统内存。如果发生这种情况，显示器可能会显示图形缓冲区的错误视图。因此，我们需要某种低级的原子同步机制来显式地管理内存缓冲区所有权的转移，从而验证内存“所有者”是否看到了内存的一致视图。 

对缓冲存储器（不论对于硬件还是软件，不论读还是写）的访问由 Buffer 的用户显式管理（这可以同步或异步完成）。这是通过锁定和解锁缓冲存储器来完成的。可以有多个线程同时具有读锁，但只有一个线程可以持有写锁。关于同步机制，见后面的章节介绍。

### 缓存一致性(Cache Coherence)

如果软件需要访问图形缓冲区，那么 CPU 的读取和/或写入，需要访问正确的数据。保持缓存一致性是 Buffer 的职责之一。不必要的刷新缓存，或者在一些 SoC 上启用总线侦听，以保持跨图形硬件和 CPU 的内存视图的一致性，这些行为会浪费电力，并且可能增加延迟。因此，Buffer 也需要采用特定于平台的同步机制。见后面章节的介绍。

### 在内存中锁定页面(Locking Pages in RAM)

在 CPU 和图形硬件之间共享内存的另一个方面是确保在硬件使用内存页时，不会将内存页刷新到交换文件。目前在 Android 设备上的 Linux 没有使能交换文件的配置，但使能该配置确实是可行的。所以，lock() 函数应该在内存中锁定内存页。 

一个相关的问题是页面重新映射，当分配给一个物理页面的虚拟页面被动态地重新分配到另一个物理页面（页面迁移）时发生。内核可能选择这样做的一个原因是通过重新配置物理内存分配来防止碎片化。从 CPU 的角度来看，只要新的物理页面包含正确的内容，这就是好了。但从一个图形硬件模块的角度来看，这是它们脚下拖动地毯。所以，与硬件共享的页面应该设计为不可移动的。

# Buffer 基于生命周期的管理

## Buffer 有限状态机

在 Android 文档里，谈到过 Buffer 有限状态机：
![Buffer 有限状态机](https://source.android.com/devices/graphics/images/bufferqueue.png)

![](https://img-blog.csdn.net/20140930173508266?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvamluemh1b2p1bg==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

但是，这些都是以 BufferQueue 的角度看待 Buffer 的状态，既不全面，也不本质。

实际上，对于 Buffer 的用户，CPU 或 GPU，只需要 lock() / unlock() 方法就足够了。因此，Buffer 最简单的有限状态机如下：
![Buffer - native](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/Android%20Native%20Window%20Buffer%20Statemachine%20Diagram%20-%20native.svg)

这种情况多用于在程序内部申请实现了 ANativeWindowBuffer 接口的 Buffer 类，并将其生成为 EGLImage，然后绑定到 GLES Texture，最后，使用 GLES 的函数绘图，结果就保存在 Buffer 上面了。在这个过程中，会有两重的 lock() / unlock() 操作。

如果使用实现了 ANativeWindow 接口的 Window 类，则暗示了背后有一个 BufferQueue，而该类则做为 BufferQueue 的生产端。所以 ANativeWindow 接口的最重要的方法就是 dequeueBuffer() / queueBuffer()。在这种情况下 Buffer 的有限状态机如下：
![Buffer - Producer](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/Android%20Native%20Window%20Buffer%20Statemachine%20Diagram%20-%20Producer.svg)

需要注意的是，当该 Buffer 在 BufferQueue 里重新入队以后，Buffer 为 Queued 状态，BufferQueue 会通知消费端来取件。

因此相对应的，在 BufferQueue 的消费端，Buffer 的有限状态机如下：
![Buffer - Consumer](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/Android%20Native%20Window%20Buffer%20Statemachine%20Diagram%20-%20Consumer.svg)

在这个跨进程的流程里，实现了 zero-copy 功能，不论是 BufferQueue 还是消费者(SurfaceFlinger)，都只有最小信息量通过 OS 传输。

将这两个 Buffer 的有限状态机放一起观察，将会发现两者的异同：
![Buffer - Producer-Consumer](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/Android%20Native%20Window%20Buffer%20Statemachine%20Diagram%20-%20Producer-Consumer.svg)

而前面所说的 Dequeued / Queued / Acquired / Released 这4种状态，是指 Buffer 在 BufferQueue 里的状态。
![Buffer Queue State](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/pattern-design/03-bufferqueue-03.svg)

回头看直接使用 ANativeWindowBuffer 和通过 ANativeWindow 使用 ANativeWindowBuffer 的不同。最大的不同在于直接使用 ANativeWindowBuffer，绘制在 Buffer 的内容是没有自动出口的，不会自动渲染到屏幕上的。要想该 Buffer 里的内容能输出出来，则需要多做一些工作。

对于 GPU，则是把 GL Texture 里的内容贴到 EGL Surface上。而这 EGL Surface，其实就是一个 ANativeWindow 被绑定到 EGL 里生成的对象，从 GL Texture 贴来的内容，就被渲染到 BufferQueue 管理的 Buffer 上面。接着用户通过调用 eglSwapBuffers() 函数，底层就会调用 ANativeWindow::queueBuffer()，于是绘制内容就被发送出去了。底层接着再调用 ANativeWindow::dequeueBuffer()，于是上层用户又有新的 Buffer 可以贴图了。

对于 CPU，要想取出 GL Texture 里的内容，则要麻烦一些，因为在 GL Texture 里的 Buffer 是双重锁定，所以需要 删除 GL Texture 和删除 EGLImage 这两次解锁。然后 CPU 层面就可以使用 lock() 方法获取 Buffer 的指针，然后就可以读/写 Buffer 上的内容了。操作完成以后，记得用 unlock() 方法解锁。

## 从实现看假设

因为 Android 文档里没有谈到 ANativeWindowBuffer / ANativeWindow 的约定，所以我们只能从 Android Framework 现有的实现入手，反推其中的假设。

在 Android Framework 里，是用 GraphicBuffer 类实现了 ANativeWindowBuffer 接口(interface)，用 Surface 类实现了 ANativeWindow 接口(interface)。Surface 类是 Producer-Consumer 设计模式中生产者一端。

ANativeWindow 接口周期性使用的有2个方法：
* dequeueBuffer() 缓冲区出队。
* queueBuffer() 缓冲区入队。

这其实就是表明 ANativeWindow 接口背后是一个 BufferQueue。那对于其中的"Queue"，会有一些重要假设：
* 这个队列是一个 FIFO 队列。里面的 Buffer 要按序循环使用。这是一个很重要的约定。这意味着：
  - 从这个队列里取出的 Buffer 要按照取出时的顺序放回去。
  - 一般是 dequeueBuffer() / queueBuffer() 调用成对出现。
  - 但也可以连续取出多个 Buffer，使用完后，在入队时要确保按照取出时的顺序放回去。这多用于 Camera / Video 应用。
* 这个队列里 Buffer 的个数允许调整。
  - 对于 Surface 类，一般是3个 Buffer。
  - 但也可以调整得更多个，如在 Camera / Video 应用中，以空间换时间。

在 Android 的实现里，BufferQueue 两端的接口是 IGraphicBufferProducer / IGraphicBufferConsumer。Surface 类就是通过 IGraphicBufferProducer 接口(interface)与 BufferQueue 类进行跨进程/线程打交道。

IGraphicBufferConsumer 是 Producer-Consumer 设计模式中消费者一端的接口(interface)。该接口周期性使用的有2个方法：
* acquireBuffer() 帧出队。
* releaseBuffer() 帧入队。

两端名字的不同，是设计者想表明：
* IGraphicBufferProducer 一端，操作的是空闲缓冲区(Free Buffer)。IGraphicBufferConsumer 一端，操作的是带内容(Content)的帧(Frame)。
* IGraphicBufferProducer 一端，可以连续取出多个 Buffer，但是要确保按照取出的顺序放回去。IGraphicBufferConsumer 一端，按照生成端先入先出的顺序，一次只取一个 Frame。

## 同步栅栏(Fence)的使用

在后面的[同步栅栏(Fence)](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E5%BA%95%E5%B1%82%E6%8E%A5%E5%8F%A3%E4%B8%8E%E7%BA%A6%E5%AE%9A#%E5%90%8C%E6%AD%A5%E6%A0%85%E6%A0%8Ffence)章节里详细介绍了 Fence 的概念和由来。BufferQueue，既是使用 Buffer 的通道，也是使用同步栅栏(Fence)的通道。在 BufferQueue 两端周期性使用的4个方法：
* dequeueBuffer() 缓冲区出队。
* queueBuffer() 缓冲区入队。
* acquireBuffer() 帧出队。
* releaseBuffer() 帧入队。

4个都带有同步栅栏(Fence)参数。根据参数的进出方向不同，对应到[Hardware Composer 集成](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E5%BA%95%E5%B1%82%E6%8E%A5%E5%8F%A3%E4%B8%8E%E7%BA%A6%E5%AE%9A#hardware-composer-%E9%9B%86%E6%88%90)一节里介绍的 HWC 使用的3个同步栅栏(Fence)中的2个：获取栅栏(Acquire fence)和释放栅栏(Release fence)。

根据参数的进出方向：
* dequeueBuffer() 缓冲区出队。空闲缓冲区带着的是消费者 HWC 传递过来的释放栅栏(Release fence)。生产者需要等待 Release fence 发信号，才代表着消费者获取内容完毕，该缓冲区可以交给生产者使用。
* queueBuffer() 缓冲区入队。生产者生成获取栅栏(Acquire fence)，代表着虽然缓冲区里的内容还在由 GPU 渲染，但生产端的 CPU 已经无事可做，所以提前提交给消费端 CPU 了。
* acquireBuffer() 帧出队。有内容的帧带着的是生产者传递过来的获取栅栏(Acquire fence)。消费者 HWC 需要等待 Acquire fence 发信号，才代表着生产者生成内容完毕，该帧可以交给消费者使用。
* releaseBuffer() 帧入队。消费者 HWC 生成释放栅栏(Release fence)，代表着虽然缓冲区里的内容还在等待读取，但消费端的 CPU 已经无事可做，所以提前交还给生产端 CPU 了。

## 与 EGL / OpenGLES 的关系

### EGL / OpenGLES 的 Android 接口

OpenGL ES (GLES) 定义了用于与 EGL 结合使用的图形渲染 API。EGI 是一个规定如何通过操作系统创建和访问窗口的库（要绘制纹理多边形，请使用 GLES 调用；要将渲染放到屏幕上，请使用 EGL 调用）。 

OpenGL ES 定义了一个渲染图形的 API，但没有定义窗口系统。为了让 GLES 能够适合各种平台，GLES 将与知道如何通过操作系统创建和访问窗口的库结合使用。用于 Android 的库称为 EGL。如果要绘制纹理多边形，应使用 GLES 调用；如果要在屏幕上进行渲染，应使用 EGL 调用。 

在使用 GLES 进行任何操作之前，需要创建一个 GL 上下文。在 EGL 中，这意味着要创建一个 EGLContext 和一个 EGLSurface。GLES 操作适用于当前上下文，该上下文通过线程局部存储访问，而不是作为参数进行传递。这意味着必须注意渲染代码在哪个线程上执行，以及该线程上的当前上下文。 

### EGLSurface 

EGLSurface 可以是由 EGL 分配的离屏缓冲区（称为"pbuffer"），或由操作系统分配的窗口。EGL 窗口 Surface 通过 eglCreateWindowSurface() 调用被创建。该调用将“窗口对象”作为参数，在 Android 上，该对象可以是 SurfaceView、SurfaceTexture、SurfaceHolder 或 Surface，所有这些对象下面都有一个 BufferQueue。当进行此调用时，EGL 将创建一个新的 EGLSurface 对象，并将其连接到窗口对象的 BufferQueue 的生产方接口。此后，渲染到该 EGLSurface 会导致一个缓冲区离开队列、进行渲染，然后排队等待消耗方使用。（术语“窗口”表示预期用途，但请注意，输出内容不一定会显示在显示屏上。） 

EGL 不提供锁定/解锁调用，而是由用户发出绘制命令，然后调用 eglSwapBuffers() 来提交当前帧。方法名称来自传统的前后缓冲区交换，但实际实现可能会有很大的不同。 

一个 Surface 一次只能与一个 EGLSurface 关联（你只能将一个生产方连接到一个 BufferQueue），但是如果您销毁该 EGLSurface，它将与该 BufferQueue 断开连接，并允许其他内容连接到该 BufferQueue。 

通过更改“当前” EGLSurface，指定线程可在多个 EGLSurface 之间进行切换。一个 EGLSurface 一次只能在一个线程上处于当前状态。 

要从原生代码创建 EGL 窗口 Surface，可将 EGLNativeWindowType 的实例传递到 eglCreateWindowSurface()。EGLNativeWindowType 是 ANativeWindow 的同义词，你可以自由地在它们之间转换。

下面是代码示例：
```C++
    Surface* mSurface;
    SurfaceComposerClient* mComposerClient;
    SurfaceControl* mSurfaceControl;

    mComposerClient = new SurfaceComposerClient;

    mSurfaceControl = mComposerClient->createSurface(
                String8("Test Surface"), width, height, PIXEL_FORMAT_RGBA_8888, 0);

    mSurface = mSurfaceControl->getSurface();

    ANativeWindow* anw = static_cast<ANativeWindow*>(mSurface);

    EGLSurface mEglSurface;
    mEglSurface = eglCreateWindowSurface(mEglDisplay, mEglConfig, (EGLNativeWindowType)anw, NULL);
```

最终，在调用 eglSwapBuffers() 时，EGL 模块会使用 ANativeWindow 对象的 queueBuffer() / dequeueBuffer() 方法来交换 Buffer，提交数据。GLES 模块会使用 ANativeWindowBuffer 对象的 lock() / unlock() 方法来锁定和解锁当前 Buffer。

### EGLImage

EGLImage 是一块可以由 GPU 直接渲染的缓冲区，可以附着到一个 Texture 或 FBO ID 上，然后由 GLES 将绘图结果渲染到下面绑定着的一个 ANativeWindowBuffer 中。所以，生成 EGLImage 需要的是一个 ANatvieWindowBuffer 对象。

下面是代码示例：
```C++
// .......
GraphicBuffer* buffer = new GraphicBuffer(width, height, 
                                          PIXEL_FORMAT_RGBA_8888,
                                          GraphicBuffer::USAGE_SW_WRITE_OFTEN |
                                          GraphicBuffer::USAGE_HW_TEXTURE);

unsigned char* bits = NULL;
buffer->lock(GraphicBuffer::USAGE_SW_WRITE_OFTEN, (void**)&bits);
// Write bitmap data into 'bits' here
buffer->unlock();

// Create the EGLImageKHR from the native buffer
EGLint eglImgAttrs[] = { EGL_IMAGE_PRESERVED_KHR, EGL_TRUE, EGL_NONE, EGL_NONE };
EGLImageKHR img = eglCreateImageKHR(eglGetDisplay(EGL_DEFAULT_DISPLAY), EGL_NO_CONTEXT,
                                    EGL_NATIVE_BUFFER_ANDROID,
                                    (EGLClientBuffer)buffer->getNativeBuffer(),
                                    eglImgAttrs);

// Create GL texture, bind to GL_TEXTURE_2D, etc.

// Attach the EGLImage to whatever texture is bound to GL_TEXTURE_2D
glEGLImageTargetTexture2DOES(GL_TEXTURE_2D, img);
```

最终，GLES 模块会调用 ANativeWindowBuffer 对象里的 lock() / unlock() 方法去使用该 Buffer。

### 接口(interface)实现的问题

因为 Android 图形系统采用硬件加速，所以 EGL / GLES 模块是 ANativeWindowBuffer 接口和 ANativeWindow 接口最主要的使用者。

因为 EGL / GLES 的函数都是 C 语言接口，参数也是 C 语言的结构体指针，所以可以基本假定这两个模块都是用 C 语言实现。所以如果用 C++ 语言实现 ANativeWindowBuffer 接口和 ANativeWindow 接口，就要考虑跨越 C/C++ 语言环境的问题。

在 Surface 类就设计了三个层次：
* ANativeWindow 接口是一个 C 语言结构体，里面的成员是函数指针。也就是用 C 语言定义了一个接口(interface)。Surface 类中包含了这个结构体，也就是 Surface 类是 ANativeWindow 接口的一个实现。
* Surface 类针对是 ANativeWindow 接口里的方法，定义了一批静态方法。类里的静态方法，参数个数和 C 语言定义的一样，C++编译器不会在参数表前添加本身的对象指针"this"。Surface 类在初始化时，将这批静态方法的函数地址赋给 ANativeWindow 接口里的函数指针。也就是 Surface 类实现了 ANativeWindow 接口，在 C 语言环境里调用也不会出现问题。在这批静态方法里，就是将传入的结构指针传换成为类指针，接着调用 Surface 类里该功能的具体实现。
* Surface 类针对是 ANativeWindow 接口里的方法，定义了一批普通的类方法。在这些方法里，对 ANativeWindow 接口的功能做了具体的实现。上面这批静态方法就是转换和调用到这批普通的类方法里。

经过这样三个层次的设计，ANativeWindow 接口就可以跨越 C/C++ 语言环境被调用到了。GraphicBuffer 类也是用相似的方法实现 ANativeWindowBuffer 接口。

### 限制问题

在绘图或合成时，当我们有内容要向一个 gralloc buffer 绘制，我们必须用它创建一个 EGLImage，并创建一个 GL 纹理对象包装这个 EGLImage。 

我们没有的好方法从一个 GL 纹理中取消附着 gralloc buffer。一种方法是用另外一个新的 gralloc buffer 去附着这个 EGLImage，从而释放出旧的 gralloc buffer。 

另一种方法是只销毁 GL 纹理对象（然后每次重新创建它）。但这会有性能问题。

这是 GLES 函数接口的限制。如果我们想要在程序里使用多个 OpenGL 纹理，而每个纹理附着的 Buffer 想使用 Producer-Consumer 模式进行多进程/线程并发处理时，这会是一个问题。相比之下，SurfaceFlinger 并不需要担心这个，因为它仅使用一个 OpenGL 纹理，这样，当它为了它的合成绑定一个新的 GraphicBuffer 时，就会自动解除前一个 GraphicBuffer 的绑定！ 

这在实现新的 Buffer Queue 时会有影响。FireFox OS 在复用 Android HAL 代码时，在这里就碰到了问题。因为 FireFox Engine 是并发使用多个 OpenGL 纹理。使用时，只能用一个新的 gralloc buffer 顶出旧的 gralloc buffer，而旧的 gralloc buffer 不能主动释放。这样，生产者有一段时间可能会因为没有 Buffer 可用而陷入等待。

# HWComposer 的接口与约定

## 背景知识

从前面的文章我们了解到，Android 中的图形服务器(SurfaceFlinger)的最主要功能就是合成窗口内容，并将其送到显示设备上进行显示。窗口(Window)在 Android 里的专有对象就是表面(Surface)。SurfaceFlinger 实际上是使用 OpenGL(GPU) 来合成不同的屏幕和表面(Surface)。

在最初的描述和设计中，硬件合成器(Hardware Composer / HWC)是一个 SurfaceFlinger 中的插件小模块，它帮助将一些表面合成的负载转移到专门的显示硬件上。通常，这只是一个2D GPU 或 2D 硬件合成器(2D Hardware Composer)。但有些硬件方案在图形部分也有特殊的“覆盖层平面(Overlay planes)”可以使用。这在几个方面减轻了 GPU 负载，潜在地提高了性能。

因此可以认为，Android 硬件合成器(Hardware Composer / HWC)是一个抽象的 2D 合成器的软件库。它可以将 GPU 负责的一部分屏幕和表面(Surface)合成转移到它这里来，以便减轻 GPU 的负荷。基于 HWC HAL，芯片厂商可以实现他们专有的 2D 合成器的软件库，其中集成了芯片平台的 2D 硬件合成器。

如今，硬件合成器(Hardware Composer / HWC)对象已经是整个显示子系统的硬件抽象实现，是所有 Android 合成操作的核心，并且接管了显示设备的管理。SurfaceFlinger 可以将某些合成工作委托给 Hardware Composer 对象，以分担 GPU 上的工作量。SurfaceFlinger 只是充当另一个 OpenGL ES 客户端。有时，在 SurfaceFlinger 将一个或两个缓冲区合成到第三个缓冲区中的过程中，它会使用 OpenGL ES。 

Hardware Composer 对象则进行另一半的工作。首先是和 SurfaceFlinger 协商确定使用可用硬件合成缓冲区的最有效方法：
* Overlay planes
* GPU composition
* Blit / 2D engine

接着，SurfaceFlinger 和 HWC 各自用最有效方法完成合成，将最终合成帧(Frame)送到显示设备上。这样的工作模式使得合成的功耗比通过 GPU 执行所有计算更低。

另外，Hardware Composer 对象必须支持事件，其中之一是 VSYNC 事件，另一个是支持即插即用 HDMI 的热插拔事件。 

![Hardware Composer Device](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/hwc%20composer%20device%20Class%20Diagram.svg)

在Android 6.0 时，还是 HWComposer 1.1 的接口。这个版本在性能上，在同步约定上还有不完善的地方。在 Android 7.0以后，将使用更新的 HWComposer 2.0。其中接口约定上最大的升级就是栅栏(Fence)从推测性的变为非推测性的。一些简单的讨论见下面。更多的信息参见文档[[Implementing the Hardware Composer HAL](https://source.android.com/devices/graphics/implement-hwc)]和[[Hardware Composer 2.0](https://blog.linuxplumbersconf.org/2016/ocw//system/presentations/4185/original/LPC%20HWC%202.0%20&%20drm_hwcomposer%20.pdf)]。

## 数据结构与概念

HWC 的设计也是围绕着用 C 语言结构定义的两个接口(interface)展开：
* hwc_composer_device_1 代表着 HWC 的硬件抽象。继承自 hw_device_t 接口，由 HAL 底层模块实现。
* hwc_procs 调用 HWC 接口的调用者必须实现并向 HWC 传入这个接口，代表着调用者必须监听并处理 HWC 上报的3个事件：
  - invalidate
  - vsync
  - hotplug

![HWC device](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/hwc%20composer%20device%20Class%20Diagram.svg)

hwc_composer_device_1 接口(interface)周期性调用的是2个方法：
* (*prepare)() 调用者与 HWC 协商，准备调用 HWC。
  - 调用者在每个层(layer)的参数"hwc_layer_t::compositionType"里要求 HWC 采用 GPU 或 2D engine 处理该层。
  - HWC 在返回参数里提示调用者，因为资源的限制，有些层由调用者采用 GPU 处理，有些层由 HWC 采用 2D engine 处理。
* (*set)() 执行合成操作。
  - 调用者在调用 (*set)() 前，先将需要采用 GPU 处理的层都用 GLES 函数执行合成操作。Framebuffer 上就会有带各种空洞的内容。
  - HWC 在 (*set)() 里，采用 2D engine 对剩下的层都执行合成操作。实际上就是用剩下的层的内容填补了 Framebuffer 上的空洞。
  - 最后由 (*set)() 将 Framebuffer 送到显示设备上显示。

![graphics_pipeline](https://source.android.com/devices/graphics/images/graphics_pipeline.png)

之所以会有这样的两段操作，是因为：
* GPU 是通用型的，可以实现各种颜色格式的各种合成算法。而 2D engine 能实现的算法是有限的，通道资源是有限的。
* 因为厂商实现的不同，有些类型的合成操作，采用 GPU 或 2D engine 处理更快更省电。

上面2个方法的参数，就它们可以同时向给多个显示设备输送内容。在 Android 6.0 里，可以有3种类型的显示设备：
* 主显示设备(LCD)
* 扩展显示设备(热插拔的 HDMI)
* 虚拟显示设备(抓屏或无线屏显)

在 Android 6.0 里，必须存在一个主显示设备，否则系统在初始化时会崩溃。在手机设备里，这大多是 LCD 设备。在 PC 机里，则是 HDMI 设备。所以，在 Android for PC 的版本里，在 Android 启动过程中，必须插入 HDMI 设备，让 Android 图形系统初始化完成。后面才可以热插拔 HDMI 设备。

所以上面2个方法的参数，同时可以处理 N 个(N >= 2)显示设备。数组的个数要 N >= 2，如果不存在扩展显示设备，也需要该数组元素，只是里面的成员都清零。

由上面2个方法的参数可知，代表显示设备的数据结构就是 hwc_display_contents_1。该结构包含了本次合成操作中要处理的层(layer)，由数据结构 hwc_layer_1 代表。每个层都有一个 Frame，对应的就是客户端里的窗口(ANativeWindow)里某个瞬间的内容。每个显示设备要处理的层列表可以不一样。典型的就是用扩展或虚拟显示设备看视频，在手机屏幕上显示的是操作界面，在大屏幕上显示的是视频内容。

层结构 hwc_layer_t 里的参数影响着合成操作：
* hwc_layer_t::compositionType 经过协商和最后执行的层的合成类型。
  - HWC_FRAMEBUFFER 该层由调用者采用 GPU 绘制到显示内存(Framebuffer)上。
  - HWC_OVERLAY 该层由 HWC 采用 2D engine 处理合成。
  - HWC_BACKGROUND 该层是背景层，刷上单一的背景颜色。系统里只有一个背景层。
  - HWC_FRAMEBUFFER_TARGET 该层保存着 HWC_FRAMEBUFFER 层合成的结果。实际上就是显示内存(Framebuffer)。申请该 Buffer 时需要增加参数"GRALLOC_USAGE_HW_FB"。
  - HWC_SIDEBAND 该层的内容由边带缓冲数据流填充。
  - HWC_CURSOR_OVERLAY 该层是光标层，由 HWC 处理。HWC 通过 setCursorPositionAsync() 方法异步地更新光标位置。
* hwc_layer_t::hints 底层 HWC 给调用者的提示。
  - HWC_HINT_TRIPLE_BUFFER 提示该层的窗口需要三缓冲。
  - HWC_HINT_CLEAR_FB 提示调用者将该显示内存(Framebuffer)刷上透明的颜色（清零）。调用者必须处理这个标志。
* hwc_layer_t::flags 调用者给底层 HWC 的标志。
  - HWC_SKIP_LAYER 底层 HWC 跳过这层不处理。尽管该层设置了 HWC_OVERLAY 类型也是如此。
  - HWC_IS_CURSOR_LAYER 该层是光标层。底层 HWC 最后按照 HWC_CURSOR_OVERLAY 类型处理。

上述的参数和协商结果很容易让人迷惑。所以有必要列表说明。

在调用 (*prepare)() 时，调用者给底层 HWC 的方向，2个参数：
* hwc_layer_t::compositionType
  - HWC_BACKGROUND 当底层 HWC 不能处理该类型时，会把它更改为 HWC_FRAMEBUFFER 类型，提示调用者处理该层。
  - HWC_FRAMEBUFFER_TARGET
    + 告诉底层 HWC，该层为显示内存(Framebuffer)。底层 HWC 需要做特殊处理。
    + 如果底层 HWC 有能力和资源，可以把其它层都改为 HWC_OVERLAY 或 HWC_BACKGROUND。这样调用者就不需要采用 GPU 处理合成操作。在调用 (*set)() 操作时，底层 HWC 也会忽略该层。
    + 实际上该层就是合成结果的目标层。
  - HWC_FRAMEBUFFER 该层由调用者采用 GPU 处理。当调用者设置该类型时，同时会设置层表的标志为 HWC_GEOMETRY_CHANGED。这是层的合成类型的缺省参数。当底层 HWC 能处理该层时，更改类型为 HWC_OVERLAY。
  - HWC_SIDEBAND 当底层 HWC 不能处理该类型时，会把它更改为 HWC_FRAMEBUFFER 类型，提示调用者处理该层。
* hwc_layer_t::flags

在调用 (*prepare)() 后，底层 HWC 给调用者的方向，2个参数：
* hwc_layer_t::compositionType
  - HWC_FRAMEBUFFER 当底层 HWC 不能处理 HWC_BACKGROUND 或 HWC_SIDEBAND 类型时，更改为 HWC_FRAMEBUFFER，提示调用者处理该层。
  - HWC_OVERLAY 当底层 HWC 能处理该层时，更改类型为 HWC_OVERLAY。并且它的合成用的一定不是 GPU。
  - HWC_CURSOR_OVERLAY 当调用者设置 hwc_layer_t::flags 为 HWC_IS_CURSOR_LAYER 时，当底层 HWC 能处理该层时，更改为 HWC_CURSOR_OVERLAY 类型，否则更改为 HWC_FRAMEBUFFER 类型。
* hwc_layer_t::hints

相应的，设备也有一个标志参数 hwc_display_contents_1_t::flags
* HWC_GEOMETRY_CHANGED 调用者指示底层 HWC，虽然层列表里，层的 buffer handle 有可能没变化，但 buffer 的内容一定有变化。
  - 在调用 (*prepare)() 前，调用者将设备标志设置为 HWC_GEOMETRY_CHANGED，同时将每个应用窗口的层设置为缺省值 HWC_FRAMEBUFFER。应用有特殊要求的，更改为其它类型。
  - 底层 HWC 将自己能处理的层都更改为 HWC_OVERLAY 或 HWC_CURSOR_OVERLAY，不能处理的更改为 HWC_FRAMEBUFFER。
  - 在调用 (*set)() 后，调用者从设备标志去掉 HWC_GEOMETRY_CHANGED。
  - 如果不设置该标志，在前后两次调用 (*prepare)() 时，底层 HWC 可以做优化，如果层列表里，层的 buffer handle 没有变化，可以认为 buffer 的内容没有变化。

crop 图

## 显示路径

在每个显示设备的层列表里：
* 在以 z-order 排序的应用窗口的层列表里，最下面一定要增加一个 HWC_FRAMEBUFFER_TARGET 层。
  - HWC_FRAMEBUFFER_TARGET 层，在申请时要增加参数"GRALLOC_USAGE_HW_FB"。
  - 往该层写入内容将会显示到显示设备上。
* 如果底层 HWC 底层不能处理的层，将由调用者采用 GPU 合成到 HWC_FRAMEBUFFER_TARGET 层上。
  - GLES 需要一个 EGLSurface，所以该层一定属于一种 Surface，背后有一个 BufferQueue。
  - 这种特殊的 FramebufferSurface 和普通的 Surface 最大的不同在于：
    + 普通的 Surface 可以更改几何尺寸和颜色格式。而 FramebufferSurface 初始化完以后就不可更改。因为显示设备的分辨率和颜色格式不容易更改，而且 Android 目前还没有支持动态分辨率。
    + 普通的 Surface 可以改变 BufferQueue 的大小，缺省是3个 Buffer。而 FramebufferSurface 不可改变 BufferQueue 的大小，缺省是2个 Buffer。
* 底层 HWC 底层能处理的 HWC_OVERLAY 层，可以假定其合成结果也存放到 HWC_FRAMEBUFFER_TARGET 层上。
* 所以，合成次序是先用 GPU 合成再用 2D engine 合成。最后由 (*set)() 将 HWC_FRAMEBUFFER_TARGET 层送到显示设备上显示。
* 所以，不论是 GLES 路径还是 2D engine 路径，最终的合成结果都会来到 HWC_FRAMEBUFFER_TARGET 层上。所谓的退出栅栏(Retire fence)信号，就是该 HWC_FRAMEBUFFER_TARGET 层显示到屏幕上时，底层 HWC 发出的信号。

## 同步栅栏(Fence)的应用

合成服务器是内容汇总的地方，所以也是同步栅栏(Fence)集中处理的地方。
* 在读取每层的内容前，合成服务器或 HWC 做为消费者，都会等待生产者的获取栅栏(Acquire fence)信号。
* 为了并发性，合成服务器会尽快地给生产者释放 Buffer，并且附带一个释放栅栏(Release fence)。生产者必须等待该信号，表明合成服务器或 HWC 已经读取内容完毕，生产者才可以生成新的内容。
* 当合成操作真正执行完毕，底层 HWC 会发出退出栅栏(Retire fence)信号。该信号可以校验 SW VSYNC。

关于[同步栅栏(Fence)](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/wiki/Android%E7%9A%84%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F%E7%9A%84%E5%BA%95%E5%B1%82%E6%8E%A5%E5%8F%A3%E4%B8%8E%E7%BA%A6%E5%AE%9A#%E5%90%8C%E6%AD%A5%E6%A0%85%E6%A0%8Ffence)的详细讨论见下面的章节。

# Framebuffer Device 的接口与约定

Framebuffer Device 可以被认为是 HWComposer 1.0。新的 HWComposer 1.1 接口已经替代 Framebuffer Device 接口。在 Android 代码里，虽然为兼容性还保留着相关代码，但在运行时基本都不会用到。因此，对于 Framebuffer Device，只需要知道有这么一个东西就好。关注点应该在 HWComposer 1.1 / 2.0 上面。

![Framebuffer Device](https://github.com/shuyong/Design-Of-Android-6.0-Graphic-System/blob/master/image/hal-design/Framebuffer%20Device%20Class%20Diagram.svg)

# VSYNC 信号的接口与约定

对于 VSYNC 信号，在文档[[VSync信号](http://windrunnerlihuan.com/2017/05/21/VSync%E4%BF%A1%E5%8F%B7/)]中有详细的介绍。其实，现在的硬件抽象已经封装得很高级了，在 Linux OS 层面看到的 VSYNC 信号，已经不是当初 VSYNC 信号的含义了，但术语被保留了下来。一个明显的例子就是 VSYNC 信号到达的时候，软件标注为"case INVALIDATE:"，其实可以理解为显示器向大家广播：屏幕上的内容已经无效了，你们赶快送新内容过来吧:hamburger:。因此，做为 Android 软件的开发人员，只需要记住，见到了 VSYNC 信号，这就表明抽象的显示屏可以用了，于是各路人马齐欢腾:fist:。

实现 VSYNC 的目标很简单：VSYNC 可将某些事件同步到显示设备的刷新周期。应用总是在 VSYNC 边界上开始绘制，而 SurfaceFlinger 总是在 VSYNC 边界上进行合成。这样可以消除卡顿，并提升图形的视觉表现。 

VSYNC 的接口很简单，它归属于显示设备，因此在 Hardware Composer (HWC) 接口中提供。在 HWC 接口(interface)中，VSYNC 接口就是一个函数指针，用于指示要为 VSYNC 实现的函数：
```
int (waitForVsync*) (int64_t *timestamp) 
```

LCD 显示器一般的刷新率为 60HZ，也就是大约 16.67ms 产生硬件 VSYNC 信号。而这个 VSYNC 接口关注点在于可供软件预测的时间戳。在发生 VSYNC 并返回实际 VSYNC 的时间戳之前，这个函数会处于阻塞状态。每次发生 VSYNC 时，都必须发送一条消息。客户端会以指定的间隔收到 VSYNC 时间戳，或者以 "1" 为间隔连续收到 VSYNC 时间戳。你必须实现最大延迟时间为 1 毫秒（建议 0.5 毫秒或更短）的 VSYNC，因此返回的时间戳必须非常准确。

因为打开硬件 VSYNC 信号时，对手机的功耗会有影响。所以一个开发经验就是，只在必要的时候打开硬件 VSYNC 信号，采样并建立模型，预测硬件 VSYNC 信号发生的时间点，然后关闭硬件 VSYNC 信号，只使用软件 VSYNC 信号。这样对于降低手机功耗有好处。

# 同步栅栏(Fence)

在 Android 图形系统里，是一个多进程多线程并发的模型。在 VSYNC 的驱动下，Buffer 与 HWC 的状态和数据流动十分复杂。为了使得图形界面输出正确，而且快速和平滑，系统需要同步机制。这其中，涉及到许多概念、假设和约定。

## 问题的由来

在文档[[microconference](https://lwn.net/Articles/569704/)]里介绍了 Android 系统中的关于同步的基础设施的一些背景知识，以及为什么它会被引入，为什么对于 Android 系统它十分重要的讨论。

同步是很重要的，因为它允许在图形和媒体管道里更好地利用并行性。通常你可以认为管道作为在一个系列上摆弄缓冲区的不同设备的集合。每个步骤都要彻底完成当前任务，在它输出缓冲区到下一步骤之前。然而，在许多情况下，在每个步骤中所需要的一些开销工作，不是严格需要有要被处理的数据。所以，在缓冲区仍然在被填充的过程中，你可以尝试并行做这些开销的步骤，例如创建缓冲区给显示器。然而，这需要有一些内部锁机制，可以让一个步骤发出信号到下一个步骤，它实际上已经完成任务的时候。步骤之间的这项协议是“同步契约”。 

## 显式同步 

现在的 Android 的“同步契约”是显式同步方式。也就是，如果用户跨进程/线程使用对象，不能假设该对象是进程两端自动同步的。用户要显式地调用同步框架接口，自己确保对象在两端的同步。

显式同步是必需的，它提供了一种以同步方式获取和释放 gralloc buffer 的机制。显式同步允许图形缓冲区的生产方和消耗方在完成对缓冲区的处理时发出信号。这允许 Android 异步地将要读取或写入的缓冲区加入队列，并且确定另一个消耗方或生产方当前不需要它们。有关详细信息，请参阅[同步框架](https://source.android.com/devices/graphics/index.html#synchronization_framework)一文。 

显式同步的优点包括不同设备上的行为差异较小、对调试的支持更好，并且测试指标更完善。例如，同步框架输出可以轻松指出问题区域和根本原因，而集中于 SurfaceFlinger 的演示时间戳可以显示系统的正常流程中发生事件的时间。 

该通信是通过使用同步栅栏(Fence)来完成的。在请求用于消耗或生产的缓冲区时，必须使用同步栅栏(Fence)。同步框架由三个主要构造块组成：sync_timeline、sync_pt 和 sync_fence。在文档[[implement-vsync](https://source.android.com/devices/graphics/implement-vsync)]和[[Android Sync](https://blog.linuxplumbersconf.org/2014/ocw/system/presentations/2355/original/03%20-%20sync%20&%20dma-fence.pdf)]中，对此有详细的说明。 

同步栅栏(Fence)是 Android 图形系统的关键部分。栅栏(Fence)允许 CPU 工作与并行的 GPU 工作相互独立进行，仅在存在真正的依赖关系时才会阻塞。 

例如，当应用提交在 GPU 上生成的缓冲区时，它还将提交一个栅栏(Fence)对象；该栅栏(Fence)仅在 GPU 完成写入缓冲区的操作时才会变为有信号量状态。由于真正需要 GPU 写入完成的唯一系统部分是显示设备硬件（由 HWC HAL 抽象的硬件），因此图形通道能够通过 SurfaceFlinger 将该栅栏(Fence)与缓冲区一起传递到 HWC 设备。只有在即将显示该缓冲区之前，设备才需要实际检查栅栏(Fence)是否已经变为有信号量状态。 

## 为什么需要显式的“同步契约”？ 

Android 早期的同步契约是隐式的，并且没有很好的定义。这造成了问题。因为驱动程序编写者往往误解或着误实现同步契约，导致难以调试的问题。此外，因为契约是隐式的，并且它的实现分散在很多驱动，有些是专有的，这会让它很难修改契约以提高性能。 

为了解决这些问题，Android 的显式同步机制被实现了。在 Android >= 4.2 版本以后, 使用的是一种被标准化的栅栏(Fence)机制, 这将在所有的驱动上有统一的工作方式。同步栅栏(Fence)是一个同步的框架，允许 SurfaceFlinger 建立一个时间线，并在时间线上设置同步点。其它线程和驱动程序可以阻塞在一个同步点上，并将等待直到时间线计数器已经跨越了这一点。可以有多个时间线，通过各种驱动程序管理；同步接口允许从不同的时间线合并同步点。这就是 SufaceFlinger 和 BufferQueue 流程如何管理跨多个驱动程序和进程的同步契约。

最终，显式的“同步契约”，意味着**伴随着的对象的所有权的移交**。

## 同步集成

如何将低层级同步框架与 Android 框架的不同部分(包括驱动程序)进行集成，以及彼此间如何通信？这方面有一些集成规范和参考约定。 

### 集成规范 

用于图形的 Android HAL 接口会遵循统一的规范，因此当文件描述符通过 HAL 接口传递时，始终会传输文件描述符的所有权。这意味着： 

* 如果您从同步框架收到栅栏文件描述符，就必须将其关闭。 

* 如果您将栅栏文件描述符返回到同步框架，框架将关闭它。 

* 要继续使用栅栏文件描述符，您必须复制该描述符。 

每当栅栏通过 BufferQueue（例如某个窗口将栅栏传递到 BufferQueue，指明其新内容何时准备就绪）时，该栅栏对象将被重命名。由于Android内核栅栏支持允许栅栏使用字符串作为名称，因此同步框架使用正在排队的窗口名称和缓冲区索引来命名栅栏（例如 SurfaceView:0）。这有助于进行调试来找出死锁的来源，因为名称会显示在 /d/sync 的输出和错误报告中。 

### ANativeWindow 集成 

ANativeWindow 接口(interface)针对栅栏机制进行了升级，在方法 dequeueBuffer、queueBuffer 和 cancelBuffer 都具有栅栏参数。  

### OpenGL ES 集成 

OpenGL ES 同步集成依赖于两个 EGL 扩展： 

* EGL_ANDROID_native_fence_sync。提供一种在 EGLSyncKHR 对象中包装或创建原生 Android 栅栏文件描述符的方法。 

* EGL_ANDROID_wait_sync。允许 GPU 端停止而不是在 CPU 中停止，使 GPU 等待 EGLSyncKHR。这与 EGL_KHR_wait_sync 扩展基本相同（有关详细信息，请参阅相关规范）。 

这些扩展可以独立使用，并由 libgui 中的编译标记控制。要使用它们，请首先实现 EGL_ANDROID_native_fence_sync 扩展以及关联的内核支持。接下来，为驱动程序添加对栅栏的 ANativeWindow 支持，然后在 libgui 中启用支持以使用 EGL_ANDROID_native_fence_sync 扩展。 

其次，在驱动程序中启用 EGL_ANDROID_wait_sync 扩展，并单独打开它。EGL_ANDROID_native_fence_sync 扩展包含完全不同的原生栅栏 EGLSync 对象类型，因此适用于现有 EGLSync 对象类型的扩展不一定适用于 EGL_ANDROID_native_fence 对象，以避免不必要的交互。 

### Hardware Composer 集成 

Hardware Composer 可处理三种类型的同步栅栏(Fence)： 

* 获取栅栏(Acquire fence)。每层(Layer)一个，在调用 HWC::set 之前设置。当 Hardware Composer 可以读取缓冲区时，该栅栏会变为有信号状态。 

* 释放栅栏(Release fence)。每层(Layer)一个，在 HWC::set 中由驱动程序填充。当 Hardware Composer 完成对缓冲区的读取时，该栅栏会变为有信号状态，以便框架可以再次开始将该缓冲区用于特定层。 

* 退出栅栏(Retire fence)。整个图形框架就一个，每次调用 HWC::set 时由驱动程序填充。HWC::set 操作会覆盖所有的层，并且当所有层的 HWC::set 操作完成时会变成有信号状态并通知框架。当在屏幕上进行下一设置操作时，退出栅栏将变为有信号状态。 

退出栅栏(Retire fence)可用于确定每个帧在屏幕上的显示时长。这有助于识别延迟的位置和来源，例如卡顿的动画。另外，退出栅栏(Retire fence)上的时间戳代表着实际发生 HW VSYNC 信号的时间点。用此时间戳可以校验 SW VSYNC 的偏差。

这就是 Android 文档里提到关于 VSYNC 信号的软件锁相回路 (PLL)算法：
* 绘图操作和 HWC 合成都是由 VSYNC 信号驱动。
* HW VSYNC 信号太耗电，所以不常开而需要 SW VSYNC。
* SW VSYNC 和实际硬件情况总是会有偏差，需要校准。
* 退出栅栏(Retire fence)上的时间戳代表着实际发生 HW VSYNC 信号的时间点。用此时间戳可以校验 SW VSYNC 的偏差。
* 当 Fence 时间戳校准的方法发现 SW VSYNC 的模型的误差超出阈值，将启动重新同步流程。

## HWC2 中的更改 

同步栅栏紧密集成到 HWC2 中，并且按以下类别进行划分： 
* 获取栅栏(Acquire fence)会与输入缓冲区一起传递到 setLayerBuffer 和 setClientTarget 调用。这些栅栏表示正在等待写入缓冲区，并且必须在 HWC 客户端或设备尝试从关联缓冲区读取数据以执行合成之前变为有信号量状态。  

* 释放栅栏(Release fence)在调用 presentDisplay 之后使用 getReleaseFences 调用进行检索，并与将在下一次合成期间被替换的缓冲区一起传回至应用。这些栅栏表示正在等待从缓冲区读取数据，并且必须在应用尝试将新内容写入缓冲区之前变为有信号量状态。 

* 退出栅栏(Retire fence)作为对 presentDisplay 的调用的一部分返回，每帧一个，说明该帧的合成何时完成，或者何时不再需要上一帧的合成结果。对于物理显示设备，这是当前帧显示在屏幕上之时，而且还可以解释为在其之后可以再次安全写入客户端目标缓冲区（如果适用）的时间。对于虚拟显示设备，这是可以安全地从输出缓冲区读取数据的时间。 

HWC 2.0 中同步栅栏(Fence)的含义相对于以前版本的 HAL 已有很大的改变。 

在 HWC v1.x 中，释放栅栏(Release fence)和退出栅栏(Retire fence)是推测性的。在帧 N 中检索到的缓冲区的释放栅栏或显示设备的退出栅栏不会先于在帧 N + 1 中检索到的栅栏变为有信号量状态。换句话说，该栅栏的含义是“不再需要你为帧 N 提供的缓冲区内容”。这是推测性的，因为在理论上，SurfaceFlinger 在帧 N 之后的一段不确定的时间内可能无法再次运行，这将使得这些栅栏在该时间段内不会变为有信号量状态。 

在 HWC 2.0 中，释放栅栏(Release fence)和退出栅栏(Retire fence)是非推测性的。在帧 N 中检索到的释放栅栏或退出栅栏，将在相关缓冲区的内容替换帧 N - 1 中缓冲区的内容后立即变为有信号量状态，或者换句话说，该栅栏的含义是“你为帧 N 提供的缓冲区内容现在已经替代以前的内容”。这是非推测性的，因为在硬件呈现此帧的内容之后，该栅栏应该在 presentDisplay 被调用后立即变为有信号量状态。 

# 代码复用

Android OS 是一个极其成功的项目。Google 公司不但凭着高深的技术，也凭着高超的商业手段，将 Android 系统推广开来。在智能手机的世界里，Android 系统已经是占有率第一。在 Linux 世界里，Android 系统的占有率也是远远超过其它传统的 Linux 系统。在推广传统 Linux 系统时碰到的第一个拦路虎：缺少硬件平台和软件驱动的问题，在 Google 公司手里迎刃而解。以前要推广 Linux 系统，是求着厂商出板子、写驱动。而现在是厂商主动给 Android 系统出板子、写驱动。有了生态系统，什么都好说话。个中滋味，只有经历过的人才能体会。

于是有人就想着借着 Android 系统里的板子和驱动，去推广传统 Linux 系统。因为第一个拦路虎没有了，板子和驱动都是现成的，推广传统 Linux 系统的难度大大降低。不过，在这种尝试过程中，也出现了问题。

## 现有的问题

Android 系统，不知是有意无意，全部采用了有别于传统 Linux 系统的不同的技术方案。可以说，除了 Linux Kernel 相似之外，其它的地方都不同。这就形成了很高的技术壁垒，让传统 Linux 系统很难复用 Android 系统里的代码模块。

首先碰到的问题有2个：
1. C run-time library。在传统 Linux 系统里，C run-time library 是有名的 glibc。而在 Android 系统里，则是相对不出名的一个轻量级的 C 库：bionic。这就造成了一个问题，在传统 Linux 系统里的程序，既无法链接 Android 系统里的代码库，也无法直接调用代码库里的函数。让人有看着宝山却又无门而入的感觉。
2. Init scripts。在传统 Linux 系统里，虽然 init 系统有过升级，但脚本概念、程序空间的划分、进程间的通讯等等这些技术是相同的。也就是，可以更换多种 init 程序和脚本，但最后启动的图形工作环境是一样的。在最终的图形工作环境里，用户感觉不到差异。而 Android 系统的 init 程序、脚本概念、程序空间的划分、进程间的通讯等等这些技术和传统 Linux 系统都不一样。两者就没有交换的可能。

但是，难度再大也挡不住高手的挑战。这两个难题分别被人突破。于是，进一步的问题：分析 Android HAL 的接口与约定，复用 Android HAL 代码，则不但是有趣的事情，也是必要的事情。于是现在出现了两种解决方案：
1. [Mer Project](http://www.merproject.org/)
2. FireFox OS

## Mer Project

[Mer Project](http://www.merproject.org/)的解决方案是目前最成功，应用得最广的方案。除了 Mer Project 本身以外，还有这些项目在使用他们的方案：
1. [Sailfish OS](https://sailfishos.org/)
2. [Tizen OS](http://www.tizen.org/)
3. [Asteroid OS](https://asteroidos.org)
4. [webOS](http://webosose.org/)
5. 国内外各种号称能复用 Android 驱动的方案，大多也是采用了 Mer Project 的技术。

在这些项目里，Sailfish OS 是已经出产品，并且成功量产的项目。因此后面的分析，基本上就是针对他们的技术特点进行分析。

对于上述的复用的第一个问题，Mer Project 采用的是 [libhybris](https://github.com/libhybris/libhybris) 技术进行解决。

简单地说，glibc 程序之所以不能链接和调用 bionic 代码库，是因为编译系统里的 "linker & loader" 不一致造成的。这是不可调和的矛盾。但是，在 C 代码库里，有一个 "dlopen()/dlsym()" 动态装载和调用代码库的方式。能不能在 glibc 程序里动态装载 bionic 代码库呢？很遗憾，这个问题还是会回到 "linker & loader" 不一致的问题，因此造成装载失败。

但是，任何难题总会露有一线生机。用 glibc 版本的 "dlopen()" 不能装载 bionic 代码库，用 bionic 版本的呢？幸运的是，因为 bionic 相当简单，所以 bionic 版本的 "dlopen()" 也相当简单，代码在 "bionic/linker/" 目录里。于是经过一番艰苦的努力，在 glibc 程序里就可以用 bionic 版本的 "dlopen()/dlsym()" 动态装载和调用 bionic 代码库了。

这里不讨论 libhybris 技术，总之，第一个问题解决了。如果要想理解其中的奥秘，需要对 "linker & loader" 有一定的了解，还需要一点想象力，理解代码空间、符号解析、函数指针、C run-time library 的实现与参数的差异等等问题。理解 libhybris 技术还是一件蛮有趣的事情，对什么是运行程序这个问题会有更深的理解。

第二个问题也比较好解决：就是还是继续保留传统 Linux 系统里的 init 系统和脚本，使用这些脚本启动一些复用 Android HAL 所必须的 service。只要运行环境和参数给对了，这些 service 应该能正常运行。

接着，更深的问题出现了，Android HAL 的接口与约定是什么？怎么样从 Android Framework 的代码里推测出相应的知识，然后复用 Android HAL？经过各位高手的努力，这个工程也有很大的进展。

在 Mer Project 的图形系统里：
1. 直接采用 gralloc module，重新实现了 ANativeWindow / ANativeWindowBufer 接口，使得 glibc 程序可以复用 EGL / GLES 库。
2. 用 libhybris 技术重新封装了 EGL / GLES 库，使之实现了 wayland protocol。
3. 整个图形系统采用 qt5 / wayland。
4. 直接采用 HWC module，实现了 [qt5 / hwc qpa plugin](https://github.com/mer-hybris/qt5-qpa-hwcomposer-plugin)。
5. 可以说：gralloc module / HWC module / VSYNC / Fence 这些接口都复用到了，然后实现了一个和 Android 不一样的图形系统。

但是，在实践中，libhybris 技术也出现了一些问题：
1. 毕竟是采用 hack 技术，而不是正规的调用方式，bionic 代码运行时有可能会有诡异的崩溃。BUG 很难定位，定位了也很难理解，理解了也很难解决。
2. Android 每次大的升级，编译系统和代码库也会升级。libhybris 技术也许也需要随之升级。但是，bionic linker 每次的变动都是比较大的，移植到 libhybris 库里，工作量比较大。
3. 现在 libhybris 技术，也只是在高通的几个芯片方案里得到比较充分的验证。在其它平台和方案里，可靠性还有待验证。

但是，不管怎么样，在技术上，Mer Project 还是一个很成功的项目。差不多是复用 Android HAL 的唯一选择。

## FireFox OS

因为在 glibc 程序里复用 Android HAL 首先会碰到那两个问题。解决起来，不但费时费力，还会有可靠性问题。于是 FireFox OS 采用了另外的方案：就是将自己移植到 Android 的运行环境里，全部的代码都用 Android 的编译器编译一遍。这样，那两个问题就消失了，FireFox OS 也就可以直接调用 Android HAL 的接口了。

FireFox OS 之所以能这么做，是因为：
1. FireFox Browser 原本就可以运行在很多不同的差异很大的 OS 里。于是 FireFox 本身的代码可移植性就很好，交叉编译脚本也很完善。
2. 为了做到上面一点，FireFox 差不多就是自包含的系统，例如有自己的图形系统和输入系统，只需要实现一个相对薄层的移植层，就可以运行在新的环境里。也就是，FireFox 离一个独立的 OS 已经很接近了。

其实，将大型软件系统移植到 也是Android 的运行环境里，是很普遍的事情。例如大型的视频系统，Kodi / VLC / Gstreamer，都有 Android 版本。只是这些程序是想让自己成为一个合格的 Android 程序，所以是尽量调用 Android 高层的接口。而 FireFox OS 是要抛开 Android 高层，只留下 Android Framework / C++ 层以及下面的 Android HAL，然后自己做 OS。

FireFox OS 复用 Android 代码库，也有自己的特色，就是尽可能复用 Android Framework / C++ 层的接口。例如，FireFox OS 复用的是 GraphicBuffer 类来使用 ANativeWindowBuffer 接口(interface)，而不是从 gralloc module 上面重新实现。这样可以减少工作量，也有利于提高可靠性。但是，他们为了不在 FireFox OS 的 C++ 代码里引入 Android C++ namespace，也采用了 C 语言级别的 hack 方式去调用 GraphicBuffer 类的代码。该方式相当的野蛮粗暴，也影响了可移植性。

接着，他们再实现自己的 ANativeWindow 接口(interface)以及背后的 BufferQueue，这是因为他们有他们自己的图形系统和跨进程协作方式。也正是因为这点，他们也遇到了麻烦。因为他们在进程中使用了多个 Texture ID 及其绑定的 EGLImage，这样可以并发渲染图形。但是因为 GLES 没有直接从 Texture ID 中解除绑定 EGLImage 的接口，从而也影响了并发的效率。

不管怎么样，FireFox OS 也是已经出产品，并且成功量产的项目。可惜因为商业的原因，该项目已经停止开发。现在回过头来看，类似复用 GraphicBuffer 类的方式，会有很大的可移植的问题。因为 Android 每次大的升级，Android Framework 都会有较大的改动，原来的方法就消失不见了，取而代之的是重新设计的新的方法。这是因为 Android 保证的是上下两层的兼容性。对上，保证的是 JAVA 层的兼容性，因为它们面对的是现有的应用程序。对下，保证的是 Android HAL 的兼容性，因为它们面对的是厂商现有的实现。而中间的 Android Framework，功能和性能是优先的，兼容性不是优先考虑的问题。

但是不管怎么样，这种技术路线可以带来工作量小，可靠性高的好处。不过有一点值得注意，采用这种技术路线可能会带来法律问题。这个问题不在这里讨论。

# 小结

Android HAL 中和图形系统有关的，有这几方面的知识：
* 面向 Framework，用 GraphicBuffer 类实现 ANativeWindowBuffer 接口，用 Surface 类实现 ANativeWindow 接口。EGL / OpenGLES 模块是 ANativeWindowBuffer 接口和 ANativeWindow 接口最主要的使用者。
* 面向 Graphic Server，用 Composer 实现合成器设备(hwc_composer_device_1_t)接口，用 FrameBufferSurface 类管理帧缓冲(Framebuffer)设备。最重要的，硬件合成器(HWC)是整个显示子系统的硬件抽象，包括显示设备，是所有 Android 合成操作的核心。
* VSYNC 信号是 Android 图形系统运转的心跳(heartbeat)，或者说是编舞者(Choreographer)。
* 依靠底层提供的原子级的 Fence 接口，Android 图形系统采用并实现了显式同步机制。

# 参考文件
1. [Android's Graphics Buffer Management System (Part I: gralloc)](https://www.codeproject.com/Articles/991640/Androids-Graphics-Buffer-Management-System-Part-I)
1. [The Android Graphics microconference](https://lwn.net/Articles/569704/)
1. [Hardware Composer 2.0](https://blog.linuxplumbersconf.org/2016/ocw//system/presentations/4185/original/LPC%20HWC%202.0%20&%20drm_hwcomposer%20.pdf)
1. [Android Hwcomposer on KMS](https://www.slideshare.net/linaroorg/kms-hwcomposer)
1. [Implementing the Hardware Composer HAL](https://source.android.com/devices/graphics/implement-hwc)
1. [Implementing VSYNC](https://source.android.com/devices/graphics/implement-vsync) 
1. [Synchronization framework](https://source.android.com/devices/graphics/index.html#synchronization_framework)
1. [Android Sync](https://blog.linuxplumbersconf.org/2014/ocw/system/presentations/2355/original/03%20-%20sync%20&%20dma-fence.pdf)
1. [VSync信号](http://windrunnerlihuan.com/2017/05/21/VSync%E4%BF%A1%E5%8F%B7/)
 

