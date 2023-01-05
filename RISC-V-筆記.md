# 從 RISC-V 處理器到 UNIX 作業系統 的閱讀心得

***
## RISC-V 是甚麼 ?
我個人簡單來說就是，cpu的架構裡擁有一個指令集架構，也就是專屬於電腦的機器語言，也能說是電腦看得懂的語言，RISC就是屬於cpu指令集架構的架構之一，而RISC-V就是RISC架構的指令集，以下為個人繪製概念圖

![](https://github.com/ali1234-56/co111a/blob/main/cpu%E6%8C%87%E4%BB%A4.png)
\
cpu的指令集架構分為 **複雜指令集 CISC 架構** 與 **精簡指令集 RISC 架構**
![](https://i.imgur.com/MRoAUvr.png)
## 為甚麼使用 RISC-V ?
我看完老師給的內容，以及尋閱大量關於 RISC-V 的內容，我發現了以下這些優點
* **開放原始碼硬體的授權**
> 1. RISC-V基金會所託管、維護的完全開放的指令集，任何人都可以任意使用
> 2. 對於大學老師授課的《計算機結構、系統程式、作業系統、嵌入式系統》教材而言，不會受到商用處理器架構不斷修修改改，導致教材不斷過時的問題
* **指令集精簡**
> 1. 現在的趨勢來看，我們希望 CPU 算得愈快愈好，因此指令集要愈精簡愈好，而 RISC-V 就是設計更為精簡的 RISC 指令集。因為現在 CPU 已經算得很快了，要讓它更快的成本要比以前更多，為了讓同一代 CPU 能用更久，RISC-V是一個很好的選擇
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
> 2. 預留了客製指令的擴充空間（custom instructions），可以根據不同需求做出相對應設計。這點在 x86 和 Arm 處理  器中幾乎做不到，如果需要加強某些特定的功能，價格也會隨之上升。
* **安全性保證**
> 1. 採用封閉式架構平台，所以開發者看不到原程式碼，所以無法了解電路設計細節
> 2. RISC-V的用戶可以查看所有細節，可以全面檢查每一行程式碼以確定系統的安全，甚至根據要求定制化自己的安全      模塊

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

###  RV32I 為最基本的指令集 ，指令表如下表
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/rv32i1.png)
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/rv32i2.png)
### RV32IM 代表 32 位元含乘除法的指令集 (RV32IM = RV32I + RV32M)
![](https://pic2.zhimg.com/80/v2-261c5f7626df0189f780baf59f2e7815_1440w.webp)

###  RISC-V 全部指令目前狀態
![](https://github.com/ali1234-56/co111a/blob/main/%E6%8C%87%E4%BB%A4%E7%8B%80%E6%85%8B.PNG)

## RISC-V 指令格式
指令格式是使用二進制編碼的表示結構，正常一條指令區分成操作碼和地址碼\
\
![](https://img-blog.csdnimg.cn/161792b5208c405ea73adcacc77ed9db.png#pic_center)\
### 1. 操作碼
操作指令的屬性功能和執行指令類型，操作數對應的二進制位數決定了計算機能實現的最大指令數\
\
例如,操作碼是 7 位的二進制碼，計算機能夠實現的最大指令數目是 128（2^7）。操作碼根據二進制位數是否具有可變性將其細分為固定長度和可變長度兩種。

### 2. 地址碼
* **零地址碼**\
![](https://img-blog.csdnimg.cn/169e9df7e8e343bb8efc6bfd04a3cea1.png#pic_center)\
零地址碼只有一個操作碼而沒有地址碼，所以無須先設置對應的操作碼，像是空操作、停機等指令

* **一地址碼**\
![](https://img-blog.csdnimg.cn/08eb7972d7cd406aafd9bb2937ae115d.png#pic_center)\
一地址碼擁有一個存儲操作數的地址像rs1，也是最終處理結果的保存地址，也被稱為單操作數指令

* **二地址碼**\
![](https://img-blog.csdnimg.cn/bff432f4e41742ce8682af216170fa44.png#pic_center)\
二地址碼也被稱作雙操作數指令，屬於當前計算機系統應用最廣泛的\
rs1 表示源操作數地址和最終處理結果的存儲目的地址，rs2 表示另外一個源操作數地址。

* **三地址碼**\
![](https://img-blog.csdnimg.cn/a9232f157a8c4b44a2983ec46530e16a.png#pic_center)\
三地址碼擁有三個地址存放操作數\
rs1 代表源操作數地址，rs2 代表另外一個源操作數地址，rd 代表目的操作數地址即存放處理結果的地址

## * 三地址碼與前幾碼不同，操作數地址即存放處理結果的地方不是rs1而是rd

### **RISC-V 指令格式是一個典型的三操作數，7 位操作碼的指令格式。 RISC-V 指令集具有六種基本指令格式**
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/riscv_format32_2.png)

* 其中 opcode 表示 7 位指令操作碼，其作用是區分不同的指令
* funct3 表示 3 位 的功能碼，funct7 表示 7 位的功能碼，它們可以輔助區分不同種類的指令
* rs1 和 rs2 表示兩個 5 位的源寄存器
* rd 是 5 位的目的寄存器，指令運算的結果就存儲 rd 中
* imm 代表不同長度的立即數，可直接作為操作數使用

## RISC-V的壓縮指令集
雖然risc-v並不是太注重在商業競爭力上，不過在這方面還是有支援的壓縮模式 RV32C ，其中就有很多指令可以被壓縮表達為16位元模式
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/riscv_format.png)
### * 尾部兩位不是 aa 的話 屬於 16bit 指令
### * 根據 16bit 指令 aa的前三位不是 bbb 的話 變為 32bit 指令
### * 此外，為了壓縮至 16bit，除了縮減立即值 imm 的長度之外，也將 rd/rs1 用同一個欄位表示，這代表 rd/rs1 必       須是同一個暫存器。

## RISC-V的浮點指令集
**浮點指令集分有兩大塊**
> **單精度 float (32 位元浮點數)*
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/rv32f.png)
> **雙精度 double (64 位元浮點數)*
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/rv32d.png)

## RISC-V的原子指令集
 原子指令集也就是 RV32A，圖中可以看到前兩列為一組稱作 **LR/SC 指令** ，剩下的都是 **AMO 指令**
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/rv32a.png)

### LR/SC 指令
* LR 指令是 Load Reserved 的縮寫，屬於**讀取保留**
> * LR 指令是從內存地址 rs1 中加載內容到 rd 寄存器。然後在 rs1 對應地址上設置保留標記
* SC 指令是 Store Conditional 的縮寫，屬於**條件存儲**
> * sc 指令在把 rs2 值寫到 rs1 地址之前，會先判斷 rs1 內存地址是否有設置保留標記，如果設置了，則把 rs2 值正常寫入到 rs1 內存地址裡，並把 rd 寄存器設置成 0
>*  如果 rs1 內存地址沒有設置保留標記，則不保存，並把 rd 寄存器設置成 1 表示保存失敗。不管成功還是失敗，sc 指令都會把當前 hart 保留的所有保留標記全部清除

### AMO 指令
* AMO 是 Atomic Memory Operation 的縮寫，和 LR/SC 指令類似，所有的 AMO 指令都要求 rs1 寄存器的地址是按寬帶對齊的，否則會觸發異常。
\
![](https://pic4.zhimg.com/80/v2-e045fc946081eb6ff1768805b9dbe53b_720w.webp)

## RISC-V的假指令
\
雖然指令集內容的精簡是RISC-V的優點，不過相對的，其他處理器所具備的指令讓RISC-V不見得能相呼對應\
\
所以創造出 **假指令** 讓 RISC-V也能寫出這樣的指令 (**我感覺 RISC-V 和 假指令的關係就和機械語言和程式語言一樣**)
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/pseudo1.png)

# 本章心得結語
## 一開始就對 RISC-V 感到疑惑，心想著從來都沒有聽說過這個語言，深入了解後才知道cpu還有不同架構的設計語言，還有一開始也把 RISC 架構 跟 RISC-V 混再一起 ，弄清楚後也更明白整個架構，也畫了張圖

## 再來就是了解 RISC-V 的優點後，對我們這些學生而言也能簡易的設計出芯片

## 最後就是雖然只能大概了解 RISC-V 的許多 暫存器或指令的功能 ，但以後如果能有多的時間，我也想了解更多並親自實作看看
## 參考資料
* 老師寫的https://github.com/riscv2os/riscv2os/wiki/riscvOverview
* https://zh.wikipedia.org/wiki/RISC-V
* https://blog.csdn.net/qq_39507748/article/details/120150936
* https://blog.csdn.net/weixin_43914889/article/details/106108377
* https://zhuanlan.zhihu.com/p/467648512
* https://zhuanlan.zhihu.com/p/489679551
* https://weikaiwei.com/riscv/riscv-1/