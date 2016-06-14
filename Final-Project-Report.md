# 保镖机器人
## 功能
通过XBee控制小车启动追踪目标物与停止追踪目标物。追踪过程中与目标物保持一定的距离，根据距离调整速度来追踪目标，使用P控制器进行负反馈控制。同时能够探测亮度，根据亮度调整小车与目标的距离：在光强时保持较长距离，光弱时缩短距离并点亮LED来照明。

## 过程
先利用ping脚、超声波感测器、servo控制小车与目标保持一定距离。这个功能测试成功后加入光强探测，测试光强探测的灵敏度。测试成功后，根据光强的范围确定另外一个距离，对两个距离分别进行追踪测试。这就完成了小车的追踪功能。最后加入XBee功能，根据小车上XBee接收到的指令决定它开始追踪或者停止追踪。

## Demo

## Codes
### servo的控制部分
`/*
  Follow with Ping.c

  Maintain a constant distance between ActivityBot and object.

*/

#include "simpletools.h"                      // Include simpletools header
#include "abdrive.h"                          // Include abdrive header
#include "ping.h"
#include "servo.h"                            // Include ping header  

int t,distance, setPoint, errorVal, kp, speed;  // Navigation variables
//void follow(int setPoint, int kp);
int main()                                    // main function
{ servo_speed(14,0); //initialize at stationary speed=0
  servo_speed(15,0);
    kp = -10;                                   // Proportional control
  while(1)
  { high(5);                                  // Set P5 high
    pause(1);                                 // Wait for circuit to charge
    t = rc_time(5, 1);                    // Measure decay time on P5
    //print("t = %d\n", t);                     // Display decay time
    if(t<300)
    {low(26);
     setPoint = 32;//more light,longer distance
    }    
    else 
    {high(26);
     setPoint = 20;//less light,shorter distance,lighten the LED for illumination
    }      
    //print("%c setPoint= %d%c cm",HOME, setPoint, CLREOL);
  
    distance = ping_cm(8);                    // Measure distance
    //print("%c distance = %d%c cm",HOME, distance, CLREOL);
    errorVal = setPoint - distance;           // Calculate error
    speed = kp * errorVal;                    // Calculate correction speed
    if(speed > 128) speed = 128;              // Limit top speed
    if(speed < -128) speed = -128;
    print("%c speed = %d%c cm",HOME, speed, CLREOL);
    //drive_rampStep(speed, speed);             // Use result for following
    servo_setramp(14,1);
    servo_setramp(15,1);
    servo_speed(15,-1*speed);
    servo_speed(14,speed);
    pause(100);                               // Wait 1/10th of a second
   }
} `
### XBee部分
` while(1)
  {
    if(XeeChange)
    {
      ch = char2lowercase(ch);
      switch ((char) ch)
      {
        case '1':
          servo_stop();
          break;
        case '2':
           go();
           pause(2000);
          break;
      }     
      XeeChange = 0;
    }   
    pause(1);
  }    

  return 0;
}


void XBee()
{
   putchar(CLS);
   fdserial_rxFlush(xbee);
   while(1){
     ch = fdserial_rxChar(xbee);
     XeeChange = 1;
     fdserial_txChar(xbee, ch);
     fdserial_txFlush(xbee);
   }
}  

char char2lowercase(char c)
{
	return ('A'<=c && c<='Z') ? c+32 : c;
}
`