一、 作業目標與課堂要求對照
本實驗以 Zynq-7020（Zynq-7000 SoC） 為平台，採用 Vivado 內建的 AXI GPIO 與 AXI Timer IP 搭建硬體系統
（不自行撰寫 RTL），並於 SDK（C 語言）中透過 BSP 驅動與 GIC 中斷控制器完成 LED 控制、按鈕中斷與定時器中斷功能。

-白板要求與對應做法
  1.手冊與 BSP：查閱 UG585（第 7 章 Interrupts）與 UG821；SDK 依硬體自動產生 BSP，內含 xscugic、xgpio、xtmrctr 與         xparameters.h。
  2.中斷暫存器與編號：PL 中斷接 IRQ_F2P[1:0] → GIC SPI 61、62。GIC Distributor 0xF8F01000、CPU Interface                 0xF8F00100；AXI GPIO（PG144）中斷暫存器：GIER（+0x11C）、IP IER（+0x128）、IP ISR（+0x120，寫 1 清旗標）。
  3.控制 LED 與按鈕中斷：axi_gpio_0（8-bit 輸出，0x41200000）接 LED，用 XGpio_DiscreteWrite() 寫入；axi_gpio_1
   （5-bit 按鈕，0x41210000）接 IRQ_F2P[0]（GIC 61），觸發 Intr_Handler 讀按鍵、xil_printf 輸出、改 LED 並清中斷。

二、 硬體與中斷流程
  1.Block Design 關鍵連線：PS 經 M_AXI_GP0 與 ps7_0_axi_periph 連至周邊；axi_gpio_1 中斷接 xlconcat_0/In0           （0x41210000，GIC 61），axi_timer_0（50 MHz，0x42800000）中斷接 xlconcat_0/In1（GIC 62），合併為 IRQ_F2P[1:0]       進 PS；axi_gpio_0 接 LED（0x41200000），UART1 為 115200 8N1（0xE0001000），腳位在 constraints/pin.xdc。

  2.PC 跳轉流程：中斷發生 → PC 跳 IRQ 向量進 XScuGic_InterruptHandler → 讀 GIC 編號（61 / 62）→ 查向量表跳至           XScuGic_Connect 註冊的 ISR → 返回主程式原處。

三、 程式功能、操作與排錯重點
軟體邏輯（src/main.c）：

1.按鈕中斷（61）：按下時印出次數並將 LED 計數歸零。
2.Timer 中斷（62）：0xFFFFFFFF - 0xFF676980 + 1 = 10,000,000 counts，於 50 MHz 為 0.2 秒；每 0.2 秒 LED 計數 +1                    累積 25 次（5 秒）印一次提醒。
3.主迴圈：只負責把計數值寫到 LED。
4.初始化順序：XScuGic_LookupConfig / CfgInitialize → Xil_ExceptionRegisterHandler → XScuGic_Connect（61、62）→              XScuGic_Enable → Xil_ExceptionEnable → XTmrCtr_Start。


