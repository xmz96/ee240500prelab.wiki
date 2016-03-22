# Lab6 Preview Report 
### Topics
* Root file system build tools  

### Root file system build tools
* **Introduction**  
 嵌入式Linux中都需要構建rfs，Rfs是嵌入式系統的核心組成部分，而嵌入式系統的存儲容量十分有限。這時就需要使用Root file system build tools來簡化rfs的建立步驟，裁剪不必要的檔案或應用程式。我們要對應用程式進行編譯（交叉編譯）、包裝、測試，對生成的image文件進行配置，這時候就需要使用build system。如果沒有build system，每個應用程式都需要我們手動建立並手動配置，rfs也需要從頭開始創建，總之一切繁雜的工作都需要我們手動完成。build system可以自動建立一個包括kernel在內的target system，可以自動按照正確的順序下載、配置、編譯、安裝各個組件，並且可以很容易地修改、刪除某些配置，十分便捷。Build system用於建立完整的系統，向用戶提供一個有效的image文檔。常見的Root file system build tools有Yocto、Buildroot、OpenWrt.**Yocto Project**是一個開源的Project，2010年由 Linux Foundation開創。它包括用於定制嵌入式linux系統一系列的工具、模板、方法等,主要包含BitBake, the build engine、OpenEmbedded-Core, a set of base layers、Poky, the reference system。**Buildroot**通過交叉編譯建立linux系統，是一套簡單高效便捷的嵌入式開發環境，可以用来定制交叉编译器、rfs，把uboot，Linux kernel集成到Buildroot中一起编译。**OpenWrt**是一個基於linux內核的路由器作業系統，它的檔案系統是從零開始寫入的，容易修改，開發者不必每次修改后重新編譯，主要包括Linux kernel、util-linux、uClibc or musl、BusyBox這些組成部分。
* **Related parts of our lab**  
  本次實驗我們使用Yocto來定制rfs。首先通過git獲取Yocto的源代碼，Yocto會提供一個名為core-image-base的standard image，用於後面的build。設定build system得到setup-environment，然後呼叫bitbake，開始build。Build結束后即可獲得Yocto-built images，將修改后的kernel和rfs導入板子，然後添加一些套件，修改image文檔。最後連接板子來測試新的rfs.最後嘗試使用Yocto創建一個定制的layer。

* **Questions about the topic or our lab**  
 什麼是layer/sublayer?    