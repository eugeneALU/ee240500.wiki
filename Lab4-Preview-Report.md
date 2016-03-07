#Lab 4 NFS root for embedded development
### Topics
* Network file systems (do not limited to NFS only)

### Introduce 
* **NFS**

    Network File System。功能就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)，NFS 伺服器可以讓你的 PC 來將網路遠端的 NFS 伺服器分享的目錄，掛載到本地端的機器當中，在本地端的機器看起來，那個遠端主機的目錄就好像是自己的一個磁碟分割槽一樣。
* **DHCP**

    Dynamic Host Configuration Protocol。自動的將網路參數正確的分配給網域中的每台電腦， 讓用戶端的電腦可以在開機的時候就立即自動的設定好網路的參數值，這些參數值可以包括了 IP、netmask、network、gateway 與 DNS 的位址等等。如此一來，只要注意到這一部提供網路參數的主機有沒有壞掉就好。不需要一一檢查網域中的每台電腦。
* **Related parts of our lab**  

    利用NFC的功能，透過網路從主機上取得開機所需檔案，也利用這方法來控制網路攝影機或板子上的鏡頭。

* **Questions about the topic or our lab**

    1.在NFC中檔案應該有真正下載到板子上吧？因為他有mount這個指令，但是在關機後或網路不見了，檔案是不是也就不見了，要不然只要網路開機一次之後不就都不需要網路了？但是我這邊跟TFTP有點混淆，當然兩者名稱、技術、方法不同，但不是都用來傳輸檔案，兩者之間功能上有何不同？
    
    2.在1.4測試NFS時建立一個空檔案，但為何是使用 "touch"不能用 "mkdir"嗎？

    3.在1.2的最後，是把/mnt/rfs(主機) mount 到 /mnt/arm_root(板子)，所以在主機上建立新資料夾"ell"並編譯 helloworld.c 在板子上才會出現在/mnt/arm_root/ell之下，但為何在1.4裡/mnt/rfs(主機)又變成板子的 root directory(所以檔案才會變成出現在/ell) ,NFS exports是做什麼的？為何mount的結果會不一樣？

### 參考資料
* http://linux.vbird.org/linux_server/0330nfs.php
* http://paching.myweb.hinet.net/lesson15.htm
* https://zh.wikipedia.org/zh-tw/%E7%BD%91%E7%BB%9C%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F
* https://zh.wikipedia.org/zh-tw/%E5%8A%A8%E6%80%81%E4%B8%BB%E6%9C%BA%E8%AE%BE%E7%BD%AE%E5%8D%8F%E8%AE%AE
