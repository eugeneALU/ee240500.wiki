# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains
* CMake

### Cross-compiler tool chains
* **Introduction**  

    cross-compiler(交叉編譯器)：交叉編譯是嵌入式開發過程中的一項重要技術，它的主要特徵是某機器中執行的程序代碼 不是在本機編譯生成，而是由另一台機器編譯生成，一般把前者稱為目標機，後者稱為主機。採用交叉編譯的主要原因在於，多數嵌入式目標系統不能提供足夠的資源供編譯過程使用，因而只好將編譯工程轉移到高性能的主機中進行。
 
    menuconfig： menu+config。圖性化介面的 configure 模式，可以依照預先設定好的分類來尋找需要調整的項目。在打入 make menuconfig 後，就可以看到圖性化的選單。直接讓使用者選擇kernel要被compile的功能，
 
* **Related parts of our lab**  

     在這實驗中，會安裝ARM GCC以這個來作為cross-compiler，並以此compiler來執行接下來的實驗步驟(compile及執行範例程式helloworld)。也就是雖然是在主機是compile的但是是在board上執行的。另外，也會編輯kernel然後自訂名稱，讓後面繼續執行時可以確定有沒有執行到新的kernel。
 
* **Questions about the topic or our lab**

    1.在1-2(ARM GCC installation)的步驟中，有提到"hard-float"及後面提到的"soft-float"但對於兩者的意思不是很了解。

    2.同樣在1-2步驟中，最一開始我們不用做的步驟中的最後一項--Please use the second option in the following (Per user setup)，為何要挑這個，那三步驟各有何優劣嗎？


### CMake
* **Introduction**  

    CMake：CMake 為「cross platform make」的縮寫，是開放原始碼的跨平台的自動化建置系統。Cmake用組態檔控制建構過程（build process）的方式並不直接建構出最終的軟體，而是產生標準的建構檔（如Unix的Makefile或Windows Visual C++的projects/workspaces），然後再依一般的建構方式使用。
   
    OpenCV：Open Source Computer Vision Library，是一個跨平台的電腦視覺庫。用於開發圖像處理、電腦視覺以及模式識別程式。

* **Related parts of our lab**  

    在實驗中會製作新的root file system，讓新的roofts還有OpenCV，並且利用CMake來cross-compiling。並在board上執行OpenCV的example。

* **Questions about the topic or our lab**

    1.上網查了很多關於CMake的知識，但我還是不懂它到底是甚麼，雖然LAB介紹裡有說是拿來"cross-platform compiling and test programs"，但我不懂何謂「用組態檔控制建構過程」，另外我上網查還有看到屬於它的語法，運算子、流程控制、變數...等介紹，但它不是一個工具程式嗎？如它的名子它不是一個「建置系統」嗎？我不理解這與「軟體開發工具」究竟有何異同，是只是別名嗎？還是還有其他差異。
   
    2.在1-4(Modify Root Filesystem)實驗步驟中有提到"disk image file"，這跟平常所聽見的 image file 有何不同，中文上是叫「映像檔」嗎？

### reference 
* http://leoncproblems.blogspot.tw/2014/12/linux-kernel-arm.html
* http://blog.xuite.net/csiewap/cc/20701901-%E5%BB%BA%E7%AB%8B%E9%87%9D%E5%B0%8Darm-linux%E7%9A%84%E4%BA%A4%E5%8F%89%E7%B7%A8%E8%AD%AF%E7%92%B0%E5%A2%83
* http://blog.xuite.net/maxkerr/blog/19123624-Ubuntu+-+%E5%BB%BA%E7%AB%8B+ARM+Toolchain+(Cross+Compiler)
* http://dot-dev.blogspot.tw/?view=classic
* https://zh.wikibooks.org/wiki/CMake_%E5%85%A5%E9%96%80
* http://opencsl.openfoundry.org/Lab02_kernel.rst.html
 