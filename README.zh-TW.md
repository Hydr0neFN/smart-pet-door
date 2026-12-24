[English](README.md) · **繁體中文**

# 智慧寵物門

一扇像真的門一樣的寵物門。兩片隔熱門葉平常關著，雷達看到有東西靠近，兩顆步進馬達才把門推開。主控是 ESP32-C6。這是漢斯應用科技大學（Hanze University of Applied Sciences）Group 2 的小組專題。這個儲存庫已封存。

<img width="720" alt="兩片門葉打開，一隻狗正往門洞外看" src="docs/img/door-open.jpg" />

為什麼要做：一般活動門片等於整天在牆上留一條縫，熱一直從那裡跑掉。這扇門用 20 mm PIR 發泡板加橡膠墊條（R ≈ 0.87 m²·K/W，由板厚推算）；馬達停著時也不斷電，外力才推不開門。

## 門怎麼決定開不開

門內、門外各有一顆 **LD2410** 24 GHz 雷達，進出模式決定哪一側可以開門。**VL53L1X** 飛行時間（ToF）感測器朝下看著門洞，關門途中下面有東西就反轉開回去。

```mermaid
stateDiagram-v2
    direction TB
    [*] --> CLOSED
    CLOSED --> OPENING : 可通行那側的雷達偵測到東西
    OPENING --> OPEN : 門葉到 180°
    OPEN --> CLOSING : 該側淨空 3 秒
    CLOSING --> CLOSED : 兩片都關好
    CLOSING --> OPENING : ToF 偵測到障礙
    OPENING --> CLOSING : 模式切成 LOCKED
```

照程式裡的馬達參數（800 步/秒、400 步/秒²、1/16 微步進），開 180° 要 4 秒。這是算出來的，沒有拿碼表量。

## 數寵物

「有東西從雷達前面晃過」和「真的走過去了」靠同一道 ToF 光束分辨。一側雷達先有反應、接著光束被擋住、最後另一側雷達也看到，才算通過一次。

```mermaid
flowchart TD
    I["待機"] -->|"只有一側雷達有反應"| A["預備：方向已知"]
    A -->|"4 秒內光束被擋"| C["在門洞裡"]
    A -->|"沒下文"| I
    C -->|"光束淨空且另一側看到"| N["進 +1 / 出 -1"]
    C -->|"另一側 3 秒沒看到，或卡在光束上 8 秒"| I
    N -->|"冷卻 1.5 秒"| I
```

數量最低就是 0，不會變負的。Zigbee 上看得到兩項：室內有沒有寵物、有幾隻。

## 初測時抓到的問題

- **一片門葉完全不動。** 用 FastAccelStepper 時第二顆馬達一步都沒走，門就一直卡在 OPENING，但它的驅動器走 SPI 回應正常。我們懷疑是 C6 上能用硬體產生脈衝的通道不夠，就改用 AccelStepper，由軟體在任意 GPIO 上打 STEP/DIR。
- **馬達沒電，驅動器看起來卻正常。** SPI 吃的是 3.3 V，所以沒接 12 V 電源時 TMC2130 照樣回報版本號。韌體現在會讀電荷泵欠壓旗標並發警告。
- **馬達每秒頓一下。** 兇手是除錯日誌：telnet 寫入會阻塞，產生步進脈衝的主迴圈跟著停住。現在寫不出去就直接丟掉那行。

## 建置與執行

需要 [PlatformIO](https://platformio.org/)。官方 `espressif32` 平台沒有 C6 的 Arduino 支援，所以 `platformio.ini` 指定用 [pioarduino](https://github.com/pioarduino/platform-espressif32) 分支（Arduino-ESP32 v3.x）。

> **repo 裡的程式不會讓門動。** `src/main.cpp` 停在感測器初測模式：`SENSOR_DEBUG 1` 只串流讀值、跳過門的邏輯，`USE_TOF 0` 則關掉防夾和計數。想讓門照上面說的方式動，就設成 `SENSOR_DEBUG 0` 和 `USE_TOF 1`。

```bash
pio run -e debug-wifi                   # Wi-Fi telnet log, no Zigbee (default)
pio run -e deploy-zigbee -t upload      # Zigbee end device
pio device monitor -b 115200            # USB log, only with USE_RADAR_IN 0
```

Wi-Fi 版本要先把自己的網路填進 `src/main.cpp` 的 `WIFI_SSID` 和 `WIFI_PASS`，再連 `petdoor.local:23`。晚一點才連上也沒關係，會先收到最近 2 KB 的 log。

內側雷達接在 UART0，跟 USB 序列主控台共用腳位。雷達一接上，就只有 Wi-Fi 版本看得到即時日誌（走 telnet）。

## 限制

- **Zigbee 閘道器。** 上鎖狀態、佔用和寵物數量都走標準 cluster。四種進出模式用的是 Multistate Output，ZHA [目前還不支援](https://github.com/zigpy/zha/issues/479)，Zigbee2MQTT 也不會自動辨識，閘道器端要另外處理才選得到。repo 裡沒有接閘道器的測試紀錄。[詳情](docs/zigbee.zh-TW.md)。
- **沒有 OTA。** 4 MB flash 放不下兩份 Zigbee 映像。
- **沒有堵轉偵測。** StallGuard 沒辦法和安靜的 StealthChop 模式一起用，障礙物全靠 ToF。

## 其他文件

- [硬體](docs/hardware.zh-TW.md)：零件、功能、GPIO 腳位。
- [參數設定](docs/configuration.zh-TW.md)：編譯期選項與初測開關。
- [Zigbee、進出模式與安全](docs/zigbee.zh-TW.md)：四種模式、端點、實作筆記。
- [路線圖與作者](docs/roadmap.zh-TW.md)：完成與未完成的項目，以及小組成員。

## 授權

MIT，詳見 [LICENSE](LICENSE)。
