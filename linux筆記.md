此篇筆記參考:
chatgpt、Centos7.3建置、管理與私服器架設實戰
***
https://www.mropengate.com/2015/08/linux-linux.html
***
https://blog.gtwang.org/linux/unix-linux-find-command-examples/


# Linux 作業系統 歷史與發展簡介
## Linux 簡介

Linux 是一個自由和開放源碼的操作系統，它是基於 UNIX 的設計理念和架構。Linux 的核心由芬蘭計算機科學家 Linus Torvalds 在 1991 年首次發佈。它是一個非常受歡迎的操作系統，被廣泛用於伺服器、桌面電腦、移動設備和嵌入式系統等領域。

以下是 Linux 的一些主要特點和優勢：

1. 開放源碼：Linux 的核心是開放源碼的，這意味著任何人都可以查看、修改和分發代碼。這使得 Linux 社區能夠快速修復漏洞、增加新功能並提供支援。

2. 自定義和可配置性：Linux 提供了高度的自定義性和可配置性。使用者可以根據自己的需求和喜好定制操作系統，從而創建一個完全個人化的環境。

3. 多用戶和多任務：Linux 支援多用戶和多任務的運行。這意味著多個使用者可以同時使用一台電腦，而且可以在同一時間執行多個應用程序。

4. 穩定和安全：Linux 以其穩定性和安全性聞名。由於開放源碼的特性，許多開發者能夠參與審查和改進代碼，以確保操作系統的穩定性和安全性。

5. 跨平台：Linux 可以運行在各種硬體平台上，包括個人電腦、伺服器、嵌入式系統和移動設備。這使得它成為一個非常靈活且廣泛應用的操作系統。

6. 大量的軟體支援：Linux 生態系統提供了豐富的軟體支援。有許多開源軟體和應用程序可以在 Linux 上運行，包括網頁瀏覽器、辦公套件、圖形設計工具、多媒體播放器等。

7. 社區支援：Linux 社區非常活躍，有許多網絡論壇、郵件列表和聊天室可供使用者尋求幫助和交流。

***


## Linux的起源與歷史

Linux 的起源可以追溯到 1991 年，當時芬蘭計算機科學家 Linus Torvalds 在赫爾辛基大學就讀期間開始開發一個新的操作系統。他的目標是建立一個能在個人電腦上運行的 UNIX-like 系統。

Torvalds 在這個新操作系統的開發過程中參考了 MINIX，這是一個小型的 UNIX-like 系統，由安德魯·S·坦尼謝夫（Andrew S. Tanenbaum）開發，用於教學目的。然而，Torvalds 想要一個更強大和自由的操作系統，他決定自己開發一個。

於是，他在 1991 年 8 月 25 日發佈了第一個 Linux 核心的版本，並將其發布到互聯網上供其他人使用和貢獻。這個版本只包含了操作系統的核心功能，並需要進一步的開發和補充。

隨著時間的推移，Linux 核心的發展引起了廣大開發者的興趣和參與。這個開放的開發模型使得任何人都可以查看和修改代碼，並將改進的版本貢獻回社區。這種合作的方式促進了 Linux 的快速發展和不斷改進。

同時，許多開源軟體開發者也開始為 Linux 開發應用程序和工具，進一步豐富了 Linux 的生態系統。這些軟體包括 GNU 工具套件、X Window System、Apache 網頁伺服器等。

Linux 的成功在很大程度上歸功於其開放源碼的特性、穩定性和安全性。它成為了許多伺服器、超級計算機和企業系統的首選操作系統。同時，它也在桌面電腦和移動設備上獲得了一定的市場份額。

到目前為止，Linux 已經發展成為一個龐大的社區項目，有數千個貢獻者和開發者參與其中。許多不同的 Linux 發行版（如 Ubuntu、Fedora、Debian、CentOS 等）提供了對 Linux 的包裝和發布，以滿足不同用戶的需求。

# linux操作
Ctrl + A >>> 移到最前
Ctrl + E >>> 移到最後
Ctrl + C >>> 中斷執行
Ctrl + Z >>> 暫停執行
Alt + D >>> 整行刪除
Tab >>> 補齊檔名 (檔名相同時，再按一下可列出挑選)
Ctrl + Alt + F1~F6 >>> 切換虛擬終端

***

超級使用者su
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/b1e76294-0452-45fd-93b1-7e38b80abbe6)

***

ifconfig
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/15350675-5ea4-43a9-8037-9e1d0cc2ca0a)

***
顯示當前工作目錄
[user@localhost ~]$ pwd
/home/user

***
切換目錄(Change directory)
[user@localhost ~]$ cd /要換到的目錄
[user@localhost ~]$ cd /tmp
[user@localhost ~]$ cd /~ (家目錄)
[user@localhost ~]$ cd - (上一個路徑)

***
執行當前目錄下的檔案
[user@localhost ~]$ ./檔案

***
顯示當前檔案目錄(list)
[user@localhost ~]$ ls

***
清除頁面
[user@localhost ~]$ clear

***
重開機
[user@localhost ~]$ reboot

***
產生新檔案/更新時間戳記
[user@localhost ~]$ touch a.txt

***
改變檔案模式 (+x:賦予可執行的權限)
[user@localhost ~]$ chmod +x 檔案

***
Dump message ( | : pipe ; 前者的輸出，後者的輸入)
[root@localhost user]# dmesg | more

***
更改主機名稱
[root@localhost user]# hostnamectl set-hostname centos7-2
[root@localhost user]# bash
[root@centos7-2 user]#

***
# 檔案管理
## 在 Linux 中，你可以使用多種命令和工具來進行檔案管理。以下是一些常用的檔案管理操作：
### ls 命令列出目前目錄中的檔案和目錄。
ls 會列出所有檔案和目錄，ls -l 會以詳細格式顯示檔案資訊，ls -a 會顯示隱藏的檔案和目錄。
***
### 切換目錄：使用 cd 命令可以切換工作目錄到指定的目錄。
ex:cd /path/to/directory 會將工作目錄切換到 /path/to/directory。
***
### 創建目錄：使用 mkdir 命令可以創建新的目錄。
mkdir mydir 會在目前目錄中創建名為 mydir 的目錄。
***
### 刪除檔案和目錄：使用 rm 命令可以刪除指定的檔案或目錄。
rm myfile.txt 會刪除名為 myfile.txt 的檔案，rm -r mydir 會刪除名為 mydir 的目錄及其內容。
***
### 移動和重新命名檔案：使用 mv 命令可以移動檔案或將其重新命名。
mv myfile.txt /path/to/destination 會將 myfile.txt 移動到指定目錄中，mv oldname.txt newname.txt 會將 oldname.txt 重新命名為 newname.txt。
***
### 複製檔案和目錄：使用 cp 命令可以複製檔案或目錄。
cp myfile.txt /path/to/destination 會將 myfile.txt 複製到指定目錄中，cp -r mydir /path/to/destination 會複製 mydir 目錄及其內容到指定目錄中。
***
### 查找檔案：使用 find 命令可以根據指定的條件查找檔案。
find /path/to/search -name myfile.txt 會在 /path/to/search 目錄下查找名為 myfile.txt 的檔案。
***
# 進階檔案管理
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/15742560-6dad-4e27-b2b6-2b490ca4b5ba)
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/70881839-8e50-4db2-8091-83dc42753b66)

# 硬體設備管理
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/6f7ce64d-187f-4736-ad97-8729742a0e27)

# 使用者帳號管理
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/ce7e1f30-e4d1-457d-ac0a-607d539375b6)
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/4c19ebe3-a625-400d-bfce-6907d78b9548)
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/ee6cea79-8481-49bd-997f-17d0a82c2877)

# 系統行程管理
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/0db462f5-9b49-44ee-99e8-ac9b74da1716)
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/f61cdce0-ab25-4a44-905c-fc1b35105cea)
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/5466ea3e-91fc-4aea-bd26-08434db68406)

# 系統管理工作
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/4f887a8d-b7be-4fb8-9905-f2e6108aec71)
![image](https://github.com/guangbo1110105228/sp111b/assets/113079532/b7c7221e-c6f7-4e1d-b8a3-0402bbe99327)






















