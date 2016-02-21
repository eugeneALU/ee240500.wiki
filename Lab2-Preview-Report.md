# Lab2 Preview Report
## topic 
* **Install/Update U-boot**
* **Install kernel and rootfs**
* **login and configure network**
* **demonstrate two different booting procedure**


### Install/update U-boot
####introduction
* **U-boot** 

    u-boot是sourceforge網站上的一個開放源代碼的項目。是一個主要用於嵌入式系統的開機載入程式，可以支援許多種不同的計算機系統。
* **啟動程式(bootloader)**

    位於電腦或其他計算機應用上，是指啟動操作系統啟動的程式。詳細啟動方式及程式視應用機種類型而定。

####question
    

### Install kernel and rootfs

####introduction
* **kernel**

    用來管理軟體發出的資料I/O（輸入與輸出）要求，將這些要求轉譯為資料處理的指令，交由中央處理器（CPU）及電腦中其他電子元件進行處理，   
    是現代作業系統中最基本的部分。不過嚴格而言它並不是電腦中必要的部分。因為直接對硬體操作是非常複雜的，所以內核通常提供一種硬體抽象的
    方法，來完成這些操作。
* **rootfs**

####question

    對於電腦硬體及軟體之間的詳細結構還不是很清楚，雖然有上網看了各種介紹的文章，但對於kernel、rootfs本質上究竟是什麼還是不太了解及背
    後如何撰寫出來的也完全不明白，只是對於基本運行理論有概念。尤其對於kernel我不了解他是如何聯繫硬體與軟體的，中間的詳細過程究竟是如
    何達到的？
### demonstrate two different booting procedure
* **first**

   download kernel and ramdisk rootfs with tftp from the host and boot into the kernel with a ramfs partition residing in 
   DRAM. 
* **second**

    retrieve a kernel from micro SD card and boot with a file system also in micro SD (ext3 partition).
