# CSR 暫存器

前面有寫到 RISC-V 擁有眾多暫存器，而 CSR 暫存器 也是個比較特別的暫存器，用於配置或是紀錄處理器的運作狀況，
以下這些就是 RISC-V 架構中 與中斷、異常有關的暫存器。

* 
> * mtvec 當進入異常時， PC (Program counter) 會進入 mtvec 所指向的地址並繼續運行。
> * mcause 紀載異常的原因
> * mtval 紀載異常訊息
> * mepc 進入異常前 PC 所指向的地址。若異常處理完畢， Program counter 可以讀取該位址並繼續執行。
> * mstatus 進入異常時，硬體會更新 mstatus 寄存器的某些域值。
> * mie 決定中斷是否被處理。
> * mip 反映不同類型中斷的等待狀態。

* 
> * mtime 紀錄計時器的值。
> * mtimecmp 儲存計時器的比較值。
> * msip 產生或結束軟體中斷。
> * PLIC
# CSR 指令
**CSR指令就是操作CSR寄存器的一組指令。 CSR最多有4096個。 CSR獨立編址。**
\
\
**CSR指令中共有12位（20-31位）用來指示被“讀改寫”的是哪一個寄存器。**
![](https://img-blog.csdnimg.cn/2021012114530027.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2h1bXBocmV5YW5ka2F0ZQ==,size_16,color_FFFFFF,t_70)

六條 CSR 分為兩種
## 寄存器操作
1. ### CSRRW指令
CSRRW指令可以原子性地读写CSR，若目的通用寄存器为x0，则不会执行读取操作；若源通用寄存器为x0或立即数0也不会进行写入CSR操作。
\
\
指令格式: `CSRRW rd, csr, rs1`

2. ### CSRRS指令
CSRRS指令可以原子性地读取并置位CSR的指定位（Atomic Read and Set Bits in CSR）。此指令会读取指定CSR的值到目的寄存器；然后将源通用寄存器作为掩码，写bit 1到CSR——也就是源通用寄存器中所有为1的位所对应的CSR中的那一位都会被写1（如果那一位可写的话），源通用寄存器中所有为0的位所对应的CSR中的位都保持原来的值。
\
\
指令格式: `CSRRC rd, csr, rs1`

3. ### CSRRC指令
CSRRC指令可以原子性地读取并清零CSR的指定位（Atomic Read and Clear Bits in CSR）。此指令和CSRRS指令类似，需要注意的是源通用寄存器中为1的位在CSR中所对应的位会被清零。
\
指令格式: `CSRRWI rd, csr, uimm`
## 立即數操作
1. ### CSRRWI指令
此指令和CSRRW指令类似，只不过将32位的源寄存器替换为了5位的无符号立即数，5位的立即数在赋值到CSR之前会在立即数前补0，使其整体为32位。
\
\
指令格式: `CSRRWI rd, csr, uimm`

2. ### CSRRSI指令
此指令和CSRRS类似，只不过将源寄存器替换为了5位的无符号立即数，0-拓展方式和CSRRWI一样
\
\
指令格式: `CSRRWI rd, csr, uimm`

3. ### CSRRCI指令
此指令和CSRRC類似，只不過將源寄存器替換為了5位的無符號立即數，0-拓展方式和CSRRWI一樣
\
\
指令格式: `CSRRWI rd, csr, uimm`
\
\
這幾個 CSR 指令需要開發者特別留意，之後在閱讀甚至是撰寫作業系統原始碼時，在處理各類的 Interrupt 都必須使用這些操作。
# 異常
**若處理器在執行指令流的時候遇到無法預期的情況**
**異常主要分成兩大類型:**
## 同步異常
要判斷異常屬於同步或是異步最簡單的方式是: 在同樣的程序以及環境執行 n 次都能將同樣的異常狀態重現，該異常就可以被歸類到同步異常。常見狀況有
> * 非法指令產生的錯誤
> * 在 Debugger 設置斷點
> * 擷取指令時訪問到非法的地址空間
> * 訪問地址的屬性出現錯誤
> * 存取指令地址時產生的非對齊錯誤
## 異步異常
異步異常又能在被細分為兩種狀態: 精確的異步異常以及不精確的異步異常。 由於簡體文字書籍對於精確/非精確異步異常的介紹相當模糊。因此，筆者直接整理下表方便大家釐清
\
\
![](https://github.com/ali1234-56/co111a/blob/main/%E7%95%B0%E5%B8%B8.PNG)
> 讀寫內存時出錯說明: 常見在當處理器將資料寫進快取後，等到該資料在快取中被替換（存回外部記憶體）時才發現錯誤，此時處理器已經又處理了上百萬條指令。在這個狀況中，我們很難找出罪魁禍首（出錯的指令）是誰。因此，該狀況被歸類在不精確的異步異常。
## RISC-V 的權限模式
![](https://github.com/ali1234-56/co111a/blob/main/RISC-V%20%E7%9A%84%E6%AC%8A%E9%99%90%E6%A8%A1%E5%BC%8F.PNG)
> * M 模式是 RISC-V 中 hart 可以執行的最高權限模式，也是唯一所有標準 RISC-V 處理器都必須實現的權限模式
> * S 模式是為操作系統提供支持的模式，其異常處理的流程和 M 模式類似
## 異常處理
在任何時候，一個 RISC-V 的 hart（hardware thread，硬件線程）都會運行在一個權限模式當中，這個權限模式作為一個模式編碼在 CSRs 當中。當前一共有三種 RISC-V 的權限模式
\
\
### 1.Trap
\
當異常發生時，處理器會停止手邊的工作，再將 Program counter 的位址指向 mtvec 所指的位址並開始執行。這樣的行為就好像是主動跳入陷阱一樣，因此，在 RISC-V 的架構中將這個動作定義為 Trap。
 ![](https://camo.githubusercontent.com/914137d0607e6e5f4af04742949a9b0a228d9a8faa23f3bd111f9a40072f2fd3/68747470733a2f2f692e696d6775722e636f6d2f457246693343562e706e67)
> * 當 MODE 為 0 時，轉跳至 BASE 值表示的位址。
> * 當 MODE 為 1 時(同步異常)，會將 PC 的位址指向: BASE + 4 X CAUSE !這邊的 CAUSE 值等同於 mcause register 所表示的值。
\
### 2.更新 CSR Register (mcause)
\
在 RISC-V 架構中有定義: 當進入異常時硬體會更新 mcause register 的值，開發者可以透過軟體去讀取 mcause 以分析造成異常的具體原因。
![](https://camo.githubusercontent.com/9f3e34c3f929a4b693a1c198586e0a67c78f8e3d42773fafde0746355196030d/68747470733a2f2f692e696d6775722e636f6d2f7a6d756b6e51722e706e67)
> mcause 的最高位 (MSB) 用來記錄是否為 interrupt ，其餘 31 位都用來表示異常編號。
\
### 3.更新 CSR Register (mepc)
mepc Register 被用來存放跳入 Trap 前 PC 指向的指令位址，待異常處理結束後， PC 會將 mepc 存放的指令位址讀入並開始執行。 需要注意的是， mepc 在中斷和異常發生時會有不同的行為:
* 異常發生時 異常發生時， mepc 會記錄 Program Counter 指向的指令位址，也就是出現異常的那條指令。
* 中斷發生時 當中斷發生時，mepc 會記錄 Program Counter 指向的位址的下一個指令位址
> 中斷發生! (PC = 0x1c)
> mepc = PC + 4;
> 異常處理
> 處理完成，跳回正常狀態 (PC = mepc)
### 4.更新 CSR Register (mtval)
mtval register 又稱為 mbadaddr register ，在 RISC-V 的規格書有定義
> 當進入異常時，硬體會自動更新 mtval register 的值，以紀錄造成異常發生的暫存器訪問地址或是指令編碼。
從上面的敘述就可以知道， mtval 會有兩種寫入的 Case
* 暫存器訪問造成的異常 包括如硬件斷點、存取指令、儲存器讀寫時造成的異常。這時，硬體會將儲存器訪問的地址記錄到 mtval 當中
* 非法指令造成的異常
### 5.更新 CSR Register (mstatus)
mstatus 紀載了大量的資料，根據 RISC-V 架構的規定: 當進入異常時，硬體會自動更新 mstatus 的某些域值
![](https://camo.githubusercontent.com/41e6ef67497dd626b962504f9a3df5221265310c959b3d257d0513e5b84e7d5a/68747470733a2f2f6c697374732e72697363762e6f72672f672f746563682d6a2d6578742f6174746163686d656e742f392f30)
* MIE 當 MIE 域的值為 1 時，為 Enable，反之為 Disable。
* MPIE MPIE 用來存放異常發生前 MIE 域的值。當異常結束後就可以利用 MPIE 還原 MIE 的值。
* MPP 紀錄異常發生前的工作模式，在 RISC-V 規格書中，有以下幾種模式
> ![](https://github.com/ali1234-56/co111a/blob/main/mpp.PNG)

### 6.退出異常狀態
當異常處理程序完成後，需要從異常服務退出。在 RISC-V 架構中定義了一組用於退出異常的指令
> 1. MRET
> 2. SRET
> 3. URET
##參考資料
https://ithelp.ithome.com.tw/articles/10268967?sc=rss.iron
https://blog.csdn.net/humphreyandkate/article/details/112941145
https://zhuanlan.zhihu.com/p/575481553