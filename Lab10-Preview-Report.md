# Lab10 Preview Report 
### Topics
* Motor controls with microcontrollers
* Compass sensors

###  Motor controls with microcontrollers
* **Introduction**  
  * motor:明顯是用來提供動力。種類上由結構及控制方法上可分為：直流馬達、交流馬達、伺服馬達及步進馬達。直流馬達、交流馬達有較佳的動力輸出，但是對於精準度而言伺服馬達及步進馬達比較好。這次實驗用到伺服馬達。
  * Servomotor:是對用於使用伺服機構的馬達的總稱。主要是利用回饋機制來控制馬達動作及最終位置，伺服馬達的動作特性是進行位置定位控制和動作速度控制，其主要特點是轉速可以精確控制，速度控制範圍廣。
  * servo_speed()：控制馬達的轉動。
  * drive_goto()：直接控制要前進多遠，比起控制馬達再來計算簡單的多。
  
* **Related parts of our lab**  
  * 利用內建的API來控制車子上的馬達以達到要求的速度或是目的地，還有轉彎及劃出特定軌跡形狀(三角形、五角形等)。一開始使用馬達的API來行駛固定距離，但也可以使用輪子的來操作，使用上更方便。

* **Questions about the topic or our lab** 

### Compass sensors
* **Introduction**  
   * compass：an instrument used for navigation and orientation.The magnetic compass is the most familiar compass type. But now a day most of smartphone or some electric device are using magnetometer inside it as a compass.(But i have no idea about how magnetometer work)

* **Related parts of our lab**  
  * 讀取compass上的數值，類似之前做過的三軸加速器，也用此數值來計算目前朝向的方向。利用compass_read()來讀取資料。

* **Questions about the topic or our lab**
  * Q1: digital compass的原理是什麼?上網查說目前的電子產品都是用 magnetometer 但我不知道這是什麼。

### Reference 
* https://en.wikipedia.org/wiki/Servomotor
* http://learn.parallax.com/tutorials/robot/activitybot/activitybot/navigation-basics/go-certain-distances
* http://www.sunholy.com.tw/epaper/no.103/103.pdf
* https://en.wikipedia.org/wiki/Compass
  