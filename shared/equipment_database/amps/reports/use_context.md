# Emil 吉他使用情境

**版本:** 1.0
**日期:** 2026-12-01（台北時間）
**性質:** 從本 repo 既有檔案整理的摘要，供音箱比較（例如 Two-Rock Studio Overdrive 與 Divided by 13 FTR 37）使用。標「陳述」的是檔案原文或 Emil 本人說的；標「推論」的是整理時的判斷。

## 1. 演奏情境

- **陳述：** 八成時間在家錄音，兩成練習，現場演出 0%，環境是 `home_studio`。所以優先考慮音色、噪音控制和立體聲，不必顧及踏板便攜或現場即時切換。
  來源：`projects/2025-v3-signal-chain/music_styles.yaml`（`usage_context`，last_updated 2025-12-30）；`projects/2025-v3-signal-chain/README.md`
- **陳述（2026-10-13 現況）：** 實際接好的鏈以 Tone King Imperial MKII 當踏板平台，用耳機加內建 IR 箱體模擬監聽。這條鏈沒有接其他音箱，也沒有 router 和效果迴路。
  來源：`projects/2025-v3-signal-chain/signal_chains/signal_chain_2026-10_imperial_headphone.yaml` / `projects/2025-v3-signal-chain/signal_chains/signal_chain_2026-10_imperial_headphone.md`、`projects/2025-v3-signal-chain/signal_chains/README.md`、`projects/2025-v3-signal-chain/WORKLOG_2026-10_imperial_chain.md`
- **陳述：** JC-22 和 Imperial 在庫存裡都是 `status: active`。
  來源：`projects/2025-v3-signal-chain/inventory/amps.yaml`
- **推論：** 日常主要是在家用耳機練習和錄音，實體喇叭不在現用鏈裡。

## 2. 效果鏈（2026-10 Imperial 耳機鏈）

順序如下，全部串進 Imperial 前面的單聲道輸入：

PA-1QG → Cali76 Stacked → From Yesterday → NOTADÜMBLË V2 → Arca 或 RAAT（兩顆不同時開）→ AASB → Chroma Console → FF-1Y → Imperial（耳機 + 箱體模擬）

- `fx_loop_used: false`。立體聲的 Chroma Console 和 FF-1Y 在進前級之前就被折成單聲道。Nucleo 立體殘響不在這條鏈上。
- **陳述：** Emil 已確認 Imperial 的 Send/Return 和輸出是立體聲，把 AASB → Chroma → FF-1Y 這段改走四線接法、經效果迴路「沒問題」。目前的基準接法仍是全部進前面。
  來源：同上 yaml 的 `user_confirmations_2026_10_13`
- 庫存另有 9 顆持有但不在現用鏈上的效果器。
  來源：`projects/2025-v3-signal-chain/inventory/pedals.yaml`

## 3. 吉他（五把都是 active）

來源：`projects/2025-v3-signal-chain/inventory/guitars.yaml`（last_updated 2026-09-30）

1. ESP Eclipse CTM/E（EMG JH 主動雙線圈）
2. ESP THROBBER-STD（Seymour Duncan APH-1，半空心）
3. Greco Spacey Sounds TE-500 Thinline（Fralin Wide Range）
4. Fender MIJ Tokyo Tele Thinline（Seymour Duncan SP90）
5. Pearson Omega 6 Standard（2026 年入手，還沒有彈奏記錄）

- **推論：** 檔案沒有指定哪一把是主力。照權重最高的曲風看，Greco TE-500 最常被點名，Throbber 最均衡，當 gain staging 的基準琴。
  來源：`signal_chain_2026-10_imperial_headphone.md` C 節

## 4. 曲風

- **陳述**（`projects/2025-v3-signal-chain/music_styles.yaml`，2025-12-30；百分比可以重疊）：爵士 80%（第一優先）、新靈魂 70%、放克 60%、後搖滾 40%、融合爵士 30%（Larry Carlton、Robben Ford 那種 Dumble 音色）、流行搖滾 30%、搖滾 20%。
- **陳述（2026-10 追加）：** 加入日系搖滾、日系流行、器樂搖滾。Blues 被列為目標，但還沒寫進 `projects/2025-v3-signal-chain/music_styles.yaml`。
  來源：`projects/2025-v3-signal-chain/WORKLOG_2026-10_imperial_chain.md`

## 5. 對音箱選擇的意涵（推論）

- 現在的工作流是耳機加箱體模擬。30 多瓦的管機要進這個流程，得另外加衰減器或負載箱，或者繼續由 Imperial 負責日常。
- 現在的時間系效果是立體聲的。音箱有沒有效果迴路、迴路是不是立體聲，都會影響這些效果能不能原樣使用。
