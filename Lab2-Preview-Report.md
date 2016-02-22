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
*   雖然了解了啟動的這些相關功能，但在這LAB中對於U-boot的操作還是有許多不懂的地方，例如：為何有一步驟是要Erase and write new U-boot還有為何需要開啟兩個視窗(T-Kermit & T-host)來操作及詳細上是做了什麼，雖然步驟很清楚，但被背後的原因還是沒有搞懂。


### Install kernel and rootfs

####introduction
* **kernel**

    用來管理軟體發出的資料I/O（輸入與輸出）要求，將這些要求轉譯為資料處理的指令，交由中央處理器（CPU）及電腦中其他電子元件進行處理，   是現代作業系統中最基本的部分。不過嚴格而言它並不是電腦中必要的部分。因為直接對硬體操作是非常複雜的，所以內核通常提供一種硬體抽象的方法，來完成這些操作。
* **rootfs**

    也就是Root Fils System(根目錄系統)，根文件系統之所以在前面加一個”根“，說明它是加載其它文件系統的”根“。如果沒有這個根，其它的文件系統也就沒有辦法進行加載的。它包含系統引導和使其他文件系統得以掛載所必要的文件。根文件系統包括Linux啟動時所必須的目錄和關鍵性的文件。Linux啟動時，第一個必須掛載的是根文件系統；若系統不能從指定設備上掛載根文件系統，則系統會出錯而退出啟動。成功之後可以自動或手動掛載其他的文件系統。

####question
*    對於電腦硬體及軟體之間的詳細結構還不是很清楚，雖然有上網看了許多介紹的文章，但對於kernel、rootfs本質上究竟是什麼還是不太了解及背後如何撰寫出來的也完全不明白，只是對於基本作用有概念也知道對於操作系統時的關鍵地位。但尤其對於kernel我不了解他是如何聯繫硬體與軟體的？中間的詳細過程究竟是如何達到的我想還要等到教授解釋才能完全理解。

### login and configure network
####introduction
* **TFTP** 

    Trivial File Transfer Protocol(簡單文件傳輸協議)，小型文件傳輸協議非常簡單，通過少量存儲器就能輕鬆實現，所以TFTP被用於引導計算機，例如沒有大容量存儲器的路由器。
* **FTP大致簡介**

    文件傳輸協議。是為進行文件共用而設計的網際網路標準協議。也是Internet最早的應用層協議之一。這個協議用於主機間傳送文件，主機類型可以相同，也可以不同，還可以傳送不同類型的文件，如二進位文件、文本文件…等。FTP的工作情況：在進行文件傳輸時，FTP的客戶和伺服器之間要建立兩個連接：“控制連接”和“數據連接”。客戶端發起控制連接，伺服器端發起數據連接。在Internet中，許多公司、大學的主機上含有數量眾多的各種程式與文件，這是Internet的巨大與寶貴的信息資源，通過使用FTP服務，用戶就可以方便地訪問這些信息資源。

### demonstrate two different booting procedure
* **first**

   download kernel and ramdisk rootfs with tftp from the host and boot into the kernel with a ramfs partition residing in 
   DRAM. 
* **second**

    retrieve a kernel from micro SD card and boot with a file system also in micro SD (ext3 partition).

###參考資料
* http://baike.baidu.com/view/5356267.htm
* https://en.wikipedia.org/wiki/Booting
* https://en.wikipedia.org/wiki/Kermit_%28protocol%29
* https://en.wikipedia.org/wiki/Kernel_(operating_system)
* https://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol
* http://wiki.mbalib.com/zh-tw/%E6%96%87%E4%BB%B6%E4%BC%A0%E8%BE%93%E5%8D%8F%E8%AE%AE
