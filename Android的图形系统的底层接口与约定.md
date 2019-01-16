# 底层接口(Interface)的约定

## 契约式编程

Android系统大致可以分成上下两个部分。上部是和硬件无关的抽象的平台，下部则是和硬件相关的、需要移植的底层。之间则是用硬件抽象层(Hardware Abstraction Layer / HAL)来划分： 
* Android HAL[硬件抽象层]是硬件和软件之间的桥梁。 
* Android HAL允许Android应用程序/框架与设备驱动程序进行通信，并操控硬件。 
* Android HAL提供了C/C++层面，下面是一个基于厂商的特定实现。 
* 大多数基于特定厂商的硬件的设备操控的实现都是在Android HAL中完成，而不是在设备驱动程序中完成，其中一个原因就是：设备驱动程序（开源许可证GPL）和HAL（Apache许可证）之间的许可证差异。所以，HAL的设计可以为厂商提供更多的抽象级别的接口和知识产权保护。 

在Android系统的进化过程中，HAL一直尽可能地保持着稳定。旧接口一般不会修改，而是通过扩展新接口方式保证后向兼容。而且，HAL还要求保证C/C++编程语言兼容。因为从Linux设备驱动到底层的接口库，还有EGL/OpenGLES，都是C语言的函数接口。而Android framework是用C++编程。所以为了保证从上到下调用无碍，又要体现面向对象的编程思想，HAL采用了很多C/C++混编的技巧。其中最典型的技巧就是用C语言结构(struct)头部一致性实现单继承，再用函数指针做结构成员实现接口(interface)类，而该接口(interface)类在C++的环境里可以被实现类继承，并实现其中的接口。而且该C++的实现类还可以在C语言的代码库里，例如EGL/OpenGLES，被调用到。上下通畅无碍，这是很值得借鉴的编程经验。

相比之下，Android framework层的代码变动就大很多。典型的就是Graphic相关的类，例如GraphicBuffer类和Surface类，为了增加新功能和优化显示效率，基本上Android每一个大版本的升级都会有大变动。这为代码复用带来了很大的麻烦。

因此，我们不但要知道HAL所实现的功能的目标，还需要知道HAL完成功能所需要的条件。这些条件，不但包括调用的参数的定义和范围，还包括调用对象的有限状态机，对象间的序列图和协作图，以及各种假设。只有了解了这些，才可以更好地了解Android系统的工作方式，以及更好地复用Android系统的代码。

## Android的图形系统的底层接口(interface)类的代码分布 

Android的图形系统的底层接口(interface)类的声明所涉及到头文件并不多：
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

### HAL设备通用模型 

在文件hardware.h中，声明了Android HAL对设备描述的最通用的模型。设备模型被划分为模块接口(hw_module_t)和设备接口(hw_device_t)。模块接口(hw_module_t)一定会有模块方法(hw_module_methods_t)。模块方法(hw_module_methods_t)至少含有一个open()方法，以便能打开硬件设备，获得相应的设备接口(hw_device_t)。设备接口(hw_device_t)至少包含一个close()方法，以便能关闭硬件设备。 

相关的概念和用法，见后面的类图。

### 图形系统相关设备 

Android的图形系统的底层会涉及到以下设备： 
* 帧缓冲设备(framebuffer_device_t)，声明于fb.h，继承自设备接口(hw_device_t)。就是对显示设备(如LCD/HDMI)的抽象描述。一台Android设备，至少有一个物理显示设备(LCD或HDMI)。也许会同时存在LCD/HDMI两个物理显示设备，同时具有多个虚拟显示设备。每一个显示设备，就对应一个framebuffer_device_t对象。 
* 合成器模块(hwc_module_t) / 合成器设备(hwc_composer_device_1_t)，声明于hwcomposer.h/hwcomposer_defs.h。合成器模块(hwc_module_t)继承自模块接口(hw_module_t)。合成器设备(hwc_composer_device_1_t)继承自设备接口(hw_device_t)。合成器的概念和用途有点复杂。后面会详细讨论。 
* 电源模块power_module_t，声明于power.h，继承自模块接口(hw_module_t)。显示设备的开/关，会使用到这个模块接口。 

### 图形设备处理的对象：Buffer 

从Android的图形系统底层到应用程序都会应用到的两个的最重要概念：Buffer / Window，声明于window.h。两个接口(interface)分别是：ANativeWindowBuffer(Android Native Window Buffer) / ANativeWindow(Android Native Window)，名字不言自明。这两者都继承自Android本地接口(android_native_base_t)。 

Android本地接口(android_native_base_t)声明了引用计数接口(reference-counting interface)，可以在C语言级别实现智能指针，使得继承它的子类可以具有自我管理生命周期的功能。 

Android本地资源接口(native_handle_t)，声明于native_handle.h，用于描述用文件句柄方式跨越进程边界的共享资源。ANativeWindowBuffer就是一种很典型的需要跨越进程边界的共享资源。Buffer只有跨越进程边界进行共享，才能实现zero-copy功能。所以ANativeWindowBuffer就包含有一个Buffer资源接口(buffer_handle_t，native_handle_t的别名)成员。 

图形格式(format)/图形变换(transformation)算法/颜色空间(colorspace)的相关定义，声明于graphics.h。 

### Buffer的管理 

Buffer资源(buffer_handle_t)归属于gralloc(graphics alloc)模块，声明于gralloc.h。gralloc模块就是对Buffer资源的管理模块，参加文档[1]。该模块也是很通常地分为两个部分：gralloc_module_t(继承自hw_module_t) / alloc_device_t(继承自hw_device_t)。后面对gralloc模块的表述，是指整体功能，不区分具体哪个类。 

### 同步机制 

基于LINUX的原子同步机制，数据结构和函数声明于sync.h，实现于sync.c。我们需要某种OS级别的原子同步机制来显式地管理内存缓冲区所有权的转移，从而验证内存“所有者”是否看到了内存的一致视图。 

## Buffer的设计和基于生命周期的管理 

类图 

### 基本功能
做为Buffer的管理模块，gralloc模块有6个基本功能： 
* 申请alloc()/释放free()缓冲区。 
* 锁定lock()/解锁unlock()缓冲区。锁定lock()缓冲区，意味着该缓冲区内存对于当前设备可用。当前设备将立即在内存中绘制内容。解锁unlock()缓冲区，意味着当前设备结束绘制，该缓冲区可以交给其它设备使用。 
* 注册registerBuffer()/解除注册unregisterBuffer()缓冲区。用于跨进程的操作。当本进程得到一个别的进程已申请好的Buffer时，需要向底层系统注册registerBuffer()，以便底层系统进行相应的操作，例如映射内存，使得本进程能操作相应的Buffer。反之，当本进程不再需要该Buffer时，需要进行解除注册unregisterBuffer()操作，以便底层系统进行相应的操作，例如解除映射，对象自减计数等等，使得跨进程的Buffer对象状态一致，可以进行自我生命周期管理。 

### 共享机制
由于gralloc buffer跨多个进程共享，必须真正地跨进程共享内容和引用计数。这是一个gralloc buffer的概念，它基于文件描述符引用计数。 

把gralloc buffer想像为一个文件，存在多个文件描述符共同访问同一个文件。就像kernel对待普通文件会发生什么一样，kernel用打开的文件描述符来跟踪它。要跨进程传输一个gralloc buffer，你要使用标准的kernel功能，在一个socket上传输一个文件的描述符。 

因此，当一个gralloc缓存区在两个进程之间共享，每个进程都有它自己的GraphicBuffer对象，每个对象都有它自己的引用计数(refcount)，这些都是共享同一个底层的gralloc buffer（但有不同的打开着的描述符）。共享通过调用GraphicBuffer::flatten序列化和GraphicBuffer::unflatten反序列化它。 GraphicBuffer::unflatten将调用mBufferMapper.registerBuffer，以确保底层的缓存区句柄的引用计数是正确的。 

当GraphicBuffer的引用计数变为零，析构函数会调用free_handle，名字为mBufferMapper.unregisterBuffer的方法，它将关闭文件描述符，从而递减gralloc buffer的引用计数。 

有限状态机。

Queue的假设。

ANativeWindowBuffer / GraphicBuffer 

ANativeWindow / Surface 

对应关系。 

## 实现Buffer时需要考虑的硬件因素 

ANativeWindowBuffer是一个接口(interface)，对上是屏蔽了硬件细节的抽象的方法。但对于具体实现，需要了解很多底层的硬件特性。 

ANativeWindowBuffer的设计，有5个基本参数： 
* width 
* height 
* stride 
* format 
* usage 

宽度(width)和高度(height)，代表图形的2D尺寸。当描述图形缓冲区的尺寸时，需要注意两点。首先，我们需要理解维度的单位。如果尺寸用像素表示，那么我们需要理解如何将像素转换为位。为此我们需要知道颜色编码格式。 

颜色格式(format)就是用于标识颜色编码格式。常用颜色格式有RGBA_8888，是每像素32位(每个像素有4个组分：红、绿、蓝和alpha混合，每个8位)，RGB_565 是每个像素16位(5位为红色和蓝色，6位为绿色)。此外，还有YUV格式。 

影响图形缓冲区物理尺寸的第二个重要因素是它的步幅(stride)。有些地方也称为pitch。为了理解步幅，可见下图。 
 

我们可以把内存缓冲区看作像素行和列的矩阵排列。列组成行。步幅被定义为所需要的从一条缓冲线(扫描线)的开始计数到下一条缓冲线的像素的数量(或字节，取决于描述的单位)。如上图所示，步幅必须至少等于缓冲区的宽度，但是也可以无碍地大于宽度。步幅和宽度（步幅宽度）之间的差别只是浪费了内存，而由此带来的好处是，用于存储图像或图形的内存可能不是连续的。那么，步幅是从哪里来的呢？由于硬件实现的复杂性、存储器带宽优化和其他限制，访问图形存储器的硬件可能要求缓冲区是若干字节的倍数。例如，如果对于特定的硬件模块，线路地址需要对齐到64字节，那么存储器宽度需要是64字节的倍数。如果此约束导致得到比请求时更长的扫描线，则缓冲步幅与宽度不同。步幅的另一个动机是缓冲区重用：想象一下，你想在另一个图像中引用裁剪图像。在这种情况下，裁剪（内部）图像具有不同于宽度的步幅。见下图。 
 

已分配的缓冲存储器当然可以通过用户空间的代码，其实就是CPU，写入或读取，但是首先它由不同的硬件模块写入或读取，例如GPU(图形处理单元)、照相机、合成引擎、DMA引擎、显示控制器等。在一个经典的片上系统(SoC)中，这些硬件模块来自不同的厂商，对缓冲存储器有不同的约束，如果它们要共享缓冲区，则需要协调这些约束。例如，被GPU写入的缓冲器，对显示控制器应该是可读取的。缓冲区上的不同约束不一定是异构组件供应商的结果，也可能是因为优化点不同。在任何情况下，Buffer都需要确保图像格式和内存布局对图像生产者和消费者都是一致的。这就是usage参数发挥作用的地方。 

参数usage有3个功能：一是描述软件如何读取缓冲区（从不，很少，经常）；二是描述软件如何写入缓冲区（从不，很少，经常）。三是描述硬件如何使用缓冲区：作为OpenGL ES纹理(texture)或OpenGL ES渲染(render)目标；由2D硬件位块传送器(blitter)、HWComposer、framebuffer设备或硬件视频编码器写入；或由硬件相机流水线读取；做为零快门延迟相机队列的一部分；做为RenderScript 分配系统；在外部显示器上全屏显示；或用作光标。 

显然，颜色格式和usage标志之间可能存在某种耦合。例如，如果usage参数指示缓冲区由相机写入并由视频编码器读取，则格式必须为两个硬件模块所接受。 

如果软件需要访问缓冲区内容（或读或写），那么Buffer需要确保从物理地址空间到CPU的虚拟地址(virtual address)空间的映射以及缓存(cache)保持一致。 

### 影响图形内存布局的其它因素

除了前面介绍的参数以外，还有其他因素影响如何分配图形和图像内存，以及如何存储(内存布局)和访问图像： 

#### 对齐(Alignment)

再一次，不同的硬件可能施加或硬或软的内存对齐要求。不遵守硬要求将导致硬件无法执行其功能，而不遵守软要求将导致硬件的不最佳使用（通常体现在功率、发热和性能方面）。 

#### 颜色空间，格式和内存布局(Color Space, Formats and Memory Layout)

这里有几种颜色空间，其中最熟悉的是YCbCr（图像）和RGB（图形）。在每个颜色空间内，信息可以不同地编码。一些RGB编码例子包括RGB565（16位；红色和蓝色各5位，绿色6位）、RGB888（24位）或ARGB8888（32位；具有α混合通道）。YCbCr编码格式通常采用色度子采样。 

因为我们的眼睛对颜色不像对灰度那么敏感，所以色度通道的采样率可以比亮度通道的采样率低，而感知质量只有很小的损失。所使用的子采样方案不一定决定内存布局。例如，对于4:2:0子采样格式NV12和YV12，存在两个非常不同的内存布局， 

这里有两种YUV格式：打包格式（也称为半平面）和平面格式。NV12是打包格式的一个例子，YV12是平面格式的一个例子。在打包格式中，Y、U和V分量被存储在单个阵列中。像素被组织成宏像素的组，其布局取决于格式。在平面格式中，Y、U和V分量被存储为三个独立的平面。 

在YV12图中，Y（亮度）平面的大小等于宽度 * 高度，每个色度平面（U，V）的大小等于宽度/2 * 高度/2。这意味着宽度和高度都必须是整数。YV12还规定每个扫描线的步幅必须是16像素的倍数。因为NV12和YV12都是4:2:0次采样，对于每个2x2像素组，有4×Y样本和1×U和1×V样本。 

#### 堆砌(Tiling)

如果片上系统(SoC)的硬件使用访问相邻像素块为主的算法，那么安排图像内存布局，使得相邻像素以线状布局，而不是通常的位置的布局，这可能更有效率。这称为平铺。 

一些图形/图像硬件使用更精细的拼接，例如支持两种拼接大小：一组小拼接可以以某种扫描顺序排列在较大的拼接内。 

#### 压缩(Compression)

如果生产者和消费者都是同一片上系统(SoC)的硬件组件，则其可以写和读通用的专有压缩数据格式，并动态地解压缩数据(例如，在处理像素数据之前使用芯片内的内存，通常是SRAM)。 

#### 内存连续性(Memory Contiguity)

一些较老的图像硬件模块（相机、显示器等）没有MMU或不支持分散-聚集(scatter-gather)DMA。在这种情况下，设备DMA使用指向一段物理地址连续的内存来编程。这不会影响内存布局，但肯定是gralloc在分配内存时需要注意的特定于平台的约束。 

### 缓冲区所有权管理(Buffer Ownership Management)

内存是一个共享资源。它可以在图形硬件模块和CPU之间共享，也可以在两个图形模块之间共享。如果CPU正在向图形缓冲区渲染，我们必须确保显示控制器在CPU开始读取缓冲存储器之前等待CPU完成写入。这是使用系统级同步完成的，我将在以后的博客条目中讨论。但是这种同步不足以确保显示控制器将访问存储器的一致视图。在上面的示例中，CPU写入的缓冲区的最终更新可能尚未从缓存刷新到系统内存。如果发生这种情况，显示器可能会显示图形缓冲区的错误视图。因此，我们需要某种低级的原子同步机制来显式地管理内存缓冲区所有权的转移，从而验证内存“所有者”是否看到了内存的一致视图。 

对缓冲存储器（不论对于硬件还是软件，不论读还是写）的访问由Buffer的用户显式管理（这可以同步或异步完成）。这是通过锁定和解锁缓冲存储器来完成的。可以有多个线程同时具有读锁，但只有一个线程可以持有写锁。 

#### 缓存一致性(Cache Coherence)

如果软件需要访问图形缓冲区，那么CPU的读取和/或写入，需要访问正确的数据。保持缓存一致性是Buffer的职责之一。不必要的刷新缓存，或者在一些SoC上启用总线侦听，以保持跨图形硬件和CPU的内存视图的一致性，这些行为会浪费电力，并且可能增加延迟。因此，Buffer也需要采用特定于平台的同步机制。 

#### 在内存中锁定页面(Locking Pages in RAM)

在CPU和图形硬件之间共享内存的另一个方面是确保在硬件使用内存页时，不会将内存页刷新到交换文件。目前在Android设备上的LINUX没有使能交换文件的配置，但使能该配置确实是可行的。lock()函数应该在内存中锁定内存页。 

一个相关的问题是页面重新映射，当分配给一个物理页面的虚拟页面被动态地重新分配到另一个物理页面（页面迁移）时发生。内核可能选择这样做的一个原因是通过重新配置物理内存分配来防止碎片化。从CPU的角度来看，只要新的物理页面包含正确的内容，这就是好了。但从一个图形硬件模块的角度来看，这是它们脚下拖动地毯。所以，与硬件共享的页面应该设计为不可移动的。

# HWComposer 1.1的接口与约定

Android 7.0 HWComposer 2.0

# Framebuffer Device的接口与约定

HWComposer 1.1 替代 Framebuffer Device

# EGL/OpenGLES Android extension 

约定。有限状态机。用途。 

有限状态机图。本地的。C/S模式的。FBO用途的。 

## 限制与问题
在绘图或合成时，当我们有内容要向一个gralloc buffer绘制，我们必须用它创建一个EGLImage，并创建一个GL纹理对象包装这个EGLImage。 

我们没有的好方法从一个GL纹理中取消附着gralloc buffer。一种方法是用另外一个新的gralloc buffer去附着这个EGLImage，从而释放出旧的gralloc buffer。 

另一种方法是只销毁GL纹理对象（然后每次重新创建它）。 

相比之下，SurfaceFlinger 并不需要担心这个，因为它仅使用一个OpenGL纹理，这样，当它为了它的合成绑定一个新的GraphicBuffer时，就会自动解除前一个GraphicBuffer的绑定！ 

# VSYNC信号的接口与约定

对于VSYNC信号，在文档[2]中有详细的介绍。其实，现在的硬件抽象已经封装得很高级了，在Linux OS层面看到的VSYNC信号，已经不是当初VSYNC信号的含义了，但术语被保留了下来。一个明显的例子就是VSYNC信号到达的时候，软件标注为"case INVALIDATE:"，其实可以理解为显示器向大家广播：屏幕上的内容已经无效了，你们赶快送新内容过来吧:hamburger:。因此，做为Android软件的开发人员，只需要记住，见到了VSYNC信号，这就表明抽象的显示屏可以用了，于是各路人马齐欢腾:fist:。

# 小结

* 面向framework，用GraphicBuffer类实现ANativeWindowBuffer接口，用Surface类实现ANativeWindow接口。
* 面向Graphic Server，用Composer实现合成器设备(hwc_composer_device_1_t)接口，用FrameBufferDevice类实现帧缓冲设备(framebuffer_device_t)接口。
* VSYNC信号是Graphic Server运转的心跳(heartbeat)，或者说是trigger。

代码复用。 

画家/画布/桌面/出版社的比喻。 



# 参考文件
1. [Android's Graphics Buffer Management System (Part I: gralloc)](https://www.codeproject.com/Articles/991640/Androids-Graphics-Buffer-Management-System-Part-I)
1. [VSync信号](http://windrunnerlihuan.com/2017/05/21/VSync%E4%BF%A1%E5%8F%B7/)
1. [The Android Graphics microconference](https://lwn.net/Articles/569704/)
1. [Android Hwcomposer on KMS](https://www.slideshare.net/linaroorg/kms-hwcomposer)
1. [Implementing the Hardware Composer HAL](https://source.android.com/devices/graphics/implement-hwc)
1. [Implementing VSYNC](https://source.android.com/devices/graphics/implement-vsync) 
1. [Synchronization framework](https://source.android.com/devices/graphics/index.html#synchronization_framework)
1. [Android Sync](https://blog.linuxplumbersconf.org/2014/ocw/system/presentations/2355/original/03%20-%20sync%20&%20dma-fence.pdf)
 

 

 

Android Sync 

https://blog.linuxplumbersconf.org/2014/ocw/system/presentations/2355/original/03%20-%20sync%20&%20dma-fence.pdf 

