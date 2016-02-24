# Lab2 Preview Report 
### Topics
* Introduce U-boot（Universal Boot Loader）
* How to boot embedded Linux for Nitrogen6X with prebuilt kernel and rootfs by U-boot.
### Introduce U-boot（Universal Boot Loader）
* **Introdution**
 U-boot是一种普遍用于嵌入式系统中的Bootloader,Bootloader是在操作系统运行之前执行的一小段程序，通过它，我们可以初始化硬件设备、建立内存空间的映射表，从而建立适当的软硬件环境，为最终调用操作系统内核做好准备。Boot Loader的主要运行任务就是将内核映象从硬盘上读到RAM中，然后跳转到内核的入口点去运行，即开始启动操作系统。Universal有两层含义：一是支持尽可能多的嵌入式OS，二是支持尽可能多的嵌入式处理器。它还具有较高的可靠性和稳定性，高度灵活的功能设置，以及较为丰富的开发调试文档与强大的网络技术支持。
* **Related parts of our lab**  
 U-Boot不仅仅支持嵌入式Linux系统的引导，它还支持NetBSD, VxWorks, QNX, RTEMS, ARTOS, LynxOS, android嵌入式操作系统。但它对Linux的支持最完善，并且具有较高的可靠性和稳定性，这或许是我们选择U-boot作为Bootloader的原因。
* **Questions about the topic or our lab**
 暂时没有什么问题。
### How to boot embedded Linux for with prebuilt kernel and rootfs by U-boot.
* **Introdution**
 嵌入式linux内核和根文件系统可以存放在各种可能的存储设备中，我们常见的存储设备有硬盘，U盘，SD卡，Flash，还可以借助网络将其存储到远程机器上，通过网络传输协议将数据下载到开发板中。由于存储设备的不同产生了多种加载引导linux内核的方式。
* **Related parts of our lab**  
 本次实验介绍了两种加载引导linux内核的方式：
 1.网络。即将内核和根文件系统存储在PC机上，通过网络协议来将数据下载到开发板中。内核和根文件系统通过tftp下载到目标板上。
 2.SD卡引导。将内核和根文件系统存储在SD卡中，在启动时通过读SD卡，来将内核读入到内存中。根文件可以读到内存中，也可以由内核直接将SD卡直接挂载为根文件系统。这里需要文件系统的支持，本次实验使用EXT3。
 其中网络引导方式较为方便，SD卡引导方式较为简单。
* **Questions about the topic or our lab**
 暂时没有问题。