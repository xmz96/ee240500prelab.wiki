# Lab5 Preview Report 
### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc. 

### Accelerometers
* **Introduction**  
 加速规，又称加速计、加速针、加速度传感器、重力加速度传感器等等，是测量加速度的装置。相对于远距感测的装置，它测量的是自身的运动。加速规的应用之一是测量重力，特别是使用于重量测定法的加速规上，这样的装置称为重力计。和许多其它科学与工程系统一样，加速规与陀螺仪一同使用于惯性导引系统中。MEMS加速规最常见于现代汽车的安全气囊系统上，以侦测碰撞发生时车辆突然的减速度。加速规的广泛使用使得自动化工业大幅降低成本。将加速规运用在定位的估算上的研究也正在进行。全球定位系统必须接收到卫星讯号才能使用，如果装置进到坑道内，就可以利用加速规来推断位置。
* **Related parts of our lab**  
 这次实验我们将会建立一个基于Nitrogen6X板子的资料采集平台，用于采集sensor所感测到的资料。我们会使用到一个新的micro-contorller board--Freescale公司提供的FRDM-KL25Z板子，它含有一个三轴加速度计、一个touch sensor和3个三色LED灯。我们首先在Nitrogen6X上安装httpd servers，然后在Ubuntu上设定FRDM-KL25Z相关程式，再连接Nitrogen6X和FRDM-KL25Z，交叉编译然后在Nitrogen6X上执行“kl25_sensors.c”程序，即可获取3D加速计和sensor采集到的资料，并且可以在Ubuntu上使用Firefox浏览器观测这些资料。
* **Questions about the topic or our lab**  
 这个过程中Nitrogen6X发挥的作用或扮演的角色是？ 

### Web framework like ruby on rails, dujango, etc.
* **Introduction**  
 Web framework即Web application framework。是一种开发框架，用来支持动态网站、网络应用程序及网络服务的开发，有助于减轻网页开发时共通性活动的工作负荷，例如许多框架提供数据库访问接口、标准样板以及会话管理等，可提升代码的可再用性。
 许多框架遵循模型-视图-控制器（MVC）体系模型的结构模式，使数据模型与用户界面分开。这被普遍认为是一个很好的做法，因为它模块化的代码，能提高代码的重复使用，并允许多个接口。在Web应用中，这允许不同的应用方面，如网页，远程应用程序和Web服务接口。
 Web framework种类繁多，通常按照编程语言的不同来分类。
 Django是一个开放源代码的Web应用框架，由Python写成。采用了MVC的软件设计模式。
 Ruby on Rails是一个使用Ruby语言写的开源Web应用框架，它是严格按照MVC结构开发的。它努力使自身保持简单，来使实际的应用开发时的代码更少，使用最少的配置。我們常用的Github、Twitter等应用程序就是采用的这个框架。
* **Related parts of our lab**  
 我们在使用浏览器观测加速计采集到的信息时，通过sensors-RGraph.html将信息以动态图表的形式展现出来。
 sensors-RGraph.html是一个AJAX/HTML5 javascript，能够将sensor采集到的数据文件从Ubuntu中加载出来，并绘制成动态图表。
* **Questions about the topic or our lab**  
 暂时没有问题    