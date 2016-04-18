### Lab7 Preview Report

### Topic
* Source code debugger
* System emulator (e.g., QEMU)

## Source code debugger

* **introduction**
  * GDB：GNU Debugger。自由軟體、偵錯工具，目前所能支援除錯的程式語言有C、C++、Pascal以及FORTRAN，且也能為多種不同處理器架構下執行的程式進行偵錯。
  * remote debug：多半是在為嵌入式系統進行偵錯時使用。遠端操作指的是：GDB在一部機器內(主機)執行，而要進行偵錯的程式是在另一部機器(嵌入式系統、板子)上執行，之間的連結可以透過Serial Cable或是支援TCP/IP協定傳輸的各種網路。

* **Related parts of our lab**
  * 一開始實驗在Linux上，使用GDB偵錯給定的原始檔案，了解GDB如何使用。後面也會改到Nitrogen6X上使用 gdb server 來遠端debug，在最後使用 OProfile來檢視使用鏡頭時的效能。

* **Questions about the topic or our lab**
   * Q1：實驗中提到這句話"'-g' is used to keep symbol tables in the compiled binary"，'-g'是多取得了哪些資訊來讓debugger debug？還是即使沒有'-g'也能debug？
   * Q2：什麼是Poky？
   * Q3：gdb-multiarch是可以支援多種架構的gdb嗎？那ARM也能嗎？還是ARM一定要用前面步驟中提到的那個gdb(arm-poky-linux-gnueabi-gdb)？

##  System emulator (e.g., QEMU)

* **introduction**
  * emulator：仿真器、模擬器，透過軟體模擬硬體處理器的功能和指令系統，讓電腦或者其他平台(EX.手機)能夠執行其他平台上(EX.常見的遊戲平台)的軟體或者使用周邊。任何操作環境原則上可以模擬任何其他的操作環境。模擬的平台叫host、被模擬的平台叫guest(target)。一般而言host的硬體要比guest好，另外隨意模擬也會有部分智慧財產權問題，例如：不需要購買遊戲機即可透過電腦遊玩。
  * QEMU：模擬處理器、自由軟體，速度快且跨平台，有分為user mode 及system mode兩種模式。

* **Related parts of our lab**
  * 利用QEMU模擬其他硬體環境，使用gdb server來模擬遠端debug，同樣也使用 OProfile來檢視效能。

* **Questions about the topic or our lab**
   * Q1：查到的資料跟實驗步驟中都有提到QEMU可以選擇模式，實驗中說是使用system mode，步驟中有一段'sudo chmod +x'是這段嗎？但是這段應該是還沒執行前，意思是安裝後就不能更改模式了嗎？還是有可以選擇的方法？

## reference
* http://tetralet.luna.com.tw/?op=ViewArticle&articleId=187&blogId=1
* http://user.frdm.info/ckhung/b/c/gdb.php
* http://user.frdm.info/ckhung/b/sa/qemu.php
* https://en.wikipedia.org/wiki/Emulator
* https://en.wikipedia.org/wiki/GNU_Debugger
* https://en.wikipedia.org/wiki/Gdbserver