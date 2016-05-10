# Lab10 Parallax Propeller Servo Control 
### Topics
* Motor controls with microcontrollers 
* Compass sensors 

### Motor controls with microcontrollers
* **Introduction**  
 Motor controller是一个或一组在特定方式下控制电机的行为的设备。它可以手动或者自动地启动或关闭马达、选择顺时针或逆时针旋转、选择或调节速度、调节或限制转矩、防止过载和故障。Motor controller根据它要驱动的马达的类型可分为permanent magnet, servo, series, separately excited, 以及 alternating current。我们利用上次实验学到的微控制器的知识来编程控制Motor controller，相对比较灵活。* **Servo controllers** 是一个大类，广泛用于马达控制。它使用位置反馈形成闭环控制回路，可实现精确的位置控制。Servo可以通过PWM（pulse width modulation)信号进行控制，PWM信号高电平的宽度决定了马达稍后的定位目标。
* **Related parts of our lab**  
 这次实验我们会使用continuous servos。它将输入的PWM信号转化为输出的速度和方向。我们首先会对servo的中心位置进行校准，然后利用SimpleIDE来测试控制速度和方向，然后学习让车子移动到指定位置、按照指定轨迹移动等等。   
* **Questions about the topic or our lab**  
 对PWM的控制方式还是不太明白。   

### Compass sensors
* **Introduction**  
  Digital Compass，数字罗盘，又称电子罗盘，在现代技术条件中电子罗盘作为导航仪器或姿态传感器已被广泛应用。电子罗盘与传统罗盘相比能耗低、体积小、重量轻、精度高、可微型化，其输出信号通过处理可以实现数码显示，不仅可以用来指向，其数字信号可直接送到自动舵，控制船舶的操纵。目前，广为使用的是三轴捷联磁阻式数字磁罗盘，这种罗盘具有抗摇动和抗振性、航向精度较高、对干扰场有电子补偿、可以集成到控制回路中进行数据链接等优点，因而广泛应用于航空、航天、机器人、航海、车辆自主导航等领域。电子罗盘可以分为平面电子罗盘和三维电子罗盘。平面电子罗盘要求用户在使用时必须保持罗盘的水平，否则当罗盘发生倾斜时，也会给出航向的变化而实际上航向并没有变化。。三维电子罗盘克服了平面电子罗盘在使用中的严格限制，因为三维电子罗盘在其内部加入了倾角传感器，如果电子罗盘发生倾斜时可以对罗盘进行倾斜补偿，这样即使罗盘发生倾斜，航向数据依然准确无误。 
* **Related parts of our lab**  
 这次实验我们用到了3-Axis Digital Compass，即三维电子罗盘。它由三维磁阻传感器、双轴倾角传感器和MCU构成。三维磁阻传感器用来测量地球磁场，倾角传感器是在磁力仪非水平状态时进行补偿；MCU处理磁力仪和倾角传感器的信号以及数据输出和软铁、硬铁补偿。该磁力仪是采用三个互相垂直的磁阻传感器，每个轴向上的传感器检测在该方向上的地磁场强度。向前的方向称为x方向的传感器检测地磁场在x方向的矢量值；向左或Y方向的传感器检测地磁场在Y方向的矢量值；向下或Z方向的传感器检测地磁场在Z方向的矢量值。传感器产生的模拟输出信号进行放大后送入MCU进行处理。
* **Questions about the topic or our lab**  
 暂无。    