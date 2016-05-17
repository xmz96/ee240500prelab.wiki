# Lab11 Wireless XBee Communication 
### Topics
* Short range and low power wireless protocols (e.g., zigbee) 
* AT commands 

### Short range and low power wireless protocols (e.g., zigbee)
* **Introduction**  
 ZigBee是基于IEEE802.15.4标准的低功耗局域网协议。根据国际标准规定，ZigBee技术是一种短距离、低功耗的无线通信技术。这一名称（又称紫蜂协议）来源于蜜蜂的八字舞，由于蜜蜂(bee)是靠飞翔和“嗡嗡”(zig)地抖动翅膀的“舞蹈”来与同伴传递花粉所在方位信息，也就是说蜜蜂依靠这样的方式构成了群体中的通信网络。其特点是近距离、低复杂度、自组织、低功耗、低数据速率。主要适合用于自动控制和远程控制领域，可以嵌入各种设备。简而言之，ZigBee就是一种便宜的，低功耗的近距离无线组网通讯技术。ZigBee是一种低速短距离传输的无线网络协议。它与蓝牙(bluetooth)相类似,是一种新兴的短距离无线通信技术，用于传感控制应用(Sensor and Control)。XBee模块是美国DIGI的ZigBee模块，XBee只是型号.
* **Related parts of our lab**  
 这次实验我们会在Propeller以及Nitrogen6X板子上对XBee编程，编译并在板子上执行C程序  
* **Questions about the topic or our lab**  
 暂无   

### AT commands
* **Introduction**  
 AT即Attention,AT指令一般应用于终端设备与PC应用之间的连接与通信。ATCommands是指由Hayes公司发明，已被所有调制解调器制造商采用的一个调制解调器（modemn）指令集。每条命令以字母"AT"开头，因而得名。AT后跟字母和数字表明具体的功能，例如"ATDT"是拨号命令,其它命令有"初始化调制解调器"、"控制扬声器音量"、"规定调制解调器启动应答的振铃次数"、"选择错误校正的格式"等等，不同牌号调制解调器的AT命令并不完全相同。每个指令执行成功与否都有相应的返回。其他的一些非预期的信息(如有人拨号进来、线路无信号等)，模块将有对应的一些信息提示，接收端可做相应的处理。 
* **Related parts of our lab**  
 通过kermit发送AT commands来配置XBee芯片  
* **Questions about the topic or our lab**  
 暂无     