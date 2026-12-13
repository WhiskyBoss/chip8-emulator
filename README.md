# CHIP-8 模擬器

在瀏覽器裡完整執行 1977 年 RCA COSMAC VIP 上的 CHIP-8 虛擬主機。單一 `index.html`、無外部相依、繁體中文介面、手機優先。

## 功能

- **完整核心**：4KB RAM（字型在 `0x050`，程式從 `0x200` 載入）、16 個 8 位元暫存器 V0–VF（VF 為旗標）、I、PC、16 層呼叫堆疊、delay／sound 兩個 60Hz 計時器、64×32 單色螢幕（canvas，XOR 繪圖、VF 碰撞）、十六進位鍵盤（螢幕按鈕＋實體鍵盤 `1234/QWER/ASDF/ZXCV` 對應 `123C/456D/789E/A0BF`）。
- **全部 35 個標準指令**：`00E0 00EE 0NNN 1NNN 2NNN 3XNN 4XNN 5XY0 6XNN 7XNN 8XY0–8XY7 8XYE 9XY0 ANNN BNNN CXNN DXYN EX9E EXA1 FX07 FX0A FX15 FX18 FX1E FX29 FX33 FX55 FX65`。未知指令停機並顯示錯誤，不會讓頁面當掉。
- **Quirks 開關（即時生效，預設現代行為）**：
  1. 移位使用 Vy（`8XY6/8XYE` 原始 COSMAC VIP 行為 vs 現代移位 Vx）
  2. `FX55/FX65` 後 I 遞增 x+1（原始）vs I 不變（現代）
  3. Sprite 邊緣環繞 wrap vs 裁切 clip（現代多數）
  4. 邏輯運算 `8XY1/2/3` 清除 VF（原始）vs VF 不變（現代）
  - 固定選擇：`BNNN` 跳 `NNN+V0`；`FX1E` 不改 VF；`FX0A` 按下即完成；`0NNN` 視為 NOP。
- **控制**：暫停／單步／執行一幀／重置、速度 1–40 指令/幀（預設 10 ≈ 600 IPS）、四種螢光色主題（綠／琥珀／冰藍／洋紅）、WebAudio 方波嗶聲（sound timer > 0 時）。
- **除錯面板**：V0–VF／I／PC／SP 即時顯示、PC 附近反組譯（目前指令解碼）、目前 ROM 組譯清單。
- **載入自己的 ROM**：`.ch8` 檔案（上限 3,584 bytes）只在瀏覽器本機讀取執行，**不上傳**。

## 內建 ROM（手寫組譯，位元組陣列內嵌於 index.html）

### 1. 🏓 Pong 乒乓（167 bytes）
Q（鍵 4）上移、A（鍵 7）下移左側球拍接球；右上數字為得分、其左為漏接次數；接球／漏接嗶聲；delay timer 控制球速。

```
  200: 6020  LD V0, 32
  202: 6110  LD V1, 16
  204: 6201  LD V2, 1
  206: 6301  LD V3, 1
  208: 640E  LD V4, 14
  20A: 6500  LD V5, 0
  20C: 6600  LD V6, 0
loop:
  20E: 00E0  CLS
  210: A2A0  LD I, paddle
  212: 6701  LD V7, 1
  214: D745  DRW V7, V4, 5
  216: A2A5  LD I, ball
  218: D012  DRW V0, V1, 2
  21A: 8750  LD V7, V5
  21C: 680F  LD V8, 15
  21E: 8782  AND V7, V8
  220: F729  LD F, V7
  222: 673A  LD V7, 58
  224: 6801  LD V8, 1
  226: D785  DRW V7, V8, 5
  228: 8760  LD V7, V6
  22A: 680F  LD V8, 15
  22C: 8782  AND V7, V8
  22E: F729  LD F, V7
  230: 6732  LD V7, 50
  232: 6801  LD V8, 1
  234: D785  DRW V7, V8, 5
  236: 6702  LD V7, 2
  238: F715  LD DT, V7
wait:
  23A: F707  LD V7, DT
  23C: 3700  SE V7, 0
  23E: 123A  JP wait
  240: 6904  LD V9, 4
  242: E99E  SKP V9
  244: 124A  JP down
  246: 3400  SE V4, 0
  248: 74FF  ADD V4, 255
down:
  24A: 6907  LD V9, 7
  24C: E99E  SKP V9
  24E: 1256  JP move
  250: 671B  LD V7, 27
  252: 5470  SE V4, V7
  254: 7401  ADD V4, 1
move:
  256: 8024  ADD V0, V2
  258: 8134  ADD V1, V3
  25A: 3100  SE V1, 0
  25C: 1260  JP chkBot
  25E: 6301  LD V3, 1
chkBot:
  260: 311E  SE V1, 30
  262: 1266  JP chkRight
  264: 63FF  LD V3, 255
chkRight:
  266: 303E  SE V0, 62
  268: 126C  JP chkLeft
  26A: 62FF  LD V2, 255
chkLeft:
  26C: 3002  SE V0, 2
  26E: 128E  JP chkMiss
  270: 8A10  LD VA, V1
  272: 8A45  SUB VA, V4
  274: 6700  LD V7, 0
  276: 9F70  SNE VF, V7
  278: 128E  JP chkMiss
  27A: 6705  LD V7, 5
  27C: 8A75  SUB VA, V7
  27E: 6701  LD V7, 1
  280: 9F70  SNE VF, V7
  282: 128E  JP chkMiss
  284: 6201  LD V2, 1
  286: 7501  ADD V5, 1
  288: 6703  LD V7, 3
  28A: F718  LD ST, V7
  28C: 120E  JP loop
chkMiss:
  28E: 3000  SE V0, 0
  290: 120E  JP loop
  292: 7601  ADD V6, 1
  294: 6020  LD V0, 32
  296: 6110  LD V1, 16
  298: 6201  LD V2, 1
  29A: 670A  LD V7, 10
  29C: F718  LD ST, V7
  29E: 120E  JP loop
paddle:
  2A0: 80 80 80 80 80  DB 0x80,0x80,0x80,0x80,0x80
ball:
  2A5: C0 C0  DB 0xC0,0xC0
```

### 2. ✦ 星塵收集（125 bytes）
W/A/S/D（鍵 5/7/8/9）改變方向，吃十字星塵得分；星塵以 `CXNN` 隨機生成；玩家座標以 AND 63/31 環繞邊緣。

```
  200: 6020  LD V0, 32
  202: 6110  LD V1, 16
  204: 6201  LD V2, 1
  206: 6300  LD V3, 0
  208: 6600  LD V6, 0
  20A: C43F  RND V4, 63
  20C: C51F  RND V5, 31
loop:
  20E: 00E0  CLS
  210: A278  LD I, pellet
  212: D453  DRW V4, V5, 3
  214: A27B  LD I, player
  216: D012  DRW V0, V1, 2
  218: 8760  LD V7, V6
  21A: 680F  LD V8, 15
  21C: 8782  AND V7, V8
  21E: F729  LD F, V7
  220: 673A  LD V7, 58
  222: 6801  LD V8, 1
  224: D785  DRW V7, V8, 5
  226: 6703  LD V7, 3
  228: F715  LD DT, V7
wait:
  22A: F707  LD V7, DT
  22C: 3700  SE V7, 0
  22E: 122A  JP wait
  230: 6905  LD V9, 5
  232: E99E  SKP V9
  234: 123A  JP kDown
  236: 6200  LD V2, 0
  238: 63FF  LD V3, 255
kDown:
  23A: 6908  LD V9, 8
  23C: E99E  SKP V9
  23E: 1244  JP kLeft
  240: 6200  LD V2, 0
  242: 6301  LD V3, 1
kLeft:
  244: 6907  LD V9, 7
  246: E99E  SKP V9
  248: 124E  JP kRight
  24A: 62FF  LD V2, 255
  24C: 6300  LD V3, 0
kRight:
  24E: 6909  LD V9, 9
  250: E99E  SKP V9
  252: 1258  JP move
  254: 6201  LD V2, 1
  256: 6300  LD V3, 0
move:
  258: 8024  ADD V0, V2
  25A: 673F  LD V7, 63
  25C: 8072  AND V0, V7
  25E: 8134  ADD V1, V3
  260: 671F  LD V7, 31
  262: 8172  AND V1, V7
  264: 5040  SE V0, V4
  266: 120E  JP loop
  268: 5150  SE V1, V5
  26A: 120E  JP loop
  26C: 7601  ADD V6, 1
  26E: 6704  LD V7, 4
  270: F718  LD ST, V7
  272: C43F  RND V4, 63
  274: C51F  RND V5, 31
  276: 120E  JP loop
pellet:
  278: 40 E0 40  DB 0x40,0xE0,0x40
player:
  27B: C0 C0  DB 0xC0,0xC0
```

### 3. 🧪 功能展示 Demo（152 bytes）
0–F 字型列、斜線圖案、棋盤 sprite、`FX33` 把 237 轉 BCD 並顯示、移動方框動畫；`CALL/RET` 延遲子程式、嗶聲。

```
start:
  200: 00E0  CLS
  202: 6A00  LD VA, 0
  204: 6B00  LD VB, 0
digits:
  206: FA29  LD F, VA
  208: 6C02  LD VC, 2
  20A: DBC5  DRW VB, VC, 5
  20C: 7B04  ADD VB, 4
  20E: 7A01  ADD VA, 1
  210: 3A10  SE VA, 16
  212: 1206  JP digits
  214: 6000  LD V0, 0
  216: 610A  LD V1, 10
diag:
  218: A288  LD I, dot
  21A: D011  DRW V0, V1, 1
  21C: 7003  ADD V0, 3
  21E: 7101  ADD V1, 1
  220: 3120  SE V1, 32
  222: 1218  JP diag
  224: 670F  LD V7, 15
  226: F718  LD ST, V7
  228: 6D1E  LD VD, 30
  22A: 227E  CALL waitSub
  22C: 00E0  CLS
  22E: A289  LD I, checker
  230: 6000  LD V0, 0
  232: 6108  LD V1, 8
  234: D018  DRW V0, V1, 8
  236: 6010  LD V0, 16
  238: D018  DRW V0, V1, 8
  23A: 6020  LD V0, 32
  23C: D018  DRW V0, V1, 8
  23E: 6030  LD V0, 48
  240: D018  DRW V0, V1, 8
  242: 60ED  LD V0, 237
  244: A295  LD I, buf
  246: F033  LD B, V0
  248: F265  LD V2, [I]
  24A: F029  LD F, V0
  24C: 6318  LD V3, 24
  24E: 6416  LD V4, 22
  250: D345  DRW V3, V4, 5
  252: F129  LD F, V1
  254: 631C  LD V3, 28
  256: D345  DRW V3, V4, 5
  258: F229  LD F, V2
  25A: 6320  LD V3, 32
  25C: D345  DRW V3, V4, 5
  25E: 6708  LD V7, 8
  260: F718  LD ST, V7
  262: 6D1E  LD VD, 30
  264: 227E  CALL waitSub
  266: 00E0  CLS
  268: 6000  LD V0, 0
anim:
  26A: 00E0  CLS
  26C: A291  LD I, box
  26E: 610E  LD V1, 14
  270: D014  DRW V0, V1, 4
  272: 6D02  LD VD, 2
  274: 227E  CALL waitSub
  276: 7002  ADD V0, 2
  278: 303E  SE V0, 62
  27A: 126A  JP anim
  27C: 1200  JP start
waitSub:
  27E: FD15  LD DT, VD
wloop:
  280: FE07  LD VE, DT
  282: 3E00  SE VE, 0
  284: 1280  JP wloop
  286: 00EE  RET
dot:
  288: 80  DB 0x80
checker:
  289: AA 55 AA 55 AA 55 AA 55  DB 0xAA,0x55,0xAA,0x55,0xAA,0x55,0xAA,0x55
box:
  291: F0 90 90 F0  DB 0xF0,0x90,0x90,0xF0
buf:
  295: 00 00 00  DB 0,0,0
```

## 測試

jsdom 測試在 `~/workspace/tests-tmp/test-chip8-emulator.js`（不隨站台發布）：指令單元測試（進位／借位／移位旗標、跳躍／呼叫、DRW XOR 碰撞 VF、按鍵 skip、計時器、BCD `FX33`、`FX55/65`、隨機遮罩、四種 quirks 兩種行為、wrap/clip）、三款內建 ROM 無頭執行數萬週期不當機且畫面／分數有變化、DOM 檢查（鍵盤、ROM 按鈕、quirks 開關、免責聲明）。

## 免責聲明

非營利、教育與資訊用途的個人作品，與 RCA、HP 或任何 CHIP-8 相關權利人無關；相關名稱權利歸各自所有人。內建 ROM 為原創手寫組譯；自行載入的檔案僅在本機執行，請自行確認使用權。模擬行為力求符合公開規格，但歷史實作間存在差異（見 Quirks），不保證與特定機器完全一致。
