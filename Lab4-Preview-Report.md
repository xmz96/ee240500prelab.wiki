# Lab4 Preview Report 
### Topics
* Network file systems

### Network file systems

* **Introduction**  
 NFS(Network FileSystem)最早之前是由Sun這家公司所發展出來的。它允許網路中的計算機之間通過TCP/IP網絡共享資源，最大的功能就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)。所以也可以簡單的將他看做是一個檔案伺服器 (file server) 。這個NFS伺服器可以讓你的PC來將網路遠端的NFS伺服器分享的目錄掛載到本地端的機器當中，使用十分便利。
* **Related parts of our lab**  
 在本次實驗中，我們首先在Ubuntu中安裝并設定NFS server，然後對板子的kernel進行再編譯，目的是使板子成為NFS client以掛載NFS server所分享的檔案。接下來將NFS exports掛載到板子上，在Ubuntu上交叉編譯helloworld.c并在板子上執行。然後通過U-boot將NFS directory作為板子的根文件系統。上述所有設定完成后即可將NFS導入板子，并在板子上執行1.2中交叉編譯後的程式helloworld_arm。最後，我們使用gstreamer控制板子上的攝像頭，驗證我們的實驗成果。
* **Questions about the topic or our lab**
   暫時沒有問題。
  