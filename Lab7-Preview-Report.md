# Lab7 Debugging and Profiling Techniques 
### Topics
* Source code debugger 
* System emulator (e.g., QEMU) 

### Source code debugger 
* **Introduction**  
 在开发任何一个嵌入式系统的过程中，Debugging都是极为重要的部分。我们必须熟悉debuggers，以快速确定bugs在代码中出现的位置。有了Debugger，开发人员就可以逐步地执行源代码，并且可以在特定的位置设定断点，以观察该代码执行后结果的变化。Debugging的过程可以由处理器中的hardware-based debugging unit (CoreSight in ARM processors)辅助完成。这些硬件可以直接与远程host上的debugger交流。
 
* **Related parts of our lab**  
 这次实验中，我们使用 gdb/gdbserver 这个源代码调试软件。我们首先通过bitbake向lab6的rootfs中安装一些新的packages，接下来就可以使用Ubuntu中的GDB工具来debug。以helloworld.c作为示例，过程大概为：编译/交叉编译C文档、安装GDB、使用GDB指令进行debug。  
* **Questions about the topic or our lab**  
 暂无  

### System emulator (e.g., QEMU)
* **Introduction**  
 QUMU是一个基于虚拟化技术的开源硬件平台仿真器，它仿真出的机器基于ARM处理器。在没有实际的sensor或硬件输入的情况下，其工作过程就如同真正的嵌入式板子。因此，在使用实际硬件之前，编程人员可以方便地使用QEMU所仿真出的硬件平台来调试代码。 
* **Related parts of our lab**  
 Yocto Project建立了一个基于QEMU的参考平台Poky。我们会使用Poky平台来测试和调试helloworld.c代码。首先交叉编译。然后在Ubuntu中执行GDB，在QEMU中执行gdbserver,以实现远程debugging。接下来安装 yocto toolchain（包括qemu)并在系统模式下运行QEMU。然后在Ubuntu中运行GDB,来连接QEMU中的gdbserver。最后，执行QEMU中的opfile
* **Questions about the topic or our lab**  
 暂无    