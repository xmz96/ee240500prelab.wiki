# Lab8 Introduction to Linux device drivers 
### Topics
* Linux device driver 
* GPIO and I2C 

### Linux device driver
* **Introduction**  
 linux系统将设备分为3类：字符设备、块设备、网络设备。**块设备**是指可以从设备的任意位置读取一定长度数据的设备。块设备包括硬盘、磁盘、U盘和SD卡等。字符设备是指只能一个字节一个字节读写的设备，不能随机读取设备内存中的某一数据，读取数据需要按照先后数据。**字符设备**是面向流的设备，常见的字符设备有鼠标、键盘、串口、控制台和LED设备等。
 每一个字符设备或块设备都在/dev目录下对应一个设备文件。linux用户程序通过设备文件（或称设备节点）来使用驱动程序操作字符设备和块设备。
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**  
 contents   

### GPIO and I2C
* **Introduction**  
 contents 
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**  
 contents    