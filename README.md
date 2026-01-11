# STM32F4DISCOVERY 學習筆記

STM32F4DISCOVERY 開發板學習歷程，從零開始記錄每個實驗和範例。

## 開發環境

- **開發板**: STM32F4DISCOVERY
- **MCU**: STM32F407VGT6 (ARM Cortex-M4, 168MHz, 1MB Flash, 192KB RAM)
- **IDE**: Visual Studio Code + STM32 Extension
- **建置工具**: CMake 3.20+
- **工具鏈**: GNU Arm Embedded Toolchain (arm-none-eabi-gcc)
- **燒錄工具**: ST-LINK / OpenOCD
- **開發方式**: 直接操作暫存器（不使用 HAL 庫）

## 範例列表

### 基礎篇

| 編號 | 範例名稱 | 分類 | 說明 | 狀態 |
|------|---------|------|------|------|
| 01 | [LED-Blink](01-LED-Blink/) | LED | 四顆 LED 輪流閃爍 | 完成 |
| 02 | Button-Input | Button | 讀取板載按鈕狀態 | 計畫中 |
| 03 | Button-LED | 綜合 | 按鈕控制 LED 開關 | 計畫中 |
| 04 | EXTI-Button | EXTI | 按鈕觸發外部中斷 | 計畫中 |

### 進階篇

| 編號 | 範例名稱 | 分類 | 說明 | 狀態 |
|------|---------|------|------|------|
| 05 | Timer-Basic | Timer | 基本定時器中斷 | 計畫中 |
| 06 | PWM-LED | LED | PWM 控制 LED 亮度 | 計畫中 |
| 07 | UART-Basic | UART | 串列通訊收發 | 計畫中 |
| 08 | UART-Printf | UART | printf 重導向 | 計畫中 |

### 應用篇

| 編號 | 範例名稱 | 分類 | 說明 | 狀態 |
|------|---------|------|------|------|
| 09 | ADC-Single | ADC | 單通道 ADC 讀取 | 計畫中 |
| 10 | I2C-Sensor | I2C | I2C 感測器讀取 | 計畫中 |
| 11 | SPI-Flash | SPI | SPI Flash 讀寫 | 計畫中 |
| 12 | DMA-Transfer | DMA | DMA 資料傳輸 | 計畫中 |

## 快速開始

### 範例使用方式

```bash
# 進入範例目錄
cd 01-LED-Blink

# 配置專案
cmake --preset Debug

# 編譯
cmake --build build/Debug

# 燒錄到開發板 (需要 ST-LINK 連接)
# 使用 VS Code 的 STM32 擴充功能直接燒錄
```

## 專案結構說明

### 每個範例專案都包含：
```
XX-ExampleName/
├── README.md                   # 該範例的詳細說明
├── CMakeLists.txt              # CMake 建置配置
├── CMakePresets.json           # CMake 預設配置
├── stm32f407xg_flash.ld        # 連結器腳本
├── Src/
│   ├── main.c                  # 主程式
│   ├── startup_stm32f407xx.S   # 啟動檔案
│   ├── syscall.c               # 系統調用
│   └── sysmem.c                # 記憶體管理
├── Inc/                        # 標頭檔（如需要）
└── cmake/                      # CMake 工具鏈配置
    └── gnu-tools-for-stm32.cmake
    └── vscode_generated.cmake
```

## 常用暫存器定義

```c
// RCC - 時鐘控制
#define RCC_BASE      0x40023800UL
#define RCC_AHB1ENR   (*(volatile uint32_t *)(RCC_BASE + 0x30))
#define RCC_APB1ENR   (*(volatile uint32_t *)(RCC_BASE + 0x40))
#define RCC_APB2ENR   (*(volatile uint32_t *)(RCC_BASE + 0x44))

// GPIO - 基本配置
#define GPIOx_MODER   (+0x00)  // Mode register
#define GPIOx_OTYPER  (+0x04)  // Output type
#define GPIOx_OSPEEDR (+0x08)  // Output speed
#define GPIOx_PUPDR   (+0x0C)  // Pull-up/Pull-down
#define GPIOx_IDR     (+0x10)  // Input data
#define GPIOx_ODR     (+0x14)  // Output data
#define GPIOx_BSRR    (+0x18)  // Bit set/reset
```

## 開發板硬體資訊

### MCU 規格

- **核心**: ARM Cortex-M4F with FPU
- **最高頻率**: 168 MHz
- **Flash**: 1 MB
- **SRAM**: 192 KB (128 KB + 64 KB CCM)
- **外設**: 3× USART, 3× SPI, 3× I2C, 3× ADC (12-bit), 2× DAC (12-bit)
- **定時器**: 多組 16/32-bit

### 板載資源

| 資源 | 腳位 | 說明 |
|------|------|------|
| LED 綠色 | PD12 | 使用者 LED |
| LED 橙色 | PD13 | 使用者 LED |
| LED 紅色 | PD14 | 使用者 LED |
| LED 藍色 | PD15 | 使用者 LED |
| 使用者按鈕 | PA0 | 按下為高電位 |
| 加速度感測器 | PE0-PE3 (SPI1) | LIS3DSH |
| 加速度感測器 | PE0-PE3 (SPI1) | LIS3DSH |
| 音訊 DAC | PB6, PB9 (I2C1) | CS43L22 |
| USB OTG | PA9, PA11, PA12 | Micro-USB |

## 學習資源

### 官方文件

- [STM32F407VG Reference Manual (RM0090)](https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) - 最重要！所有暫存器說明
- [STM32F407VG Datasheet](https://www.st.com/resource/en/datasheet/stm32f407vg.pdf) - 硬體電氣特性
- [STM32F4DISCOVERY User Manual (UM1472)](https://www.st.com/resource/en/user_manual/um1472-discovery-kit-with-stm32f407vg-mcu-stmicroelectronics.pdf) - 開發板原理圖與說明
- [Cortex-M4 Generic User Guide](https://developer.arm.com/documentation/dui0553/latest/) - ARM 核心架構

## 貢獻與回饋

這是我的個人學習筆記，歡迎：

- 回報錯誤或問題
- 分享學習心得
- 推薦學習資源