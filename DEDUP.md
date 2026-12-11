# 去重比對紀錄 / Deduplication notes

日期：2026-12-12

## 字母系列 A-T（characters.zip，493.4 MB）

- 原始：977 個檔案，973 張圖
- 檔案完全相同（MD5 相同）：58 組，59 個複本
- 全部重複都在同一位人物內部，沒有跨人物
- 主要是外層精選檔 vs 子資料夾（下載後備 / 創建 / 臉部）備份重複，例如：
  - `A/outfit_lower.png` = `A/下載後備/cand/lower_fullcrop.png`
  - `A/outfit_lowerhome.png` = `A/下載後備/cand/sock_crop_4.png`
  - `A/outfit_gymnastics.png` = `A/臉部/gymcand_800.png`
- 視覺特徵比對（dHash，距離 ≤ 6）：字母之間 **0 組跨人物相近**，14 位人物互不重複

本包做法：只收每位人物外層精選檔，加上子資料夾裡「不同圖」的 home-full / leonardo-full；備份、regen、tries、reject 等工作用變體不收進來。

## Leonardo 圖庫 40 張 vs 字母系列

- 視覺特徵比對：40 張中有 29 張在字母系列裡有相近圖（dHash ≤ 6，多數距離 0-2）
- 對照（Leonardo 編號 → 字母）：
  - 1→S home, 2→P home, 3→L home, 4→K home, 5→G home, 6→F home, 7→D home, 8→C home, 9→B home, 10→A home
  - 11→E leo-full-home, 12→F leo-full, 13→P leo-full, 14→K leo-full, 15→S leo-full, 16→E leo-full
  - 17→T full, 18→M full, 21→N full, 26→L full, 31→G full, 32→P full, 33→K full, 34→S full, 35→D full, 36→E full, 38→C full, 39→A full, 40→A portrait
- 沒有相近圖的 11 張：19, 20, 22, 23, 24, 25, 27, 28, 29, 30, 37
- 其中已刪：20（18-20 留 19）、22（女）、30（29-30 留 29）、36（羽球不要，36 另有 E full 相近圖）
- 剩下的 Leonardo-only 8 張收在 `avatars/leonardo-only/`：19 舞台、23/24 廚師、25 警察、27/28 軍人、29 金髮夜店、37 上班族
- 39/40 是同一個人（A），39 全身、40 半身，都已在 A 資料夾（full.jpg / portrait.jpg）

## 本包內容

- `avatars/01-buzz-cut-tattoo/`、`avatars/02-short-hair-smile/`：第一版 2 位，含 Muse 頭像 webp + 動態 mp4
  - 注意：01 是 K 的臥室版，02 是 C 的臥室版，所以和 A-T 資料夾裡的 home-full 有重複，這次保留是因為含 Muse 生成的頭像檔案
- `avatars/A-gym/` 到 `avatars/T-campus/`：14 位字母人物，每位外層精選檔 + 不同的 home-full / leonardo-full
- `avatars/leonardo-only/`：上面 8 張 Leonardo-only 全尺寸原圖
- 總計 271 個檔案，約 91 MB
