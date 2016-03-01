# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains 
* **Introduction**  
 交叉编译器（cross-compiler)就是在一种平台上编译出能运行在体系结构不同的另一种平台上的程序的工具。相对于交叉编译，常做的编译叫本地编译（native compiler)，也就是在当前平台编译，编译得到的程序在当前平台执行。要生成在目标机（Target)上运行的程序，必须要用交叉编译工具链(Cross-compiler tool chains)来完成。在定制Linux内核用于嵌入式系统之前，通常要在PC上建立一个用于目标机的交叉编译工具链，用该交叉编译工具链在PC上编译目标机上要运行的程序。交叉编译工具链是一个由编译器、连接器和解释器组成的综合开发环境，交叉编译工具链主要由Binutils、Kernel headers、GCC compiler、和C/C++ libraries 几个部分组成。
* **Related parts of our lab**  
 我们要在PC机上编译出能在ARM平台上运行的程序，因此安装由Codesourcery公司提供的ARM GCC工具。首先将ARM GCC安装到PC机上，然后通过Kermit以及TFTP联接PC机和板子，即可在PC机上编译出可在板子上执行的程序。
* **Questions about the topic or our lab**
 GCC工具每个部分的作用？

### CMake 
* **Introduction**  
 contents 
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
 contents 