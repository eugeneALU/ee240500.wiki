# Lab11 Preview Report 
### Topics
* Short range and low power wireless protocols (e.g., zigbee)
* AT commands

### Short range and low power wireless protocols (e.g., zigbee)
* **Introduction**  
  * 低功耗無線傳輸：所耗能量極少，特別適用於物聯網時代各個裝置間的傳輸，因為需要傳輸的資料相對少，因此低傳輸速度即可應付且這樣也可大大減低充電、換電池等獲取能量的麻煩過程。除了這次實驗中的Zigbee外，還有低功耗藍牙(BLE)、RFID、NFC、ANT Wireless等。
  * ZigBee：通訊協定。低速短距離的傳輸，雖然低速但低功耗、低成本、低複雜度、連線簡易、支援多網路節點及多種網路架構。
  * 網路架構：又稱topology。ZigBee支援點對點（point-to-point）、單點對多點（point-to-multipoint）或者星狀（star）以及網狀（Mesh）架構，而在一個網路架構中每個網路設備都稱作一個「節點」。
  * XBee：實驗中使用的設備，基本上就是支援ZigBee通訊協定的設備。

* **Related parts of our lab** 
  * 接上XBee，在各種不同裝置(板子或是主機)下實驗操作。

* **Questions about the topic or our lab**
  * Q1:實驗中的range test是在試驗什麼？看網頁上的說明看不懂。

### AT commands
* **Introduction**  
  * AT commands:海斯命令集(Hayes command set)。原本是為了海斯智慧300數據機所開發的命令語言。由許多短的字串組成長的命令，用於代表撥號、掛號以及改變通訊參數的動作。大部分的數據機都跟隨海斯命令集所制定的規則。AT命令並非透過無線傳輸，而是模組(XBee)的TxD和RxD接腳。因此，我們還需要一個USB轉TTL的介面才能連接電腦來設定它。另外，AT command沒有統一規定所以需要參照說明書來使用。

* **Related parts of our lab**  
  * 利用AT command設定XBee來讓教室裡的所有XBee不會互相影響。

* **Questions about the topic or our lab**
  * Q1:在步驟中(PDF裡)輸入"+++"並等待一段時間的用意為何？
  * Q2：在使用AT command裡面有一步驟是察看即改變"channel"(ATCH),"channel"跟"ML,DL"這種ADDRESS哪裡不同？channel是在調整什麼？

### Reference
* http://swf.com.tw/?p=767
* https://zh.wikipedia.org/wiki/ZigBee
* https://en.wikipedia.org/wiki/XBee
* http://www.digitimes.com.tw/tw/dt/n/shwnws.asp?CnlID=13&Cat=10&id=427965
* http://swf.com.tw/?p=335
* https://en.wikipedia.org/wiki/Hayes_command_set
* http://read-and-thinking.blogspot.tw/2010/03/at-command.html