# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains 
* **Introduction**  
 交叉编译器（cross-compiler)就是在一种平台（host)上编译出能运行在体系结构不同的另一种平台(target)上的程序的工具。相对于交叉编译，常做的编译叫本地编译（native compiler)，也就是在当前平台编译，编译得到的程序在当前平台执行，这种方法受到target的存储容量、存取速度的限制。要生成在目标机（Target)上运行的程序，必须要用交叉编译工具链(Cross-compiler tool chains)来完成。在定制Linux内核用于嵌入式系统之前，通常要在PC上建立一个用于目标机的交叉编译工具链，用该交叉编译工具链在PC上编译目标机上要运行的程序。交叉编译工具链是一个由编译器、连接器和解释器组成的综合开发环境，交叉编译工具链主要由Binutils、Kernel headers、GCC compiler、和C/C++ libraries 几个部分组成。
* **Related parts of our lab**  
 我们要在PC机上编译出能在ARM平台上运行的程序，因此安装由Codesourcery公司提供的ARM GCC(GNU Compiler Collection for ARM)工具。首先将ARM GCC安装到PC机上，在PC机上编译一个程序，然后通过Kermit以及TFTP传输该程序，即可在板子上执行。
* **Questions about the topic or our lab**  
 1.hard float与soft float的区别？
 2.1.3中make指令的用法及其含义？

### CMake 
* **Introduction**  
 CMake是cross platform make的缩写。
 CMake是一套开放源代码的工具，可用于跨平台编译和程序测试。它可以根据不同平台、不同的编译器，生成相应的Makefile或者vcproj项目。
通过编写CMakeLists.txt，可以控制生成的Makefile，从而控制编译过程。CMake自动生成的Makefile不仅可以通过make命令构建项目生成目标文件，还支持安装（make install）、测试安装的程序是否能正确执行（make test，或者ctest）。 
* **Related parts of our lab**   
 OpenCV全称Open Source Computer Vision Library,是一个用于图像处理、分析、机器视觉方面的跨平台开源函数库，可以运行在Linux、Windows和Mac OS操作系统上。在本次实验中，我们需要将OpenCV安装到准备好的rootfs directory中，然后使用CMake将OpenCV设定为 auto cross-compile.
* **Questions about the topic or our lab**  
  我还不太明白这一部分，所以暂时没有问题。