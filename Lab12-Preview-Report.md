# Lab12 Preview Report 
### Topics
* OpenCV or image processing libraries
* QT or GUI framework

### OpenCV or image processing libraries
* **Introduction**  
  * computer vision:電腦視覺，研究如何使機器「看」的科學。
  * OpenCV: Open Source Computer Vision Library。是一個跨平台的電腦視覺庫。OpenCV是由英特爾公司發起並參與開發，OpenCV可用於開發及時的圖像處理、電腦視覺以及模式識別程式。

* **Related parts of our lab**  
  * 主要拿來辨識QR CODE還有人臉辨識，及學會如何在板子上使用OpenCV(引入library)。

* **Questions about the topic or our lab**
  * Q1:在人臉辨識那部分，"Generate the training data list"這步驟是在做什麼？他是如何做到訓練的而又是從哪裡產生這個training data list？

### QT or GUI framework
* **Introduction**  
  * GUI:圖形使用者介面（Graphical User Interface)。用圖形方式顯示的電腦操作用戶介面。與早期電腦使用的命令列介面相比，圖形介面對於使用者來說在視覺上更易於接受。
  * QT:跨平台的C++應用程式開發框架。廣泛用於開發GUI程式。使用Qt開發的軟體，相同的程式碼可以在任何支援的平台上編譯與執行，而不需要修改原始碼。
  * qmake:協助簡化跨平台進行專案開發的構建過程的工具程式，Qt附帶的工具之一。qmake能夠自動生成Makefile，減少自行手寫Makefile的困難及避免出錯。
  * Qt Creator: 算是輕量級的Qt/C++ IDE開發環境。是Qt SDK組成的一部分，可執行於Windows, Linux及Mac OS X等桌面作業系統，允許開發者為多桌面環境及行動裝置平台建立應用程式。它包括一個可視化偵錯工具和整合的 GUI 版面和外形設計師。

* **Related parts of our lab**  
  * 學習如何用來建立在板子上運行的程式(而不是在主機環境下)，相關的設定及compiler使用。這次主要目的算是建立好工作環境，以方便final project 使用。

* **Questions about the topic or our lab**
  * Q1:QT能支援的嵌入式平台大概有哪些？只有Embedded Linux(像是yocto這樣的)還是還有其他種類？
  * Q2:QT能支援很多其他平台是類似使用很多不同種compiler或cross-compiler來編譯而已嗎？還是還有其他工具及特點？

### Reference 
* https://zh.wikipedia.org/zh-tw/%E5%9B%BE%E5%BD%A2%E7%94%A8%E6%88%B7%E7%95%8C%E9%9D%A2
* https://zh.wikipedia.org/zh-tw/Qt_Creator
* https://zh.wikipedia.org/zh-tw/Qmake
* https://zh.wikipedia.org/zh-tw/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89
* https://zh.wikipedia.org/zh-tw/Qt
* https://zh.wikipedia.org/zh-tw/OpenCV
