# Nand2Tetris Operating System (Jack OS)

本專案為 **Nand2Tetris (Project 12)** 的作業系統實作，採用 **Jack** 物件導向語言撰寫，專為 **Hack 硬體平台**設計。

不同於現代具備多工排程（Multitasking）與檔案系統的作業系統，Jack OS 以**標準函式庫（Standard Library）**的形式運作。它的核心目標是抽象化底層硬體資源、彌補 Hack ALU 運算指令的精簡限制，並為高階 Jack 應用程式提供記憶體配置、數學運算與周邊 I/O 介面。

---

## 系統架構設計

Jack OS 由 **8 個核心類別**組成，每個 `.jack` 檔案會先編譯為對應的 `.vm` 虛擬機指令檔，並與使用者的應用程式（如 `Main.vm`）一同在 VM 模擬器或轉換後的 Hack 組合語言環境中執行。

| 模組名稱 | 檔案 | 核心職責 | 對應底層硬體／記憶體位址 |
| :--- | :--- | :--- | :--- |
| **Math** | `Math.jack` | 整數乘法、除法、平方根、絕對值與極值運算 | 彌補 Hack ALU 僅支援加減法與位元邏輯的硬體限制 |
| **Memory** | `Memory.jack` | 動態記憶體配置（`alloc`、`deAlloc`）與直接定址（`peek`、`poke`） | 管理 Heap 區段 `RAM[2048..16383]` |
| **Screen** | `Screen.jack` | 像素控制、畫線、畫矩形與畫圓 | 操作記憶體映射螢幕區 `RAM[16384..24575]` |
| **Output** | `Output.jack` | 螢幕文字游標控制與點陣字元渲染 | 透過 `Screen` 在 `23 × 64` 文字網格繪製字型 |
| **Keyboard** | `Keyboard.jack` | 讀取單一按鍵掃描碼、整行字串與整數輸入 | 輪詢記憶體映射鍵盤暫存器 `RAM[24576]` |
| **String** | `String.jack` | 動態長度字串、字元存取與型別轉換（`intValue` / `setInt`） | 依賴 `Memory.alloc` 配置底層字元陣列 |
| **Array** | `Array.jack` | 一維動態陣列的建立與釋放 | 直接封裝 `Memory.alloc` 與 `Memory.deAlloc` |
| **Sys** | `Sys.jack` | 系統啟動（`init`）、延遲（`wait`）、停機（`halt`）與錯誤處理 | 程式執行進入點，負責初始化所有 OS 模組 |

---

## 核心運作原理

### 1. 系統啟動流程（Bootstrapping）
當 Hack 電腦啟動或重置時，VM 啟動碼會將堆疊指標 `SP` 初始化為 `256`，並自動呼叫 `Sys.init()`：
1. `Sys.init()` 依相依性順序呼叫 `Memory.init()`、`Math.init()`、`Screen.init()`、`Output.init()` 與 `Keyboard.init()`。
2. 完成硬體與資料結構初始化後，呼叫使用者程式進入點 `Main.main()`。
3. 當 `Main.main()` 返回後，呼叫 `Sys.halt()` 進入無窮迴圈以安全終止程式。

### 2. 動態記憶體管理（`Memory`）
* **直接記憶體存取（`peek` & `poke`）**：利用 Jack 語言陣列不檢查索引邊界的特性，宣告一個基準位址為 `0` 的陣列指標（`let ram = 0`），透過存取 `ram[address]` 直接讀寫任意記憶體位址。
* **堆積管理（Heap Management）**：管理 `RAM[2048]` 至 `RAM[16383]` 的動態空間，內部維護一條**空閒區塊鏈結串列（Free List）**。每個區塊保留 2 個字組（Word）作為標頭，分別記錄「區塊長度」與「下一個空閒區塊指標」。配置記憶體（`alloc`）時採用 **First-Fit** 或 **Best-Fit** 演算法尋找合適空間；釋放（`deAlloc`）時則將區塊重新接回 Free List。

### 3. 軟體模擬算術運算（`Math`）
Hack ALU 沒有內建硬體乘法器與除法器，所有高階算術皆透過位元操作與倍增演算法以 $O(\log n)$ 時間複雜度完成（16 位元整數最多僅需 16 次迴圈）：
* **乘法（`multiply`）**：模擬二進位直式乘法，利用預先建立的 `twoToThe[0..15]` 位元遮罩陣列逐位檢查乘數；若該位元為 `1`，則將位移後的被乘數累加至結果。
* **除法（`divide`）**：採用遞迴倍增減法，每次遞迴將除數加倍（`2 * y`），從最高位元向下逼近商數，避免逐次減法造成的效能瓶頸。
* **平方根（`sqrt`）**：利用二分搜尋法（Binary Search），從第 7 位元（$2^7$）開始由高位往低位測試 $(y + 2^j)^2 \le x$，在固定 8 次迴圈內求出整數平方根。

### 4. 記憶體映射 I/O（Memory-Mapped I/O）
* **螢幕繪圖（`Screen` & `Output`）**：Hack 螢幕解析度為 `512 × 256` 黑白像素，對應 `8192` 個 16-bit 記憶體字組（每列 32 個字組，每個 bit 控制 1 個像素）。繪製斜線時採用整數加減法（Bresenham 演算法概念）消除浮點數與除法運算；`Output` 則內建 `8 × 11` 像素的點陣字型表，將 ASCII 字元寫入對應的螢幕記憶體區段。
* **鍵盤輸入（`Keyboard`）**：持續輪詢 `RAM[24576]` 的數值（`0` 代表無按鍵），偵測到非零掃描碼後等待按鍵放開再回傳對應字元；`readLine` 則在迴圈中累積字元並同步呼叫 `Output.printChar` 顯示於螢幕，直到讀取到換行鍵（`128`）為止。

---

## 專案目錄結構

```text
.
├── Array.jack        # 動態陣列模組
├── Keyboard.jack     # 鍵盤輸入模組
├── Math.jack         # 數學運算模組
├── Memory.jack       # 記憶體管理模組
├── Output.jack       # 文字輸出模組
├── Screen.jack       # 圖形繪製模組
├── String.jack       # 字串處理模組
├── Sys.jack          # 系統核心與啟動模組
└── README.md         # 專案說明文件
