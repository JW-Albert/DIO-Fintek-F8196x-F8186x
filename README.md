# DIO-Fintek-F8196x-F8186x

在 x86-64 Linux 上用 Python 讀寫 Fintek Super I/O 晶片的 8 個 GPIO，並在終端印出 GPIO 0 到 3 的狀態變化。

> **執行前請確認接線：** 初始化時會把 GPIO 4 到 7 設為輸出。如果這些腳位接到其他訊號源，可能造成硬體損壞。

## 驗證狀態

- 實機：尚未驗證，repo 內沒有主機板型號、接線或測試紀錄。
- 沒有對應硬體時無法執行，也沒有模擬模式。

## 需求

- x86-64 Linux，使用 glibc。`lib/libf81866.so` 只有這個平台的版本。
- Python 3，不需要其他套件。
- root 權限，因為程式直接存取 I/O 埠。
- 主機板上有支援的 Fintek 晶片。

函式庫啟動時會讀取晶片識別碼，廠商碼須為 `0x1934`，晶片碼須為下列其中之一：`0x1010`、`0x0704`、`0x1502`。其他晶片會回報找不到。

## 快速開始

```bash
git clone https://github.com/JW-Albert/DIO-Fintek-F8196x-F8186x.git
cd DIO-Fintek-F8196x-F8186x
sudo python3 justRead.py
```

程式會先印出 GPIO 0 到 3 的狀態，之後每 0.1 秒檢查一次，有變化時印出：

```text
State changed!
GPIO0: 1 -> 0
```

按 `Ctrl+C` 結束。

## 在自己的程式中使用

在專案根目錄建立程式，並用 `sudo` 執行。必須先呼叫 `iopl(3)` 取得 I/O 埠權限，否則第一次存取時程式會崩潰。

```python
import ctypes

import lib.f81866 as f81866
import lib.f81866_gpio as gpio

if ctypes.CDLL("libc.so.6").iopl(3) != 0:
    raise SystemExit("無法取得 I/O 埠權限，請使用 sudo 執行")
if f81866.init() != 0:
    raise SystemExit("找不到支援的 Fintek 晶片")

gpio.init_gpio()                # GPIO 4 到 7 會變成輸出
print(gpio.get_gpio_input(0))   # 0 或 1
gpio.set_gpio_output(4, 1)      # GPIO 4 輸出高電位
```

### GPIO 函式（`lib/f81866_gpio.py`）

| 函式 | 說明 |
|---|---|
| `init_gpio()` | 啟用 GPIO，並把 GPIO 4 到 7 設為輸出 |
| `get_gpio_input(index)` | 讀取腳位狀態，回傳 0 或 1 |
| `set_gpio_output(index, value)` | 設定輸出值 |
| `set_gpio_direction(index, mode)` | 設定方向，0 為輸入，1 為輸出 |

`index` 只取最低 3 個位元，所以 8 會被當成 0，不會回報錯誤。

### 暫存器函式（`lib/f81866.py`）

| 函式 | 說明 |
|---|---|
| `init()` | 偵測晶片，成功回傳 0，失敗回傳 -1 |
| `set_logic_device(dev)` | 選擇邏輯裝置，GPIO 為 `0x06` |
| `read(reg)`、`write(reg, val)` | 讀寫暫存器，會自動解鎖與上鎖 |
| `unlock()`、`lock()` | 手動進入或離開設定模式 |

## 關鍵設計決策

- **自動偵測設定埠。** 不同主機板的位址不同，所以先試 `0x4E`，找不到再試 `0x2E`。代價是偵測時會對這兩個位址寫入解鎖指令，即使該處是其他晶片。
- **每次讀寫都解鎖再上鎖。** 避免晶片停在設定模式。代價是「選擇裝置」與「讀寫」不是同一個不可分割的動作，多個程式同時使用時可能互相干擾。
- **用輪詢，不用中斷。** 實作簡單，代價是短於 0.1 秒的脈衝可能漏掉。

## 限制

- 同一次檢查中有多個腳位變化時，只會印出編號最小的一個。
- 初始比較值固定為 1，所以啟動時為 0 的腳位會被印成一次變化。
- `set_gpio_output()` 以目前的腳位狀態為基礎，再寫入輸出暫存器，因此可能一併改變其他腳位的輸出設定。
- `lib/libf81866.so` 沒有附上 C 原始碼。

## 授權

本 repo 目前沒有 `LICENSE` 檔案，`lib/libf81866.so` 也沒有附授權文字。
