# 從 RISC-V 處理器到 UNIX 作業系統 的閱讀心得

***

## 為甚麼使用 RISC-V ?
我看完老師給的內容，以及尋閱大量關於 RISC-V 的內容，我發現了以下這些優點
* **開放原始碼硬體的授權**
> 1. RISC-V基金會所託管、維護的完全開放的指令集，任何人都可以任意使用
> 2. 對於大學老師授課的《計算機結構、系統程式、作業系統、嵌入式系統》教材而言，不會受到商用處理器架構不斷修修改改，導致教材不斷過時的問題
* **資源豐富**
> 1. 開發的網站提供完整的開發支援，包含架構文件、編譯器、軟體開發工具 
>>RISC-V 官網 -- https://riscv.org/ \
>>軟體 -- https://riscv.org/exchange/software/ \
>>開發板 -- https://riscv.org/exchange/ \
>>處理器原始碼 -- https://riscv.org/exchange/cores-socs/ \
>>技術手冊 -- https://riscv.org/technical/specifications/
* **低成本製造**
> 1. 前面寫到因為原始碼硬體的免費授權，所以在設計、製造和銷售RISC-V芯片和軟件上都無需購買架構許可證
> 2. 模塊化的方式，可以透過組裝，客製化成專用於某項應用的處理器 
* **低功耗和低面積**
> 1. 電路複雜度減低，具有優勢
> 2. 大部分的芯片在cpu的耗能非常高，導致整個續航能力下降，而 RISC-V 適合高效設計實現，加上全部 RISC-V指令不超過50個，因此內核面積更小，所以相對功耗較低，藉而實現低耗能實現高效的AI元件運行
* **靈活彈性的擴展功能**
> 1. RISC-V能以模塊化的方式將不同部位串在一起，透過統一的架構滿足各種不同的應用
> 2. 
* **安全性保證**
> 1. 採用封閉式架構平台，所以開發者看不到原程式碼，所以無法了解電路設計細節
> 2. RISC-V的用戶可以查看所有細節，可以全面檢查每一行程式碼以確定系統的安全，甚至根據要求定制化自己的安全       模塊

***

## RISC-V 的暫存器
**暫存器分有兩大塊，且基本暫存器也還有區分**
> **基本暫存器**
>>* t1-t6 (temporaries) 都是臨時變數暫存器
>>* a0-a7 為參數暫存器 (arguments)
>>* s0-s11 則是 Saved Registers
>>* PC (Program Counter)，不過這個暫存器特別的是，它屬於獨立的暫存器，一般指令無法存取，想要讀取 PC 得用 auipc 這樣的特殊指令 

> **控制暫存器**
### 基本暫存器
RISC-V 處理器內含 32 個整數暫存器，x0到x31，如果加上浮點數的話則再加上 32 個浮點暫存器\
![](https://camo.githubusercontent.com/783a702635967dc0e54c4e20be1a910548a64c222c75096b0fcef75d0f35da33/68747470733a2f2f692e696d6775722e636f6d2f66436551386e412e706e67)
* Return Address : 存放函式執行結束時需要返回的記憶體地址 (被呼叫函式 (Callee) 回到呼叫函式 (Caller) )，當一個函式執行結束並且回傳時，便會回到此暫存器所存放的記憶體地址，而這個暫存器又會被稱為 Caller Saver。
* Thread pointer : 在 xv6 中會包含 Thread ID。
* Global pointer : 由編譯器使用，裡面的值設置之後基本上就不再進行更動了，用來存取一些全域或是區域變數，用來增進效能。
* Callee-Saved : 函式呼叫時不可以修改此暫存器的值，如果需要使用到這一些暫存器，需要先將其內容的值儲存起來才可以使用，並且在函式結束前，需要復原原先的值，反之則為 Caller-Saved。
### 控制暫存器
叫做 CSR 暫存器 ， 可以透過讀取 time 得到目前的時間值\
\
![](https://scontent.xx.fbcdn.net/v/t1.15752-9/321778242_550887263734325_3741757779417087536_n.png?stp=dst-png_p206x206&_nc_cat=100&ccb=1-7&_nc_sid=aee45a&_nc_ohc=4vERy-90XWgAX_ERUde&_nc_oc=AQkW2m6-QJhf4XQf6zvH-MhWiTTprH5ZUGBazpmpsc4tATxwa69pOIxDqJn02xKm2mGKFEP9MEodog9gxEQflRNh&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AdR42cXGabb5Tgsb1pMApOCqgj3907vzf6feLHyXrdg0wA&oe=63D68BB3)

## RISC-V 指令集

* **RV32I：基础整数指令集 (固定不變了)**
* **RV32M：乘法和除法**
* **RV32F：單精度浮点操作（和 RV32D:雙精度浮點操作）**
* **RV32A：原子操作**
* **RV32C：可选的压缩扩展 (對應 32 位元的 RV32G)**
* **RV32B：基本擴展。**
* **RV32V：向量扩展（SIMD）指令**
* **RV64G：RISC-V 的 64 位地址版本。**
* \
![](https://github.com/ali1234-56/co111a/blob/main/%E6%8C%87%E4%BB%A4%E9%9B%86.PNG)

###  RV32IM 代表 32 位元含乘除法的指令集 (RV32IM = RV32I + RV32M)
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/rv32i1.png)
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/rv32i2.png)

###  RISC-V 狀態
![](https://github.com/ali1234-56/co111a/blob/main/%E6%8C%87%E4%BB%A4%E7%8B%80%E6%85%8B.PNG)

