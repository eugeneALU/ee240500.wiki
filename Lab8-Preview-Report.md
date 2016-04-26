### Lab8 Preview Report

### Topic
* Linux device driver
* GPIO and I2C

## Linux device driver

* **introduction**
  * device driver:裝置驅動程式，用來操作或控制連接到電腦上的裝置。程式會提供一個軟體介面經由主機板上的匯流排（bus）或其它溝通子系統（subsystem）與硬體形成連接的機制，讓作業系統或其他程式在使用硬體時不需要知道硬體的細節。依據不同的電腦架構與作業系統差異平台驅動程式也會有所不同。
  * scull:Simple Character Utility for Loading Localities的簡寫，一種字元裝置驅動程式(char device driver)，讓使用者可把一塊記憶區當成字元裝置來使用，scull所驅動的目標裝置是一塊記憶區,但未提供任何實用功能，只展示核心與char driver之間軟體介面。
  * dmesg:分析核心產生的訊息。
  * printk:在 kernel 中運行，並向控制臺輸出顯示的函數。輸出的訊息具有日誌級別，當 printk 中的消息日誌級別小於當前控制台日誌級別時，printk 的信息就會在控制台上顯示。但無論當前控制台日誌級別是何值，通過 /proc/kmsg 或使用 dmesg(實驗方法)總能查看。
  * mknod:手動建立裝置檔案

* **Related parts of our lab**
   * 本次實驗目的就是在使用device driver，利用scull模擬出來的裝置來練習device driver介面。

* **Questions about the topic or our lab**
   * Q1：在實驗中使用mknod時有用到"c"這個參數上網查還有看到"b"，請問兩者各代表什麼意思？其中有提到"special files" and "block files"的意思及功能又是什麼？
   * Q2：雖然有看了關於"major number""minor number"的介紹但我還是不太懂，他們算是一種協定嗎？是每台電腦都一樣還是隨機給定的？
   * Q3：為何實驗中第一次給 "dmesg | tail -n 4" 只印出一行而第二次卻變成印出四行？我覺得應該都是要是四行吧。

##  GPIO and I2C

* **introduction**
  * GPIO:通用型之輸入輸出（General Purpose I/O),接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出(GPIO)。
  * I2C:積體電路匯流排(Inter-Integrated Circuit)一種串列通訊匯流排，只使用兩條雙向Open Drain(串列資料（SDA）及串列時脈（SCL））並利用電阻將電位上拉。

* **Related parts of our lab**
  * 利用GPIO連接 DIDO hardware module and Nitrogen6x，藉此來使用真正的device還有device driver(實驗最後以此來控制LED的亮暗)。

* **Questions about the topic or our lab**
   * Q1：實驗中提到的DIDO是什麼？
   * Q2: GPIO numbers功能是什麼，又為何是那樣算？gpio_bank、gpio_bit 又是做什麼用的，數值是隨意定義的還是有所規定？

## reference
* http://b8807053.pixnet.net/blog/post/164224092-printk%E7%B7%A8%E8%BC%AF
* http://www.suse.url.tw/sles10/lesson3.htm#48
* https://zh.wikipedia.org/zh-tw/%E9%A9%B1%E5%8A%A8%E7%A8%8B%E5%BA%8F
* https://zh.wikipedia.org/wiki/GPIO
* http://linux.vbird.org/linux_basic/redhat6.1/linux_06command.php
* http://linux.vbird.org/linux_basic/0230filesystem.php