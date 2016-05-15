## Title   
保镖机器人
## Goal  
* 尾随目标物，并与其保持一定距离
* 侦测并躲避障碍
* 发现无法躲避的障碍物时发出警报，连接server查看情况

## Software/Hardware Required   
Boe-bot、蟑螂脚、光敏电阻、Nitrogen 6X、Ultrasound sensor、Propeller C

## Schematic or flow diagram of the system    
锁定目标，设定距离  以Ultrasound sensor探测与目标的距离  根据距离调整运动速度和方向  使用蟑螂脚探测周边障碍 若碰到障碍或阴影则躲避，若该障碍持续出现或无法躲避则发出警报（LED或蜂鸣器）   连接板子查看实际状况