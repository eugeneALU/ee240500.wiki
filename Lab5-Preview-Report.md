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
  
    1.量測到資料只能用線路傳送嗎?還是能用其他方式(EX：無線傳輸)來傳送給電腦嗎？ 

###  Web framework like ruby on rails, django, etc.
* **Introduction**  
    
    * Telnet：遠端連線伺服器。透過網路連接到目標主機，並且可以對這台主機做出修改設定...等，但傳輸過程中以「明碼」傳輸，十分不安全。

    * SSH(Secure SHell protocol)：與Telent很像，只是在連線傳輸的過程中，多了將封包加密的技術，以確保傳輸過程的資料安全性。
    
    * AJAX(Asynchronous JavaScript and XML)：僅向伺服器傳送並取回必須的資料，並在用戶端採用JavaScript處理來自伺服器的回應。因為在伺服器和瀏覽器之間交換的資料大量減少（大約只有原來的5%),伺服器回應更快了。同時，很多的處理工作可以在發出請求的用戶端機器上完成，因此Web伺服器的負荷也減少了。

* **Related parts of our lab**  
    利用SSH來連接板子，這樣就不用再透過kermit(RS-232)來連接板子。

* **Questions about the topic or our lab**
   
    1.利用這種傳輸的方式時間上的延遲會很久嗎？因為上次的實驗中網路相機延遲時間很久？這次的方式不會有類似的延遲嗎？

###參考資料
* http://linux.vbird.org/linux_server/0310telnetssh.php#remote_access_what
* https://zh.wikipedia.org/zh-tw/AJAX
* https://zh.wikipedia.org/wiki/Telnet
* https://zh.wikipedia.org/zh-tw/Secure_Shell
