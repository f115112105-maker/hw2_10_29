# HW2：Zynq-7020 LED 控制與按鈕中斷

> 學號：F115112105　姓名：陳昱融

用 C 語言（Xilinx SDK）控制 FPGA 上的 LED，並用中斷服務函式（ISR）處理按鈕，讓 LED 在按下按鈕後改變。
硬體使用 Vivado 內建的 AXI GPIO 與 AXI Timer，沒有自己寫 RTL。

- 晶片：Zynq-7000 xc7z020clg484-1
- 工具：Vivado 2018.3、Xilinx SDK 2018.3

## 檔案

| 路徑 | 內容 |
|---|---|
| [`src/main.c`](src/main.c) | 主程式與兩個 ISR |
| [`constraints/pin.xdc`](constraints/pin.xdc) | LED、按鈕腳位 |
| [`docs/block_design.png`](docs/block_design.png) | Block Design 截圖 |
| [`docs/demo.mp4`](docs/demo.mp4) | 實作影片 |

程式來源：`src/main.c` 採用同學蔡孟廷的版本（[zynq-hw1-axigpio-interrupt](https://github.com/f115112130/zynq-hw1-axigpio-interrupt)）。

## 作業要求與做法

**1. 找 Zynq-7020 的手冊**

- User Guide：UG585（Technical Reference Manual），中斷在第 7 章。
- Programming Guide：UG821（Software Developers Guide）。
- BSP：SDK 依匯出的硬體自動產生。本作業用到 `xgpio`、`xscugic`、`xtmrctr` 三個驅動和 `xparameters.h`。

**2. 找中斷相關的暫存器**

| 位置 | 暫存器 | 位址 | 用途 |
|---|---|---|---|
| GIC | Distributor | `0xF8F01000` | 開關各個中斷、設定優先權 |
| GIC | CPU Interface | `0xF8F00100` | CPU 從這裡讀取中斷編號 |
| axi_gpio_1 | GIER | `0x4121011C` | 中斷總開關 |
| axi_gpio_1 | IP IER | `0x41210128` | channel 中斷開關 |
| axi_gpio_1 | IP ISR | `0x41210120` | 中斷狀態，寫 1 清除 |

**3-① 點亮 LED**

`main.c` 呼叫 `XGpio_DiscreteWrite()` 寫入 `axi_gpio_0`，8 顆 LED 以二進位顯示計數值。

**3-② 按下按鈕後 LED 有變化**

按鈕接到 `axi_gpio_1`，狀態改變時發出中斷。ISR `Intr_Handler()` 先關閉按鈕中斷並讀取按鈕，確認是按下後把 LED 計數歸零，用 `xil_printf` 印出按下的次數，最後清除中斷旗標並重新開啟中斷。

## 硬體

![Block Design](docs/block_design.png)

| 元件 | 功能 | 位址 | 中斷 |
|---|---|---|---|
| axi_gpio_0 | 8 顆 LED（輸出） | `0x41200000` | 無 |
| axi_gpio_1 | 5 顆按鈕（輸入） | `0x41210000` | `IRQ_F2P[0]`，GIC 編號 61 |
| axi_timer_0 | 50 MHz 計時器 | `0x42800000` | `IRQ_F2P[1]`，GIC 編號 62 |

PS 經由 `M_AXI_GP0` 存取這三個元件。兩條中斷線先由 `xlconcat_0` 合併成 2 bits，再接到 PS 的 `IRQ_F2P[1:0]`。

## 中斷怎麼跳到 ISR

1. 按下按鈕，`axi_gpio_1` 送出中斷，GIC 通知 CPU。
2. CPU 的 program counter 跳到 IRQ 例外向量，進入 `XScuGic_InterruptHandler()`。
3. 這個函式向 GIC 讀出中斷編號 61，再查中斷表的第 61 格。
4. 表中存的是 `XScuGic_Connect()` 註冊的 `Intr_Handler()`，於是跳過去執行。
5. ISR 結束後，program counter 回到主程式被打斷的位置。

## 程式

- **按鈕中斷（61）**：AXI GPIO 在按下和放開時都會觸發，所以只在讀到的值不是 0 時才計數。
- **Timer 中斷（62）**：每 0.2 秒觸發一次，LED 計數加 1；每 25 次（5 秒）印一次提醒。
- **主迴圈**：把目前的計數值寫到 LED。

Timer 起始值是 `0xFF676980`，數到溢位需要 `0xFFFFFFFF - 0xFF676980 + 1 = 10,000,000` 個時脈，在 50 MHz 下是 0.2 秒。

初始化時先設定 GPIO、Timer 和 GIC，兩個 ISR 都註冊好之後，才用 `Xil_ExceptionEnable()` 讓 CPU 接受中斷，最後啟動 Timer，避免中斷在 ISR 準備好之前就進來。

## 執行方式

1. 在 Vivado 產生 bitstream，選 File → Export → Export Hardware，勾選 Include bitstream。
2. 在 SDK 用 Hello World 範本建立專案，以 `src/main.c` 取代 `helloworld.c`。
3. 序列埠終端機設為 115200、8N1。
4. 下載 bitstream 後執行程式。

## 執行結果

LED 持續往上計數，按下按鈕後歸零並重新開始。

![按下按鈕後 LED 歸零](docs/demo.gif)

完整影片：[docs/demo.mp4](docs/demo.mp4)

<!-- 終端機截圖：放到 docs/terminal.png 後，把下一行移到註解外
![終端機輸出](docs/terminal.png)
-->

## 參考資料

- UG585 Zynq-7000 SoC Technical Reference Manual
- UG821 Zynq-7000 SoC Software Developers Guide
- PG144 AXI GPIO、PG079 AXI Timer
