# 吉他喇叭單體 Survey（Speaker Unit）

**版本:** 1.1  
**更新日期:** 2026-12-06（台北時間）  
**性質:** 跨品牌的喇叭單體調查筆記（不是單一器材報告，沒有對應 YAML spec）。  
**對應 Page:** [吉他喇叭單體 Survey](https://cursor.com/canvas/store-9ddc8436-6f56-4c38-85ef-f7927268d2a7/45758942-429e-4149-8769-b894048f7ab1)  
**本版範圍:** 1.1 增補 WGS Invader 65HV 與 Bogner 箱／combo 搭載。沒有修改既有的 amp YAML spec 或 amp 報告。

---

## 1. 說明與範圍

Emil 要把「Amp = Amp Head + Cab」拆開，在 Cab 這一側做更精確的 **Speaker Unit（喇叭單體）** 調查。這份調查分兩部分：

- **A 表：通用／市售喇叭**（Celestion、Jensen、Eminence、WGS、EV、JBL、Weber、Fane 等，共 49 顆）。
- **B 表：品牌專用／OEM 標示喇叭**（Two-Rock TR12、Tone King 33、Roland JC-22 內建、Mesa C90、Matchless 等，共 20 項），每項盡量註明實際製造商，並標明這個資訊是官方確認還是二手來源。

**規則：**

1. 每個事實有來源，來源見第 8 節；找不到寫「未查證」，不猜。
2. 規格（原廠數字）與描述（原廠行銷詞、評論、論壇）分開：描述欄有標明是誰說的。
3. 「查證等級」欄：A＝我讀過原廠頁面或原廠 PDF；B＝原廠資料但我只見到搜尋摘要，沒逐頁驗證；C＝零售商、論壇、評論等二手來源。
4. **聲音類型**是我依原廠描述整理的分類（定義見第 2 節），是整理者的歸納，不是原廠分類。
5. **家系欄**用的是 Emil 的三源頭框架（Marshall／Fender／Vox），**這是 Emil 的意見，不是客觀的電路或喇叭族譜**，出處見 `shared/equipment_database/amps/reports/amp_lineages_classification.md`。我是依「原廠或廠商文案說它常裝在哪類音箱」來標，不代表聲學上的血緣。「跨系」表示沒有單一家系，或我沒讀到足夠證據。
6. 數字單位：功率 W；靈敏度 dB（1W／1m，原廠標示）；頻響 Hz。Jensen 官方頁面只提供頻響圖，沒有標示數字範圍，所以頻響欄寫「未查證」。

---

## 2. 聲音類型分類定義（整理者的歸納）

| 代碼 | 類型 | 定義 |
|---|---|---|
| C1 | 英式中頻前衝 | 中頻攻擊感強、上中頻突出、低頻收斂，常見於高增益或搖滾主奏（V30、G12T-75 一類）。 |
| C2 | 英式復古暖 | 低中頻溫暖、中頻有人聲感、高頻柔順、容易早破音（Greenback／Creamback 一類，Celestion 稱 woody／vintage）。 |
| C3 | 英式緊實低頻 | H 型磁鐵：低頻較緊實有力、上中頻有咬感，常拿來配軟音色或與 Alnico 搭配（G12H 一類）。 |
| C4 | Alnico 鐘鳴 | Alnico 磁鐵：高頻亮而閃、有自然壓縮、動態柔軟（Blue／Gold／Cream／Ruby 一類）。 |
| C5 | 美式明亮清晰 | 美式復古（Jensen 風格）：高頻明亮、鐘鳴感、中頻有咬感、clean 清楚。 |
| C6 | 中性／厚實大餘裕 | 整體偏中性或厚實、功率大、clean headroom 高（Legend、Tornado、JBL 一類）。 |
| C0 | 未分類（原廠描述不足） | 原廠或我讀到的來源沒有足夠的聲音描述，不硬分類。 |

---

## 3. A 表：通用／市售喇叭

### 3.1 規格與分類

| ID | 品牌 | 型號 | 俗稱／別名 | 功率 W | 阻抗 Ω | 靈敏度 dB | 頻響 Hz | 磁鐵 | 聲音類型 | 家系（Emil 框架，意見） | 查證 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A01 | Celestion | Vintage 30 | V30（縮寫） | 60 | 8／16 | 100 | 70–5000 | 陶瓷 50oz | 英式中頻前衝 | Marshall | A |
| A02 | Celestion | G12M Greenback | Greenback（官方現名）／G12M-25（Marshall 用的型號寫法） | 25 | 8／16 | 98 | 75–5000 | 陶瓷 35oz | 英式復古暖 | Marshall、Vox | A |
| A03 | Celestion | G12M-65 Creamback | Creamback（Celestion 自己的系列名） | 65 | 8／16 | 97 | 75–5000 | 陶瓷 35oz | 英式復古暖 | Marshall | A |
| A04 | Celestion | G12H Anniversary | G12H30（零售與 WGS 頁的叫法） | 30 | 8／16 | 100 | 75–5000 | 陶瓷 50oz | 英式緊實低頻 | Marshall | A |
| A05 | Celestion | Heritage G12H (55) / (75) | Heritage Series 兩種低頻共振版本 | 30 | 8／15 | 100 | 55–5000 ／ 75–5000 | 陶瓷 50oz | 英式緊實低頻 | Marshall | A |
| A06 | Celestion | G12H-75 Creamback | Creamback 系列的 H 磁鐵版 | 75 | 8／16 | 100 | 70–5000 | 陶瓷 50oz | 英式緊實低頻 | Marshall | A |
| A07 | Celestion | G12H-150 Redback | Redback | 150 | 8／16 | 100 | 70–5000 | 陶瓷 50oz | 中性／厚實大餘裕 | 跨系 | A |
| A08 | Celestion | Heritage G12M (55) | Blackback（俗稱；原型是 T1511） | 25 | 8／15 | 96 | 55–5000 | 陶瓷 35oz | 英式復古暖 | Marshall | A |
| A09 | Celestion | G12T-75 | （無常見俗稱） | 75 | 8／16 | 97 | 80–5000 | 陶瓷 35oz | 英式中頻前衝 | Marshall | A |
| A10 | Celestion | Heritage G12-65 | G12-65（不是 Creamback） | 65 | 8／15 | 97 | 80–5000 | 陶瓷 35oz | 英式中頻前衝 | Marshall | A |
| A11 | Celestion | Neo Creamback | （Creamback 的釹磁鐵版） | 60 | 8／16 | 97 | 75–5000 | 釹（Neodymium） | 英式復古暖 | Marshall | A |
| A12 | Celestion | Alnico Blue（目錄名 Blue） | Blue、T530（1959 年原型編號） | 15 | 8／15 | 100 | 75–5000 | Alnico | Alnico 鐘鳴 | Vox、Marshall | A |
| A13 | Celestion | Gold | Alnico Gold | 50 | 8／15 | 100 | 75–5000 | Alnico | Alnico 鐘鳴 | Vox | A |
| A14 | Celestion | Cream | Alnico Cream | 90 | 8／16 | 100 | 75–5000 | Alnico | Alnico 鐘鳴 | Vox | A |
| A15 | Celestion | Ruby | Alnico Ruby | 35 | 8／16 | 100 | 75–5000 | Alnico | Alnico 鐘鳴 | Vox | A |
| A16 | Celestion | Celestion 100 | （Alnico 復刻款） | 30 | 8／16 | 100 | 75–5000 | Alnico | Alnico 鐘鳴 | Vox | A |
| A17 | Celestion | Classic Lead 80 | （G12-80 演進款） | 80 | 8／16 | 99 | 80–5000 | 陶瓷 50oz | 英式中頻前衝 | Marshall | A |
| A18 | Jensen | P12Q | hot dog／sausage（籃架開孔形狀俗稱） | 40 | 8／16／32 | 94.4（8Ω）／96.1（16Ω）／92.3（32Ω） | 未查證（只提供頻響圖） | Alnico | 美式明亮清晰 | Fender | A |
| A19 | Jensen | P12R | （無） | 25 | 8／16 | 93.7（8Ω）／94（16Ω） | 未查證（只提供頻響圖） | Alnico | 美式明亮清晰 | Fender | A |
| A20 | Jensen | P12N | King of Clean Tones（原廠稱號） | 50 | 8／16 | 97.5（8Ω）／97.8（16Ω） | 未查證（只提供頻響圖） | Alnico | 美式明亮清晰 | Fender | A |
| A21 | Jensen | P10R | （10 吋） | 25 | 4／8／16 | 95.1（4Ω）／94.2（8Ω）／94.7（16Ω） | 未查證（只提供頻響圖） | Alnico | 美式明亮清晰 | Fender | A |
| A22 | Jensen | C12N | （無） | 50 | 4／8／16 | 98.4／97.7／97.5 | 未查證（只提供頻響圖） | 陶瓷（ferrite） | 美式明亮清晰 | Fender | A |
| A23 | Jensen | C12Q | （無） | 35 | 8／16 | 93.2（8Ω）／93.9（16Ω） | 未查證（只提供頻響圖） | 陶瓷（ferrite） | 美式明亮清晰 | Fender | A |
| A24 | Jensen | C10R | （10 吋） | 25 | 8 | 93.6 | 未查證（只提供頻響圖） | 陶瓷（ferrite） | 美式明亮清晰 | Fender | A |
| A25 | Jensen | C12K | （Fender OEM 用款） | 100 | 4／8／16 | 99.0（8Ω） | 未查證（只提供頻響圖） | 陶瓷（ferrite） | 中性／厚實大餘裕 | Fender | C |
| A26 | Jensen | Tornado Classic 100 | Jet Series（釹磁鐵） | 100 | 4／8／16 | 98.2／98.5／97 | 未查證（只提供頻響圖） | 釹（Neodymium） | 中性／厚實大餘裕 | 跨系 | A |
| A27 | Jensen | Blackbird 100 | Jet Series（Alnico） | 100 | 8／16 | 97.7（8Ω）／97.1（16Ω） | 未查證（只提供頻響圖） | Alnico | Alnico 鐘鳴 | 跨系 | A |
| A28 | Jensen | Electric Lightning 70 | （常被誤稱為「Fender Lightning」，見命名一節） | 70 | 8／16 | 99（8Ω）／98.1（16Ω） | 未查證 | 未查證 | 未分類（原廠描述不足） | 跨系 | B |
| A29 | Eminence | Texas Heat | American 系列 | 150 | 8（另有 4Ω 版） | 99.4 | 70–4700 | 未查證 | 中性／厚實大餘裕 | Fender | A |
| A30 | Eminence | Swamp Thang | Patriot 系列 | 150 | 8 | 102 | 70–4000 | 陶瓷（ferrite） | 中性／厚實大餘裕 | Fender | A |
| A31 | Eminence | Legend EM12 | Legend 系列（不是 Red Coat） | 200 | 8 | 101.1 | 60–4900 | 陶瓷（ferrite） | 中性／厚實大餘裕 | 跨系 | A |
| A32 | Eminence | Legend 1258 | （與 Fender Special Design 的關係見 B 表） | 75 | 8 | 100.1 | 80–4000 | 未查證 | 未分類（原廠描述不足） | Fender | B |
| A33 | Eminence | The Governor | Red Coat（原廠頁拼成 Redcoat(s)） | 75 | 8 | 102.3 | 80–4200 | 陶瓷（ferrite）56oz | 英式中頻前衝 | Marshall | A |
| A34 | Eminence | The Wizard | Red Coat | 75 | 8 | 102.8 | 80–5300 | 未查證 | 未分類（原廠描述不足） | Marshall | B |
| A35 | Eminence | Cannabis Rex | Patriot 系列（零售頁說法）；大麻纖維錐盆 | 50 | 8 | 102 | 80–4500 | 未查證 | 未分類（原廠描述不足） | 跨系 | B |
| A36 | Eminence | Private Jack | Red Coat（零售頁說法） | 50 | 8 | 101 | 80–5000 | 未查證 | 未分類（原廠描述不足） | 跨系 | B |
| A37 | WGS | Veteran 30 | （V30 的替代品） | 60 | 4／8／16 | 99.84 | 未查證（WGS 只列 T-S 參數） | 未查證 | 英式中頻前衝 | Marshall | A |
| A38 | WGS | ET65 | （零售商稱 British Invasion） | 65 | 4／8／16 | 99.45 | 未查證（WGS 只列 T-S 參數） | 未查證 | 英式復古暖 | Marshall、跨系 | A |
| A39 | WGS | G12C | American 系列 | 75 | 4／8／16 | 99.48 | 未查證（WGS 只列 T-S 參數） | 35oz（材質頁面未標） | 美式明亮清晰 | Fender、Vox | A |
| A40 | WGS | Reaper | Green Beret 的加強版（WGS 說法） | 30 | 4／8／16 | 99.04 | 未查證（WGS 只列 T-S 參數） | 未查證 | 英式緊實低頻 | Marshall | A |
| A41 | Electro-Voice | EVM12L Classic | EVM-12L | 200 | 8 | 100 | 80–5000（約 1.3 立方呎 vented 箱） | 未查證 | 未分類（原廠描述不足） | 跨系 | B |
| A42 | JBL | D120F | （15 吋兄弟款 D130F） | 100（連續節目功率） | 8 | 約 101（紙盆）／103（布邊） | 約 50–8000（二手說法） | Alnico | 中性／厚實大餘裕 | Fender | C |
| A43 | Weber | Alnico Blue Dog | Vox 風格 | 15–100（多種功率版本） | 未逐版確認 | 未查證（頁面未列） | 未查證 | Alnico 40oz（陶瓷版另售） | Alnico 鐘鳴 | Vox | A |
| A44 | Weber | 12A150 | （Jensen P12N 風格） | 25／50 | 未查證 | 未查證 | 未查證 | Alnico 40oz | 美式明亮清晰 | Fender | B |
| A45 | Fane | Ascension F70 | （現行系列） | 70 | 8／16 | 100 | 70–5000 | 陶瓷 59oz | 未分類（原廠描述不足） | 跨系 | A |
| A46 | Fane | Ascension A60 | （現行系列） | 60（目錄標 60） | 8／16 | 100 | 70–5000 | Alnico | 未分類（原廠描述不足） | 跨系 | A |
| A47 | Fane | Ascension A30 | （現行系列） | 30 | 8／16 | 100 | 75–5000 | Alnico | Alnico 鐘鳴 | Vox | A |
| A48 | Fane | Axiom AXA-12 | AXA12（舊款） | 100（AES） | 4／8／16 | 101 | 70–5500 | Alnico | 未分類（原廠描述不足） | 跨系 | B |
| A49 | WGS | Invader 65HV | 源於 Green Beret／Invader 50（WGS 說法） | 65 | 8／16（4Ω 訂製） | 未查證 | 未查證（此頁未列 T-S 或頻響；WGS 文章說通常不公布頻響圖） | 通氣 50oz（材質頁面未標） | 英式復古暖 | Marshall | A |

### 3.2 聲音描述、搭配與備註

| ID | 型號 | 聲音描述（出處已標明） | 常見搭配或使用處 | 備註／命名釐清 | 來源 |
|---|---|---|---|---|---|
| A01 | Vintage 30 | 原廠：細節豐富的複雜泛音、溫暖低頻、有名的豐厚人聲中頻、細節的高頻；1986 年為 Marshall Studio 15 開發，目標是用陶瓷磁鐵做出接近 Alnico 的聲音。 | Marshall 1960AV/BV；Victory MKX 112/212；Bogner 112CP、112OT、212C／212OS／212CB、412ST／412SL（標準 V30）；Helios 212CH／412STH 與 Uberkab 的搭配之一；Bad Cat（衍生款）；Mesa（單賣） | V30 是縮寫俗稱，官方名稱 Vintage 30。Celestion 另有一顆叫 V-Type，是不同喇叭。Marshall 在 1960AV 頁標每顆 70W，Celestion 標 60W。 | [S01]、[S09]、[S58]、[S51]、[S52]、[S69]、[S70]、[S71]、[S72]、[S76] |
| A02 | G12M Greenback | 原廠：加強寬廣的中頻攻擊、收斂的高頻，和弦前衝、主奏沒有 fizz；低頻控制好。 | Marshall 1960AX/BX（G12M-25）；Vox AC30C2、AC15HW1；Bad Cat Cub；Divided by 13 1x12D（G12M）；Matchless HC-30 ESD 2x12；Bogner Goldfinger 2x12（GB25，與 G12H30 搭配）；Helios 4x12 上排；Japan Limited 4x12（與 V30 交錯） | 1965 年問世的 G12M，因背面綠色蓋子被叫 Greenback，現在原廠把 Greenback 放進產品名。 | [S02]、[S10]、[S58]、[S57]、[S56]、[S49]、[S48]、[S69]、[S71]、[S73]、[S74] |
| A03 | G12M-65 Creamback | 原廠：familiar woody G12M 音色，但功率大；低頻更有力、溫暖人聲中頻、crunchy 上中頻、精緻高頻。 | Matchless C-30 212（與 G12H-75 搭配）；Victory MKX Creamback 版 112/212；Bogner 112C；112CPL（零售頁把 Musette 的 G12-65M 寫成 G12M-65，未經官網確認）；Helios 212CH（與 V30 搭配） | 2011 年推出，是「Greenback 的大哥」（原廠說法），不是 1970 年代偶爾出現的奶油色後蓋 G12M。 | [S03]、[S10]、[S09]、[S46]、[S51]、[S52]、[S73]、[S78] |
| A04 | G12H Anniversary | 原廠：強烈的低頻和有力的低中頻、攻擊性的上中頻、冷靜的高頻；常單獨用，或與 Blue/Gold 搭配，是精品音箱常用款。 | Divided by 13 1x12F／2x12F；Matchless HC-30 ESS（客製 G12H30）；WGS Reaper 是它的 drop-in 替代；Bogner 112OT-P／Atma 1x12（寫 G12H30）、112OL／112OL-P／Goldfinger 2x12（寫 G12H 或 G12H30；確切變體未查證） | 為 70 週年再版的 G12H。與下面 Heritage G12H（55／75）不是同一顆。 | [S05]、[S33]、[S49]、[S47]、[S71]、[S72]、[S73] |
| A05 | Heritage G12H (55) / (75) | 原廠 2026 目錄只列規格與 Heritage 系列介紹（早期設計的重現），沒有逐顆聲音描述；(55) 與 (75) 指低頻共振。 | 未查證 | 分類沿用 G12H 家族；個別聲音描述原廠目錄未提供。 | [S09] |
| A06 | G12H-75 Creamback | 原廠：G12H 的聲音加上 Creamback 的功率；低頻比 G12M-65 更緊，高頻更有衝擊；適合主奏，4x12 很大聲。 | Matchless C-30 212；Mesa 商店單賣 | — | [S04]、[S46]、[S39] |
| A07 | G12H-150 Redback | 原廠：極高功率承受；低頻緊實受控、中頻細緻、高頻較放鬆；pedal/combo 下很多乾淨音色，接 100W 頭也可。 | 未查證 | 雖然是 G12H 命名，聲音描述偏乾淨與大餘裕，所以我分到 C6。 | [S09] |
| A08 | Heritage G12M (55) | 原廠：附低頻共振 55Hz 的 bass cone，1970 年代中期音色、傳奇黑色後蓋；Paul Kossoff 與 T1511 連在一起。 | 未查證 | Blackback 是 1970 年代 Greenback 的後蓋顏色變體；Celestion 說三種顏色（Black/Grey/Cream）本質上都是 Greenback。 | [S09] |
| A09 | G12T-75 | 原廠：龐大且受控的低頻、攻擊性中頻、柔化的高頻；為高增益設計；Yngwie Malmsteen、Joe Satriani 使用。 | Marshall 1960A/B（原廠頁寫 4×G12T-75）；Bogner Uberkab 412STU（與 V30 交錯） | — | [S06]、[S58]、[S75]、[S77] |
| A10 | Heritage G12-65 | 原廠：快速的 attack、低頻受控、精確的中頻與清脆高頻、aggressive crunch；1970 年代末為 4x12 設計。 | 未查證 | 與 G12M-65 Creamback 是兩顆不同喇叭（共振 85Hz vs 75Hz，頻響 80 vs 75）。 | [S08]、[S09] |
| A11 | Neo Creamback | 原廠：與傳統 Creamback 同樣的低頻衝擊、溫暖人聲中頻與甜高頻，重量約一半，推到底有 race-car growl。 | 未查證 | — | [S09] |
| A12 | Alnico Blue（目錄名 Blue） | 原廠：高頻光彩與閃亮、上中頻會唱、低中頻略凹、低頻圓潤；被推時有漂亮的音樂性壓縮。 | Vox AC30C2X、AC15HW1X；Divided by 13 2x12F（選配 G12 Blue）；早期 Marshall（銀色版 T652，用在 1962 Bluesbreaker） | T530 是原廠對 Vox AC15/AC30 搭載款的編號；Marshall 用的銀色塗裝版是 T652（原廠敘述）。 | [S07]、[S09]、[S57]、[S49] |
| A13 | Gold | 原廠：高頻較柔、上中頻人聲更明確；低頻與低中頻投射強，是 Alnico 裡最有衝擊的。 | Mesa 商店單賣；Celestion 建議與 G12H Anniversary 並用 | — | [S09]、[S05]、[S39] |
| A14 | Cream | 原廠：從 1W 到 90W 音箱都適用；平滑、精緻的中頻，細膩的高解析人聲。 | Mesa 商店單賣 | — | [S09]、[S39] |
| A15 | Ruby | 原廠：Celestion Alnico 裡最溫暖，柔和高頻、平滑復古中頻；適合中功率 combo。 | 未查證 | — | [S09] |
| A16 | Celestion 100 | 原廠：盛開的低頻、鈴聲般的鐘鳴高頻、甜美閃爍的 presence；英國手工，以 1936 年 G12／T530 為藍本。 | 未查證 | — | [S09] |
| A17 | Classic Lead 80 | 原廠：低頻受控、高低頻之間的低中頻有衝擊、中頻攻擊強，高頻有輕微滾降，適合主奏。 | Bogner 112CPS 標準；Shiva 1x12 combo（說明書：約 2002 年 6 月前 8Ω，之後 16Ω） | Mesa C90 與它的關係只在論壇看到（相近但不同），未查證。 | [S09]、[S70]、[S72]、[S79] |
| A18 | P12Q | 原廠：溫暖均衡、上中頻有咬感；適用 country、jazz 到搖滾藍調；常見於 Tweed Deluxe、Ampeg Jet、Gibson GA-20。 | Tweed Deluxe 類、Ampeg Jet、Gibson GA-20（原廠敘述） | — | [S11] |
| A19 | P12R | 原廠：明亮有色彩、cut 與閃亮感好、容易破音；Tweed 時代低功率 combo 的經典選擇。 | Fender、Epiphone、Ampeg 早期低功率 combo（原廠敘述） | — | [S13] |
| A20 | P12N | 原廠：高頻清澈、中頻透明、低頻有力而緊；過載時是明亮多彩的 crunch。 | Fender Tweed Twin（原廠敘述）；Two-Rock 創辦人也提到原型期用過 P12N | — | [S12]、[S43] |
| A21 | P10R | 原廠：閃爍而有喉音的聲音，Tweed 時代的標誌之一，4x10 Bassman、4x10 Super、3x10 Bandmaster 用。 | Tweed Bassman 4x10、Super、Bandmaster 3x10（原廠敘述） | Jensen 稱它啟發了英式音色的開端。 | [S14] |
| A22 | C12N | 原廠：Blackface 時期的最高階 12 吋；高頻清楚、中頻紮實、低頻有力；Twin、Bassman、Bandmaster 風格音箱用。 | Twin、Bassman、Bandmaster 風格（原廠敘述） | Jensen 說 AlNiCo 價格過高後，Fender 等廠中期改用它。 | [S15] |
| A23 | C12Q | 原廠：平衡溫暖卻很有咬感；Fender、Ampeg、Silvertone、Supro 都曾用。 | Fender、Ampeg、Silvertone、Supro（原廠敘述） | — | [S16] |
| A24 | C10R | 原廠：鈴聲般的色彩感，推過載時變粗獷；Blackface Princeton／Princeton Reverb 的喇叭。 | Princeton、Princeton Reverb（原廠敘述） | — | [S17] |
| A25 | C12K | 零售頁轉載原廠敘述：1990 年代初 Jensen 自行開發，聲音受 Jensen 陶瓷款啟發但更強；以中頻為主，直接紮實；Fender 多款音箱使用。 | Fender Deluxe Reverb 再版（評論者說法，零售頁）；多款 Fender（Amplified Parts 轉載原廠敘述） | 這是 Jensen 型號 C12K，不是 Fender 自家型號。 | [S21] |
| A26 | Tornado Classic 100 | 原廠：均衡、清晰、順滑、低頻有力，動態與 headroom 優秀；聲音像 AlNiCo；適合開放、封閉與 ported 音箱。 | 未查證 | 另有 Tornado Stealth 100、Tornado Special Edition（均 100W，原廠頁有規格）。 | [S18] |
| A27 | Blackbird 100 | 原廠：Jensen 最受推崇的款式之一，Alnico 吉他喇叭裡功率最高（100W）；低頻強而暖、中頻均衡、高頻閃亮兼具鐘鳴與順滑。 | 未查證 | — | [S19] |
| A28 | Electric Lightning 70 | 我只讀到規格摘要；原廠聲音描述未讀。 | 未查證 | — | [S20] |
| A29 | Texas Heat | 原廠：暖厚的美式音色、低頻厚實、清脆中頻、高頻有咬感，帶一點英式風味；breakup 中等。 | 未查證 | — | [S22] |
| A30 | Swamp Thang | 原廠：非常有力、厚實粗壯，touch sensitive、sustain 好、低頻驚人；為重型與降調、7 弦設計。 | 未查證 | Eminence 把它標為「American」。 | [S23] |
| A31 | Legend EM12 | 原廠：極乾淨、大而圓的低頻、溫暖平滑的中高頻，較中性，讓你聽到更多琴與音箱本身。 | 未查證 | — | [S24] |
| A32 | Legend 1258 | 只讀到規格摘要；原廠聲音描述未讀。 | Fender Hot Rod Deluxe 的 Special Design 喇叭被論壇認為是它的 50W 版（二手說法） | — | [S29] |
| A33 | The Governor | 原廠：經典英式音色，厚而粗獷、中頻很多；低頻緊，是美式老音箱的自然升級。 | 未查證 | 搜尋結果另有 Governor MKII（75W、16Ω、99dB、80–4500，零售頁），未逐頁驗證。 | [S25] |
| A34 | The Wizard | Eminence 頁標示為 British；我只讀到規格摘要，沒有讀到聲音描述。 | 未查證 | — | [S26] |
| A35 | Cannabis Rex | 我只讀到規格摘要，沒有讀到聲音描述。 | 未查證 | 常被誤記為 150W；規格表是 50W。 | [S27] |
| A36 | Private Jack | 我只讀到規格摘要，沒有讀到聲音描述。 | 未查證 | — | [S28] |
| A37 | Veteran 30 | WGS 自述：比 Celestion V30 在上中頻更好，抹平了 V30 惡名昭彰的上中頻尖峰。這是廠商說法。 | 未查證 | — | [S30] |
| A38 | ET65 | WGS 自述：奶油般的低頻、緊中頻、閃亮高頻；古典搖滾、鄉村、藍調；可從 G12-65 升級。 | PRS 30、Magnatone（WGS 頁面） | — | [S31]、[S34] |
| A39 | G12C | WGS 自述：典型的美式工作馬，低頻有衝擊、高頻有音樂性；適合美式 clean。 | Vox AC15C Limited Edition（2019 起，WGS 頁面與 Builders 頁） | WGS 頁面只寫 35 oz magnet，沒寫磁鐵材質。 | [S32]、[S34] |
| A40 | Reaper | WGS 自述：Celestion G12H30 Anniversary 的 drop-in 替代；像打了類固醇的 Green Beret；cone breakup 比 Green Beret 晚。 | 未查證 | — | [S33] |
| A41 | EVM12L Classic | 我讀到規格摘要；沒有讀到原廠聲音描述（原廠規格表也未標磁鐵材質）。 | 未查證 | — | [S35] |
| A42 | D120F | 二手來源：Twin Reverb 裡原廠 D120F 緊、乾淨、清晰、近 hi-fi、中頻略凹、clean headroom 高，但可能偏亮或刺。這是評論／論壇說法，不是 JBL 規格。 | Fender Twin Reverb（選配） | 我沒讀到 JBL 原廠現行規格頁。 | [S36] |
| A43 | Alnico Blue Dog | Weber 自述：功率越高越暖越平滑；15W 偏攻擊偏亮、100W 暖而清晰。 | 未查證 | Weber 另有 Silver Bell（Marshall 風格）。 | [S37] |
| A44 | 12A150 | Weber 自述（經搜尋摘要）：溫暖平滑、有衝擊，1950 年代末到 1960 年代初 Jensen P12N 風味。 | 未查證 | — | [S38] |
| A45 | Ascension F70 | 原廠目錄只有定位介紹，沒有可歸類的聲音描述。 | 未查證 | — | [S40] |
| A46 | Ascension A60 | 原廠目錄描述只讀到片段，不歸類。 | 未查證 | 目錄總表把系列統稱 70W；單頁規格表寫 A60 為 60W。 | [S40] |
| A47 | Ascension A30 | 原廠：經典復古吉他音色、Alnico 鐘鳴、細緻高頻。 | 未查證 | 與 Vox 的連結是我依 Alnico 與「復古」描述的歸類，不是原廠說法。 | [S40] |
| A48 | Axiom AXA-12 | 只有規格摘要。 | 未查證 | 舊款；現行 Fane 目錄為 Ascension 系列。 | [S41] |
| A49 | Invader 65HV | 原廠：源於 Green Beret 與 Invader 50 譜系，保留前代的 rock and roll 個性，但提高功率，並用通氣 50oz 磁鐵換來更高 SPL 與散熱；描述為中頻複雜、高頻順滑閃爍、低頻存在感強，對演奏動態很敏感。 | 未查證 | 只列 65HV 一列。Invader 50 是前代：官網寫 50W，是 Green Beret 較甜、較 cream 的版本，並公布 SPL 99.03 dB 與 T-S（Fs 82.67Hz 等）。65HV 官網沒列靈敏度與頻響，不能沿用 50 的數字。 | [S66]、[S67]、[S68] |

---

## 4. B 表：品牌專用／OEM 標示喇叭

「實際製造商」欄後面括號是我能確認到什麼程度：官方＝廠商官網（或喇叭廠官網）自己寫的；二手＝零售商、媒體或論壇轉述；未查證＝找不到。

| ID | 品牌 | 喇叭／箱 | 實際製造商 | 製造商確認度 | 功率 W | 阻抗 Ω | 靈敏度 dB | 頻響 Hz | 磁鐵 | 聲音類型 | 家系（Emil 框架，意見） | 查證 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B01 | Two-Rock | TR12（= WGS 12-65B） | WGS（WGS Builders 頁：built to Two-Rock specs，僅 Two-Rock 直售） | 官方（WGS） | 100 | 8 | 99.94 | 未查證（未公布） | 未查證 | 中性／厚實大餘裕 | Fender、跨系 | A |
| B02 | Two-Rock | TR10／TR15 | 未查證 | 未查證 | 未查證（箱：3x10 195W/4Ω；4x10 260W/8Ω；1x15 100W/8Ω） | 見箱規格 | 未查證 | 未查證 | 未查證 | 未分類（原廠描述不足） | Fender、跨系 | A |
| B03 | Tone King | Tone King「33」12" | Eminence（Tone King 官方：Made by Eminence） | 官方 | 未查證（Tone King 未公布；零售商轉述 60W） | 8 | 未查證 | 未查證 | 陶瓷 | 未分類（原廠描述不足） | Fender | A |
| B04 | Roland | JC-22 內建 2×6.5" | 未查證（Roland 只寫 custom-designed） | 未查證 | 未查證（整機 30W 立體聲） | 未查證（repo 報告寫 8Ω 預估，未驗證） | 未查證 | 未查證 | 未查證 | 未分類（原廠描述不足） | 跨系 | A |
| B05 | Fender | Special Design 12"（Eminence 製） | Eminence（零售頁與論壇說法） | 二手 | 75（零售頁；Hot Rod Deluxe 版論壇說 50W） | 8 | 未查證（未公布；Legend 1258 為 100.1，兩者關係未證實） | 未查證 | 未查證 | 未分類（原廠描述不足） | Fender | C |
| B06 | Matchless | HC-30 ESS 1x12 箱 | Celestion G12H30 客製／內部改裝 | 二手（零售頁轉述廠商文案） | 未查證（客製 G12H30；Celestion 原版 G12H Anniversary 為 30W） | 8 | 未查證 | 未查證 | 陶瓷 | 英式緊實低頻 | Vox | C |
| B07 | Matchless | HC-30 ESD 2x12 箱 | Celestion G12H30 客製 + G12M Greenback（零售頁） | 二手 | 60（箱） | 4（箱） | 未查證 | 未查證 | 陶瓷 | 英式緊實低頻 | Vox | C |
| B08 | Matchless | C-30 212 combo | Celestion G12H-75 Creamback + G12M-65 Creamback（原廠） | 官方 | 75 + 65 | 8 + 8，並聯 4Ω | 97–100（依兩顆） | 70–5000／75–5000 | 陶瓷 | 英式緊實低頻 | Vox | A |
| B09 | Mesa/Boogie | Celestion Custom 90（C90／Black Shadow／MC-90） | Celestion（英國製，Mesa 獨佔） | 官方（Mesa） | 90 | 8／16 | 99 | 80–5000 | 陶瓷 50oz | 英式中頻前衝 | 跨系 | A |
| B10 | Bogner | 各箱／combo 搭載（市售 Celestion；無查到自家型號） | Celestion（V30、G12M-65、G12H／G12H30、G12M Greenback／GB25、Classic Lead 80、G12T-75 等，見 A 表） | 二手（授權代理商／零售商；Bogner 官網本次無法讀取） | 見 A 表與各箱額定 | 常見 8 或 16（依箱） | 見 A 表 | 見 A 表 | 陶瓷（依搭載） | 英式中頻前衝 | 跨系 | C |
| B11 | Dr. Z | Z-12 | Dr. Z 與 Eminence 合作設計 | 官方（Dr. Z） | 未查證 | 8 | 未查證 | 未查證 | 陶瓷 | 未分類（原廠描述不足） | Fender | A |
| B12 | Magnatone | Custom 12" Ceramic | WGS（Guitar World／零售頁說法） | 二手 | 未查證 | 8（Twilighter 輸出 8Ω） | 未查證 | 未查證 | 陶瓷 | 未分類（原廠描述不足） | Fender、跨系 | B |
| B13 | Magnatone | Super Fifty-Nine 用 ET90 | WGS ET90 | 二手（Guitar World） | 未查證 | 未查證 | 未查證 | 未查證 | 未查證 | 未分類（原廠描述不足） | Marshall、跨系 | B |
| B14 | Divided by 13 | 1x12F／1x12D／2x12F 箱 | Celestion G12H（1x12F）；G12M（1x12D）；2x12F 可選 G12M、G12H、G12 Blue | 官方 | 見 Celestion 對應型號 | 8（箱） | 未查證 | 未查證 | 陶瓷／Alnico | 英式緊實低頻 | Fender、跨系 | A |
| B15 | Victory | MKX 112／212 | Celestion Vintage 30 | 官方（經搜尋摘要） | 60（112）／120（212） | 16 | 100 | 70–5000 | 陶瓷 50oz | 英式中頻前衝 | 跨系 | B |
| B16 | Bad Cat | Hot Cat 1x12 箱的客製 Celestion | Celestion（Bad Cat 專用，V30 為基礎） | 二手（經搜尋摘要） | 約 60–65 | 8 | 未查證 | 未查證 | 陶瓷 | 英式中頻前衝 | Vox | B |
| B17 | Marshall | 1960A／B 與 AV／BV 與 AX／BX 箱 | Celestion | 官方（經搜尋摘要） | G12T-75×4＝300W；V30×4＝280W（Marshall 寫 70W/顆）；G12M-25×4＝100W | 16／4（單聲道）、8（立體聲） | 見 A 表 | 見 A 表 | 陶瓷 | 英式中頻前衝 | Marshall | B |
| B18 | Vox | AC30／AC15 搭載 | Celestion G12M Greenback 或 Alnico Blue；AC15C1 限量版用 WGS G12C | 官方 | 見 A 表 | AC30 兩顆 8Ω（接 16Ω 輸出）；AC15HW 單顆 16Ω | 見 A 表 | 見 A 表 | 陶瓷／Alnico | Alnico 鐘鳴 | Vox | B |
| B19 | Boss | Katana-50 Gen 3／Katana-100 MkII | 未查證（Boss 只寫 custom 12"） | 未查證 | 未查證 | 未查證 | 未查證 | 未查證 | 未查證 | 未分類（原廠描述不足） | 跨系 | B |
| B20 | Hiwatt | Custom 50 箱的 Fane 50W 喇叭 | Fane（論壇說法） | 二手（論壇） | 50（論壇） | 未查證 | 未查證 | 未查證 | 未查證 | 未分類（原廠描述不足） | 跨系 | C |

### 4.1 聲音描述、搭配與備註

| ID | 型號 | 聲音描述（出處已標明） | 常見搭配或使用處 | 備註／命名釐清 | 來源 |
|---|---|---|---|---|---|
| B01 | Two-Rock TR12（= WGS 12-65B） | Two-Rock 2008 年訪談：選「最準確、沒什麼上色」的喇叭，讓你聽見音箱本身。這是設計哲學，不是 TR12 專屬聲音描述。 | Two-Rock 1x12、2x12 箱；Two-Rock 各 combo／箱 | 早期（2008 訪談）Two-Rock 說用的是 Eminence 型號的變體，現行 TR12 依 WGS 官網是 WGS 代工。「Eminence 做的」只對舊時期成立。Fs 100.14Hz、Qts 0.69。 | [S42]、[S34]、[S43] |
| B02 | Two-Rock TR10／TR15 | 未查證 | Two-Rock 3x10、4x10、1x15 箱 | 單顆規格 Two-Rock 頁只公布 12 吋 TR12。 | [S42] |
| B03 | Tone King Tone King「33」12" | Tone King 行銷詞：詳細泛音、溫暖低頻、人聲般中頻（非規格）。 | Tone King Imperial MKII、各 Tone King combo | Tone King 說每台 combo 都配「custom-voiced 12" Eminence」。型號叫 Tone King 33。我沒找到其與 Eminence 現行型號的官方對照。 | [S44] |
| B04 | Roland JC-22 內建 2×6.5" | 未查證 | Roland JC-22 | Roland 官方頁只說兩顆客製 6.5 吋，沒有公布廠商與電氣規格。 | [S45]、[S64] |
| B05 | Fender Special Design 12"（Eminence 製） | 未查證 | Fender Hot Rod 系列、其他 Fender 型號 | Fender 零件號 0071298000（零售頁）。不是 Jensen。 | [S29] |
| B06 | Matchless HC-30 ESS 1x12 箱 | 依 G12H 家族分類。 | Matchless HC-30 搭配 1x12 ESS | 廠商文案說喇叭在內部改裝，改了什麼未公布。 | [S47] |
| B07 | Matchless HC-30 ESD 2x12 箱 | 混搭。 | Matchless HC-30 搭配 2x12 ESD | — | [S48] |
| B08 | Matchless C-30 212 combo | 兩顆不同喇叭並聯。 | Matchless C-30 2x12 combo | 這是 combo，不是 HC-30 頭配箱。 | [S46]、[S03]、[S04] |
| B09 | Mesa/Boogie Celestion Custom 90（C90／Black Shadow／MC-90） | Mesa 說明：低頻緊實受控、豐富的高低頻與低中頻、有權威的中頻攻擊、強勢又不刺耳的高頻；適合開放背與 ported 箱。 | Mesa 開放背箱、Widebody 封閉箱 | Mesa 自己說它常被稱 Black Shadow 或 MC-90。Fs 85Hz。 | [S39] |
| B10 | Bogner 各箱／combo 搭載（市售 Celestion；無查到自家型號） | 多數標準搭載是 V30 或 V30 混搭；不是單一聲底，細節見 used 與 A 表。 | 112CP：V30 16Ω 60W。112C：G12M-65 Creamback。112CPL（配 Ecstasy 3534）：Musette 寫 G12-65M，Music Plant 寫成 G12M-65 Creamback（對應未經官網確認）。112CPS（配 Shiva）：Classic Lead 80 16Ω。112OT：V30 8Ω；112OT-P／Atma 1x12：G12H30 8Ω；112OL／112OL-P：G12H 30W 8Ω。212C／212OS／212CB 標準：2×V30 120W 8Ω（Oversized 212C 可選開放背）。212CH（Helios）：V30 + Creamback 65，8Ω。212 Goldfinger（212GFO）：對角安裝 G12H30 + Greenback 25，50W 8Ω（不適 Goldfinger 90）。412ST／412SL 標準：4×V30 240W 16Ω；Japan Limited：V30 與 Greenback 25 上下交錯。412STH／412SLH（Helios）：上排兩顆 Greenback、下排兩顆 V30。Uberkab 412STU：V30 與 G12T-75 交錯 X 排列（零售頁對 8Ω／16Ω、功率數字不一致）。Shiva 1x12 combo：Classic Lead 80（說明書：約 2002 年 6 月前 8Ω，之後 16Ω）。 | 沒查到 Bogner 自家型號或已證實的客製規格單體。4x10 開放箱 EGM 寫 custom Eminence，型號未查證，後來零售也見過 Weber，不能當成固定單體。G12H／G12H30 對應哪一個 Celestion 變體未查證。Bogner 官網 bogneramplification.com 本次無法讀取（bot 牆），以上來自授權代理商、代管規格表與零售頁。 | [S52]、[S69]、[S70]、[S71]、[S72]、[S73]、[S74]、[S75]、[S76]、[S77]、[S78]、[S79] |
| B11 | Dr. Z Z-12 | 未查證 | Z-Lux、Cure；Dr. Z 箱選配 | Dr. Z 頁面說是客製 12 吋陶瓷喇叭。 | [S53] |
| B12 | Magnatone Custom 12" Ceramic | Magnatone 行銷詞：custom-voiced。 | Twilighter、Traditional 1x12 箱 | Magnatone 官網寫 Custom 12" Ceramic Magnet，沒寫廠商。 | [S54] |
| B13 | Magnatone Super Fifty-Nine 用 ET90 | 未查證 | Super Fifty-Nine 2x12 | ET90 規格我沒讀到 WGS 頁。 | [S55] |
| B14 | Divided by 13 1x12F／1x12D／2x12F 箱 | 依 G12H 家族分類。 | FTR 37 的 2x12F（零售頁：G12H 30W + G12 Alnico Blue） | 官方只寫 G12H／G12M，沒寫是 Anniversary、Heritage 還是舊 G12H，所以對應規格未查證。 | [S49]、[S50] |
| B15 | Victory MKX 112／212 | 依 V30。 | Victory MKX 頭配箱 | 另有 Creamback 版：G12M-65，112 為 65W/16Ω，212 為 130W/16Ω。 | [S51] |
| B16 | Bad Cat Hot Cat 1x12 箱的客製 Celestion | 依 V30 衍生。 | Hot Cat 1x12；Cub 1x12 用 Celestion Greenback | 我沒讀到 Bad Cat 頁面本文，來源是搜尋結果摘要。 | [S56] |
| B17 | Marshall 1960A／B 與 AV／BV 與 AX／BX 箱 | 依 G12T-75、V30、Greenback。 | Marshall 4x12 箱 | — | [S58] |
| B18 | Vox AC30／AC15 搭載 | 依 Alnico Blue／Greenback。 | AC30C2（Greenback）、AC30C2X（Alnico Blue）、AC15HW1（Greenback）、AC15HW1X（Alnico Blue） | 我讀到的是搜尋摘要引用的說明書。 | [S57]、[S34] |
| B19 | Boss Katana-50 Gen 3／Katana-100 MkII | 未查證 | Katana 系列 | 廠商、阻抗與瓦數均未公布。 | [S59] |
| B20 | Hiwatt Custom 50 箱的 Fane 50W 喇叭 | 未查證 | SE4122／SE4123 箱 | 官方未查證；只有論壇。Fane 現行目錄沒有這顆。 | [S60] |

---

## 5. 命名釐清（俗稱 vs 正式型號）

| 名稱 | 釐清 | 來源 |
|---|---|---|
| Greenback／G12M／G12M-25 | G12M 是 1965 年問世的 Celestion 第一顆陶瓷磁鐵吉他喇叭，因背面綠色蓋子被叫 Greenback（Celestion 官方部落格）。目前原廠產品名就叫「G12M Greenback」，25W、98dB。Marshall 的 1960AX/BX 頁面把它寫成 G12M-25。 | [S02][S10][S58] |
| Creamback | 現在是 Celestion 自己的系列名：2011 年推出的 G12M-65 Creamback（65W、97dB），Celestion 稱它是 Greenback 的「大哥」。另一個意思是 1970 年代初 Celestion 缺綠色塗料時，曾把後蓋做成黑色、灰色、奶油色，這些「Blackback／Greyback／Creamback」本質上都是 Greenback。所以「老 Creamback」不等於 G12M-65。 | [S10] |
| G12M-25 vs G12M-65 | -25＝Greenback：25W、98dB、頻響 75–5000Hz。-65＝Creamback：65W、97dB、頻響 75–5000Hz，磁鐵同為 35oz 陶瓷。原廠說兩者「同一家族」但不完全相同，-65 低頻更有力。更早的原型 G12M 是 20W（原廠部落格）。 | [S02][S03][S10] |
| G12H 家族 | G12H Anniversary（30W、100dB，70 週年再版；零售商與 WGS 稱 G12H30）、Heritage G12H (55)/(75)（30W，55／75Hz 低頻共振版）、G12H-75 Creamback（75W）、G12H-150 Redback（150W）是不同喇叭。H＝heavy（重磁鐵）。 | [S05][S09][S04][S33] |
| Blackback | Heritage G12M (55) 的俗稱；原型是 T1511（附 55Hz bass cone），與 Free 的 Paul Kossoff 連在一起（Celestion 2026 目錄）。 | [S09] |
| V30／Vintage 30／V-Type | V30 是縮寫俗稱。Celestion 另有一顆叫 V-Type，不是同一顆。Celestion 標 Vintage 30 為 60W；Marshall 在 1960AV 頁寫每顆 70W，兩邊額定不同。 | [S01][S09][S58] |
| G12-65 vs G12M-65 | Heritage G12-65（頻響 80–5000、共振 85Hz，為 4x12 設計的硬搖滾喇叭）和 G12M-65 Creamback（頻響 75–5000、共振 75Hz，走 Greenback 路線）是兩顆不同喇叭，不要混為一談。G12T-75 又是第三顆。 | [S08][S03][S06] |
| Pre-Rola／Rola | 「Pre-Rola」是收藏圈對標籤寫 Celestion Ltd, Thames Ditton 的 Greenback 的俗稱，約 1966 年到 1971 年 4 月；不是「Rola 公司接手之前」。1971 年 4 月起是 Rola 標籤（Ipswich 生產）。這兩個詞出自收藏網站（二手來源），Celestion 官方資料沒用。 | [S61][S62] |
| Alnico Blue／Blue／T530 | 目錄名稱是 Celestion Blue（Alnico 系列）。T530 是它的 1959 年原型編號，裝在 Vox AC15/AC30。Marshall 用過銀色版本 T652（Bluesbreaker）。 | [S07][S09] |
| Black Shadow／C90／MC-90／Custom 90 | Mesa 專用的 Celestion Custom 90（90W、99dB、80–5000Hz），Mesa 自己說常被稱為 Black Shadow 或 MC-90。與 Celestion 的 Classic Lead 80（80W、99dB）規格相近但不同；兩者關係只有論壇說法，未查證。 | [S39][S09] |
| Two-Rock TR12 | Two-Rock 的名稱 TR12，Two-Rock 規格寫 1265B。WGS 的 Builders 頁寫：12-65B 是 WGS 依 Two-Rock 規格做的，只有 Two-Rock 直售。你聽到的「Eminence 做的」是 2008 年 Two-Rock 訪談的說法（當時用 Eminence 型號的變體），不是現行說法。 | [S42][S34][S43] |
| Fender Lightning | 我沒找到 Fender 自家叫 Lightning 的喇叭。Jensen 有 Jet 系列的 Electric Lightning（12" 70W，規格表在 A 表）；Fender 也確實用過 Jensen 的喇叭，但「Fender Lightning＝Jensen Electric Lightning」這個對應我沒有查到證據，未查證。 | [S20][S21] |
| Fender Special Design | Fender 零件號 0071298000 的 12 吋 Eminence 製喇叭，零售頁寫 75W、8Ω；論壇說 Hot Rod Deluxe 用的是 50W 版。與 Eminence Legend 1258（75W、100.1dB）的關係只來自論壇，未證實。 | [S29] |
| Eminence「Red Coat」系列 | Eminence 的 Governor 屬 Redcoat(s) 系列；Legend EM12 屬 Legend 系列，不是 Red Coat；Swamp Thang 屬 Patriot 系列。Wizard、Private Jack 屬 Red Coat 是零售頁與搜尋摘要的說法，我沒逐頁驗證。Cannabis Rex（大麻纖維錐盆）也是零售頁標 Patriot。 | [S25][S24][S23][S26][S28][S27] |
| Jensen Tornado／Blackbird | 兩者都是 Jensen Jet 系列：Tornado 用釹磁鐵，Blackbird 用 Alnico。 | [S18][S19] |
| Tone King 33 | Tone King 官網把 Imperial MKII 的喇叭寫成「Custom 12" 8Ω 陶瓷磁鐵 'Tone King 33'，Eminence 製」。型號 33 與 Eminence 公開型號的對照，我沒找到官方資料。 | [S44] |
| Invader 65HV／Invader 50 | 都是 WGS 型號。65HV 官網寫源於 Green Beret 與 Invader 50 譜系，65W，8／16Ω（4Ω 訂製），通氣 50oz 磁鐵；官網此頁沒列靈敏度、頻響或 T-S。Invader 50 是前代（50W），官網有 SPL 99.03 dB 與 T-S，這些數字不能沿用到 65HV。 | [S66][S67][S68] |
| Bogner 箱的喇叭 | 目前查到的 Bogner 箱／combo 都是市售 Celestion（V30、Creamback、G12H／G12H30、Greenback、Classic Lead 80、G12T-75 等），沒查到 Bogner 自家型號。112CPL 的 G12-65M 被零售頁寫成 G12M-65 Creamback，未經官網確認。G12H／G12H30 對應哪一個 Celestion 變體未查證。 | [S69][S70][S71][S52][S78] |

---

## 6. 與 Emil 的器材與用途的關係（推論，不是事實）

### 6.1 已查證的事實

- **Tone King Imperial MKII（前級效果器）：** Emil 手上的 Imperial MKII 是 Imperial Tri-tube **Preamp 踏板**（內建 Zero Watt Power Amp 與 IR／cab sim），不是 combo 音箱，所以**沒有實體喇叭**，不列入喇叭單體比較；他目前透過它的 cab sim 接耳機使用（Emil 於 2026-12-06 確認）。[S63]
- **附註：** Tone King 另有 Imperial MKII combo 音箱，官網寫 20W、1×12、喇叭是 Eminence 製的 8Ω 陶瓷磁鐵 Tone King 33；這是另一台產品，不是 Emil 用的那台。[S44]
- **Roland JC-22：** 兩顆 Roland 客製 6.5 吋，30W 立體聲；廠商與電氣規格未公布，所以放不進 A 表的比較。[S45][S64]
- **Emil 正在考慮的四台頭，各家「自家喇叭」：**
  - Victory MKX：自家箱用 Celestion Vintage 30（60W／16Ω，112；212 為兩顆 120W），或 Creamback（G12M-65）版。[S51]
  - Matchless HC-30：1x12 ESS 為客製 Celestion G12H30，2x12 ESD 為 G12H30 加 G12M Greenback（零售頁說法，廠商未公布改裝內容）。[S47][S48]
  - Two-Rock Studio Overdrive：TR12（WGS 12-65B，100W、8Ω、99.94dB）。[S42][S34]
  - Divided by 13 FTR 37：箱可選 Celestion G12H、G12M、G12 Blue；零售頁的配對是 G12H 加 G12 Alnico Blue。[S49][S50]

### 6.2 推論（我的歸納，請 Emil 自行判斷）

- **用負載盒或耳機錄音時：** 實體喇叭不會進到聲音裡，喇叭的「聲音個性」要靠 IR 選擇。這份 survey 的用法是：選 IR 時對照喇叭類型（例如 Greenback 類、Alnico 類、V30 類），不是選實體喇叭。若之後用麥克風收箱或要在現場用，才輪到實體喇叭。（推論）
- **Jazz、Neo Soul、Funk：** 需要的是 clean headroom 和清楚的高頻，分類 C5（Jensen 風格）與 C6（中性大餘裕）的方向較合：例如 Jensen P12N／C12N 風格、Eminence Legend EM12、Two-Rock TR12、JBL D120F 風格。V30 這類 C1 在低增益下可能偏硬，不少評論這樣說，但這是意見，不是規格。（推論）
- **Post Rock、Fusion：** 常需要乾淨到輕度破音的動態、疊很多效果器；Greenback／Creamback（C2）和 Alnico（C4）的「容易早破音、高頻柔」可能好用，要主奏拉出來時 G12H 系（C3）更緊。（推論）
- **Tone King 33 與 Two-Rock TR12：** Two-Rock 2008 年訪談說他們選「沒什麼上色」的喇叭；Tone King 只說 custom-voiced。兩者都沒有公布完整規格，不能用數字比較；要比聲音只能聽或看 IR。（推論）

---

## 7. 未查證缺口

- Jensen 全系列：官方只給頻響圖，沒有標數字頻響範圍。
- Two-Rock TR12：頻響範圍、磁鐵材質、錐盆；TR10、TR15 單顆規格；與 Eminence 舊款的對應。
- Tone King 33：功率（零售商說 60W，未證實）、靈敏度、頻響、與 Eminence 公開型號對照。
- Roland JC-22 內建 6.5 吋：製造商、阻抗、靈敏度、功率分配（repo 報告的 8Ω 是預估）。
- Fender Special Design：靈敏度、與 Legend 1258 是否等同、Hot Rod Deluxe 版的瓦數。
- Dr. Z Z-12、Magnatone Custom 12"、WGS ET90：功率、靈敏度、頻響。
- Matchless HC-30：客製 G12H30 的實際改動；ESD 的組合只有零售頁。
- Eminence Wizard、Cannabis Rex、Private Jack、Legend 1258 的聲音描述；Wizard 等只讀到搜尋摘要。
- Celestion Heritage 目錄裡一顆 20W／96dB／75–5000Hz 的喇叭，我沒能從 PDF 文字確認它的型號名稱，所以沒列入。
- Fane 現行 Ascension 系列的聲音描述；Hiwatt 用 Fane 只有論壇。
- EV EVM12L：磁鐵材質、原廠聲音描述。JBL D120F：JBL 現行官方規格頁。
- Boss Katana、Bad Cat 專用 Celestion、Victory、Vox、Marshall 的資料只有搜尋摘要或零售頁，標為 B／C。
- WGS Invader 65HV：靈敏度、頻響、磁鐵材質；官網此頁沒列 T-S。Invader 50 有 SPL 99.03 dB，不能沿用。
- Bogner 官網 bogneramplification.com 本次無法讀取（bot 牆）；箱體搭載資料來自授權代理商、代管規格表與零售頁，查證等級 C。
- Bogner 112CPL 的 G12-65M 與 G12M-65 Creamback 的官方對應；G12H／G12H30 是哪一個 Celestion 變體。
- Bogner 4x10 開放箱：EGM 寫 custom Eminence，型號未查證；後來零售也見過 Weber。
- Bogner Uberkab 的阻抗與功率：零售頁有 8Ω／16Ω 與不同瓦數，未從官網確認。

---

## 8. 來源清單

來源代碼在表格中以 [S01] 形式標註。

- [S01] Celestion Vintage 30（原廠）：https://celestion.com/product/vintage-30/
- [S02] Celestion G12M Greenback（原廠）：https://celestion.com/product/g12m-greenback/
- [S03] Celestion G12M-65 Creamback（原廠）：https://celestion.com/product/g12m-65-creamback/
- [S04] Celestion G12H-75 Creamback（原廠）：https://celestion.com/product/g12h-75-creamback/
- [S05] Celestion G12H Anniversary（原廠）：https://celestion.com/product/g12h-anniversary/
- [S06] Celestion G12T-75（原廠）：https://celestion.com/product/g12t-75/
- [S07] Celestion Blue（原廠）：https://celestion.com/product/celestion-blue/
- [S08] Celestion Heritage G12-65（原廠）：https://celestion.com/product/heritage-series-g12-65/
- [S09] Celestion Guitar Catalogue 2026（原廠 PDF）：https://celestion.com/brochures/Celestion_Guitar_Catalogue_2026.pdf
- [S10] Celestion〈The Creamback Story〉（原廠）：https://celestion.com/blog/the-creamback-story/
- [S11] Jensen P12Q（原廠）：https://www.jensentone.com/vintage-alnico/p12q
- [S12] Jensen P12N（原廠）：https://www.jensentone.com/vintage-alnico/p12n
- [S13] Jensen P12R（原廠）：https://www.jensentone.com/vintage-alnico/p12r
- [S14] Jensen P10R（原廠）：https://www.jensentone.com/vintage-alnico/p10r
- [S15] Jensen C12N（原廠）：https://www.jensentone.com/vintage-ceramic/c12n
- [S16] Jensen C12Q（原廠）：https://www.jensentone.com/vintage-ceramic/c12q
- [S17] Jensen C10R（原廠）：https://www.jensentone.com/vintage-ceramic/c10r
- [S18] Jensen Tornado Classic 100（原廠）：https://www.jensentone.com/jet-series/12-tornado-classic-100
- [S19] Jensen Blackbird 100（原廠）：https://www.jensentone.com/jet-series/12-blackbird-100
- [S20] Jensen Electric Lightning 70 規格表（原廠）：https://www.jensentone.com/specification-sheet/6
- [S21] Jensen C12K 規格（Amplified Parts 轉載原廠數據）：https://www.amplifiedparts.com/products/speaker-jensen-vintage-ceramic-12-c12k-100w
- [S22] Eminence Texas Heat（原廠）：https://eminence.com/products/texas_heat
- [S23] Eminence Swamp Thang（原廠）：https://eminence.com/products/swamp_thang
- [S24] Eminence Legend EM12（原廠）：https://eminence.com/products/legend_em12
- [S25] Eminence The Governor（原廠）：https://eminence.com/products/the_governor
- [S26] Eminence Wizard 規格表（原廠 PDF，經搜尋摘要）：https://eminence.com.mx/files/Wizard.pdf
- [S27] Eminence Cannabis Rex 規格表（原廠 PDF，Full Compass 代管）：https://www.fullcompass.com/common/files/22129-CANNABISREXSpecSheet.pdf
- [S28] Eminence Private Jack 規格表（原廠 PDF，Full Compass 代管）：https://www.fullcompass.com/common/files/22103-PRIVATEJACKSpecSheet.pdf
- [S29] Eminence Legend 1258 規格表（原廠 PDF，Full Compass 代管）：https://www.fullcompass.com/common/files/22091-LEGEND1258SpecSheet.pdf
- [S30] WGS Veteran 30（原廠）：https://wgsusa.com/products/12-veteran-30-60-watts
- [S31] WGS ET65（原廠）：https://wgsusa.com/products/12-et65-65-watts
- [S32] WGS G12C（原廠）：https://wgsusa.com/products/12-g12c-75-watts
- [S33] WGS Reaper（原廠）：https://wgsusa.com/products/12-reaper-30-watts
- [S34] WGS Builders（原廠，列出與 Two-Rock、Vox、PRS 等合作）：https://wgsusa.com/pages/builders
- [S35] Electro-Voice EVM12L Classic（原廠，經搜尋摘要）：https://products.electrovoice.com/na/en/evm12l-classic
- [S36] JBL D120F 資料（二手：The Tone Geek／Fader & Knob）：https://www.thetonegeek.com/single-post/jbl-speaker-faq-and-information
- [S37] Weber Alnico Blue Dog（原廠）：https://www.tedweber.com/blue12a/
- [S38] Weber 12A150（原廠，經搜尋摘要）：https://www.tedweber.com/12a150/
- [S39] Mesa/Boogie Celestion Custom 90（原廠商店）：https://store.mesaboogie.com/products/speaker-12-celestion-custom-90-uk-made.html
- [S40] Fane Acoustics Catalogue 2024（原廠 PDF）：https://www.fane-acoustics.com/downloads/FaneAcousticsCatalogue2024-web.pdf
- [S41] Fane 2011 吉他喇叭目錄／Axiom AXA12（原廠，經搜尋摘要）：https://jedistar.com/images/December2018/Fane%20Guitar%20Catalogue%202011.pdf
- [S42] Two-Rock Cabs 頁（原廠；含 TR Series 規格）：https://www.two-rock.com/cabs/
- [S43] Premier Guitar：Selecting Speakers for Two-Rock（2008，Two-Rock 訪談）：https://www.premierguitar.com/selecting-speakers-for-two-rock
- [S44] Tone King Imperial MKII（原廠）：https://www.toneking.com/shop/amps/imperial-mk-ii/
- [S45] Roland JC-22（原廠）：https://www.roland.com/us/products/jc-22/
- [S46] Matchless C-30（原廠）：https://matchlessamplifiers.com/amplifiers-and-cabinets/c-30
- [S47] Lark Guitars：Matchless HC-30 ESS 1x12（零售商）：https://larkguitars.com/products/matchless-hc-30-head-ess-1x12-cabinet-black-silver-grille
- [S48] Soundpure：Matchless HC-30 2x12 ESD（零售商）：https://soundpure.com/p/matchless-hc-30-head-2x12-esd-speaker-cab-used/22778
- [S49] Divided by 13 1X12F（原廠）：https://dividedby13.com/cabs/1x12f/
- [S50] Palen Music：D13 FTR 37 + 2x12（零售商）：https://www.palenmusic.com/collections/guitar-amp-cabinets/products/divided-by-13-ftr-37-tube-head-amp-and-2x12-cab-w-g12h-g12b-speakers-black-bronco-cream-v
- [S51] Victory MKX 112 / 212（原廠，經搜尋摘要）：https://www.victoryamps.com/product/mkx-112/
- [S52] Sweetwater：Bogner 112CP / 112C（零售商）：https://www.sweetwater.com/store/detail/BognerCab112C--bogner-112cp-1x12-inch-closed-ported-cube-extension-cabinet
- [S53] Dr. Z 12" Speaker（原廠）：https://drzamps.com/product/dr-z-12-speaker/
- [S54] Magnatone Twilighter（原廠）：https://www.magnatoneusa.com/amps/twilighter/
- [S55] Guitar World：Magnatone Super Fifty-Nine 2x12（媒體）：https://www.guitarworld.com/news/magnatone-super-fifty-nine-m-80-2-12-combo
- [S56] Bad Cat Hot Cat 1x12／Cub 1x12（原廠商店頁，經搜尋摘要）：https://badcatamps.com/products/hot-cat-1x12-extension-speaker-cabinet
- [S57] Vox AC30 Custom／AC15 Hand-Wired 說明書與產品頁（原廠，經搜尋摘要）：https://voxamps.com/product/ac30-custom/
- [S58] Marshall 1960A／1960AV／1960AX（原廠，經搜尋摘要）：https://www.marshall.com/us/en/product/1960a-4x12-angled-cabinet?pid=1007269
- [S59] Boss Katana-50 Gen 3（原廠，經搜尋摘要）：https://www.boss.info/us/products/katana-50_gen_3/
- [S60] vintageHIWATTconvention 論壇：SE4123／Fane（論壇）：https://vintagehiwattconvention.com/forum/viewtopic.php?t=1761
- [S61] Bygone Tones：Pre-Rola Greenbacks Explained（二手）：https://www.bygonetones.com/celestion-pre-rola-greenbacks-explained.html
- [S62] FUZZFACED：The Greenbacks（二手）：https://www.fuzzfaced.net/greenbacks-pre-rola-rola-difference.html
- [S63] Pedal-Research：tone_king_imperial_mkii_report.md（repo）：https://github.com/emilwu/Pedal-Research/blob/main/shared/equipment_database/amps/reports/tone_king_imperial_mkii_report.md
- [S64] Pedal-Research：roland_jc22_report.md（repo）：https://github.com/emilwu/Pedal-Research/blob/main/shared/equipment_database/amps/reports/roland_jc22_report.md
- [S65] Pedal-Research：amp_lineages_classification.md（repo，Emil 的三源頭框架）：https://github.com/emilwu/Pedal-Research/blob/main/shared/equipment_database/amps/reports/amp_lineages_classification.md
- [S66] WGS Invader 65HV（原廠）：https://wgsusa.com/products/wgs-invader-65hv-65-watts
- [S67] WGS Invader 50（原廠）：https://wgsusa.com/products/12-invader-50-50-watts
- [S68] WGS：What Guitar Speaker Frequency Response Charts Really Mean（原廠）：https://wgsusa.com/blogs/news/what-guitar-speaker-frequency-response-charts-really-mean
- [S69] Musette Japan：Bogner Cabinets／412SL、112CPL、112CPS（授權代理商）：http://www.musette-japan.com/bogner_contents/products/cabinets/
- [S70] Bogner 1x12 規格表 PDF（Musette 代管，標 BOGNER AMPLIFICATION）：http://www.musette-japan.com/bogner_contents/pdf/spec/1x12specs.pdf
- [S71] Bogner 2x12 規格表 PDF（Musette 代管，標 BOGNER AMPLIFICATION）：http://www.musette-japan.com/bogner_contents/pdf/spec/2x12specs.pdf
- [S72] EGM Distribution：Bogner 112 Cabinets（授權代理商）：https://www.egm.net.au/Brands-Bogner-112-Cabinets.htm
- [S73] EGM Distribution：Bogner 212 Cabinets（授權代理商）：https://www.egm.net.au/Brands-Bogner-212-Cabinets.htm
- [S74] EGM Distribution：Bogner 410 & 412 Cabinets（授權代理商）：https://www.egm.net.au/Brands-Bogner-410-412-Cabinets.htm
- [S75] Extreme Guitars：Bogner Amp Cabinets（授權零售商，含 Uberkab）：https://www.extreme-guitars.com/Bogner-Amplifiers/Bogner-Amp-Cabinets.htm
- [S76] Musamaailma：Bogner 412ST（零售商）：https://www.musamaailma.fi/en/bogner-412st-straight-4x12-guitar-cabinet
- [S77] Musamaailma：Bogner 412STU Uberkab（零售商）：https://www.musamaailma.fi/en/bogner-412stu-uberkab-x-pattern-straight-4x12-guitar-cabinet
- [S78] MUSIC PLANT：Bogner 112CPL（零售商）：https://www.music-plant.com/webshop/products/detail.php?product_id=65270
- [S79] Bogner Shiva Amp Owner's Manual（Synergy Guitars 代管說明書）：http://www.synergyguitars.com/Bogner-Amplifiers/Bogner-Shiva-Amp-Manual.htm

---

## 9. repo 放置建議

目前 repo 在 `shared/equipment_database/` 下有 `amps/`、`guitars/`、`pedals/`、`accessories/`，每類都有 `reports/` 與 `specs/`。建議喇叭單體與 amp 並列，新增一類：

```
shared/equipment_database/speakers/
├── reports/
│   └── guitar_speaker_survey.md      ← 本檔
└── specs/                            ← 之後每顆喇叭一份 YAML（例如 celestion_vintage_30.yaml）
```

理由：`speakers/` 是喇叭單體（可替換零件），與 amp head／combo 本質不同；Emil 要的「Head 與 Cab 拆開」可以用 `amps/`（頭、combo）加 `speakers/`（單體）達成。若之後要研究箱體（1x12 開放背、4x12 封閉背等），再另開 `cabs/`。這一版不移動、不修改任何既有 amp 檔案。
