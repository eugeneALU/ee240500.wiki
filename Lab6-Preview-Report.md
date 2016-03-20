### Lab6 Preview Report

### Topic
* Root file system build tools (do not limited to Linux or Yocto)

## Root file system build tools (do not limited to Linux or Yocto)

* **introduction**

  * Yocto：a project that the goal is to produce tools and processes that will enable the creation of Linux distributions for embedded software that are independent of the underlying architecture of the embedded software itself.The project offers different featured images which are configurable and customisable by the end user.
  * BitBake：一種軟體組建自動化工具程式，以Python語言實作。功能類似於make，特別針對於嵌入式Linux交叉編譯器環境所設計研發。目前屬於Yocto(與OpenEmbedded)計劃之下。
  * BSP：board support package，實作特定的支援程式碼讓目標板子來符合所給的作業系統，通常會與 bootloader 一起建置。

* **Related parts of our lab**

    利用Yocto提供的檔案來建置新的root file system，還有學習加入新的package。

* **Questions about the topic or our lab**

   * Q1：提到Git時有提到""distributed revision control",請問這是什麼概念？雖然我有看到相關介紹但還是不太了解跟我另外查到的"Centralized Version Control"有何不同？
   * Q2：LAB步驟裡有提到"uImage-imx6q-nitrogen6x.dtb is the device tree blob"，什麼是device tree blob？我發現這個檔案從一開始做kernel就有了只是我一直沒注意到，我一直以為只是kernel其中一部份沒有其他特別的。
   * Q3：實驗最後一步驟" Create a custom layer"，這部分是在做什麼？看起來跟在新的rfs下新增檔案差不多，但我不懂原理，也不懂為何這是一項Yocto重要的功能。

## reference
* https://en.wikipedia.org/wiki/Yocto_Project
* https://en.wikipedia.org/wiki/Git_%28software%29
* https://en.wikipedia.org/wiki/Board_support_package
* https://zh.wikipedia.org/zh-tw/BitBake
* http://nathan-inlinux.blogspot.tw/2013/05/repo.html
* http://imxcv.blogspot.tw/2014/02/building-opencv-24x-for-freescales-imx6.html