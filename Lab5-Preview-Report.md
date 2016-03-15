# Lab5 Preview Report 
### Topics
* Accelerometers
* Web framework like ruby on rails, django, etc.

### Accelerometers
* **Introduction**  
    測量加速度的裝置。相對於遠距感測的裝置，它測量的是自身的運動。
* **Related parts of our lab**  
    用板子從FRDM-KL25Z上的3軸加速器上取得資料，利用提供的C file來收集還有傳輸資料。利用另一個檔案在網路上即時更新圖表，顯示出加速計測到的變化。

* **Questions about the topic or our lab**
 

###  Web framework like ruby on rails, django, etc.
* **Introduction**  
    
    * Telnet：遠端連線伺服器。透過網路連接到目標主機，並且可以對這台主機做出修改設定...等，但傳輸過程中以「明碼」傳輸，十分不安全。

    * SSH(Secure SHell protocol)：與Telent很像，只是在連線傳輸的過程中，多了將封包加密的技術，以確保傳輸過程的資料安全性。
    
    *AJAX：

* **Related parts of our lab**  
    利用SSH來連接板子，這樣就不用再透過kermit(RS-232)來連接板子。

* **Questions about the topic or our lab**

###參考資料
* http://linux.vbird.org/linux_server/0310telnetssh.php#remote_access_what