#  天災人禍探測機器人
### Topics
* 概略
* Objective
* List of software or hardware components 
* Schematic or flow diagram of your system

### 概略 
設定軌跡讓小車巡邏，探測天災人禍（比如地震或人為擾動），一旦發現大規模動作就發出警報并拍照記錄 

### Objective 
 * **Miderm** 
編寫可以顯示地圖及巡邏路徑的網頁；使用三軸加速器感測大動作；使用webcam探測周圍異物

 * **Final**
使用車子去動態偵測天災人禍,自走車上webcam、警鈴的使用、（影像辨識(OpenCV)）

### List of software or hardware components  
 * **software** 
Ubuntu、Javascript、Visual C++、HTML5、(OpenCV)
 * **hardware** 
Nitrogen6x、FRDM-KL25Z、Boe-Bot Robot(車子)、webcam(C310) 

### Schematic or flow diagram of your system 
板子當作server收集sensor的資料，來判斷是否有天災人禍發生。而client端就可以連上server去看是否有狀況發生或者狀況評估