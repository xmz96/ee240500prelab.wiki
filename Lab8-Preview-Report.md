# Lab8 Introduction to Linux device drivers 
### Topics
* Linux device driver 
* GPIO and I2C 

### Linux device driver
* **Introduction**  
 linux系统将设备分为3类：字符设备、块设备、网络设备。**块设备**是指可以从设备的任意位置读取一定长度数据的设备。块设备包括硬盘、磁盘、U盘和SD卡等。字符设备是指只能一个字节一个字节读写的设备，不能随机读取设备内存中的某一数据，读取数据需要按照先后数据。**字符设备**是面向流的设备，常见的字符设备有鼠标、键盘、串口、控制台和LED设备等。
 每一个字符设备或块设备都在/dev目录下对应一个设备文件。linux用户程序通过设备文件（或称设备节点）来使用驱动程序操作字符设备和块设备。
* **Related parts of our lab**  
 这次实验我们会使用scull (Simple Character Utility for Loading Localities).scull这个char driver尽管是个device，却运行在memory区。实验中，我们首先会为PC机安装编译scull device driver并进行测试。然后连上Nitrogen6X，在板子上重复对driver进行测试。
* **Questions about the topic or our lab**  
 暂无。  

### GPIO and I2C
* **Introduction**  
 General Purpose Input Output （通用输入/输出）简称为GPIO。在嵌入式系统中常常有数量众多，但是结构却比较简单的外部设备/电路（比如LED/开关/sensor），对这些设备/电路有的需要CPU为之提供控制手段，有的则需要被CPU用作输入信号。而且，许多这样的设备/电路只要求一位，即只要有开/关两种状态就够了，比如灯亮与灭。GPIO接口可以传输单个bit的数据，每个GPIO端口可通过软件分别配置成输入或输出。
 I2C（Inter－Integrated Circuit）总线是由PHILIPS公司开发的两线式串行总线，用于连接MCU及其外围设备。I2C总线的意思是“完成集成电路或功能单元之间信息交换的规范或协议”.通过串行数据（SDA）线和串行时钟 （SCL）线在连接到总线的器件间传递信息。
* **Related parts of our lab**  
 这次实验我们会学习使用Nitrogen6X上的GPIO接口，学习设定、测试和使用GPIO pins.  
* **Questions about the topic or our lab**  
 暂无。    