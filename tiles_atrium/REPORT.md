# 點雲切割交付報告（REPORT.md）

- 產生時間：2026-12-12 01:06:20
- 工具：pyPCB tiler 1.0.0
- 專案：Department_Building_BIM_Twin　版本：1.0.0
- 驗證結果：**全部通過**

## 輸入來源與切割參數

- 原始檔：`cloud_0.e57`
- 原始點數：650,594,831（移除 NaN/Inf 0）
- 落入本次樓層範圍：19,492,181 點
- 預先降採樣保留比例：3%
- globalOffset：[301245.5, 2784120.2, 42.1]（輸入座標：local）
- 裁切 BBox：無
- chunk：6 m × 6 m，XY 範圍模式：tight
- 點格式：16B xyzrgbc；RGB 來源：原始掃描色彩（voxel 內平均）
- 本次重切的 zone：LEVEL0, LEVEL1, LEVEL2, LEVEL3, LEVEL4, LEVEL5
- 降採樣：voxel 質心 + RGB 平均，確定性（同輸入同輸出）；class 一律 0（未分類）
- 樓層重疊帶內的點會同時出現在上下兩個 zone（依使用者設定的重疊線，屬預期行為）
- 未執行離群點（飛點）濾除；重複點於 LoD3 voxel 內合併

## LoD 設定

| LoD | voxelSize (m) | maxDistance (m) |
|---|---|---|
| 0 | 0.3 | 120.0 |
| 1 | 0.1 | 35.0 |
| 2 | 0.03 | 12.0 |
| 3 | 0.008 | 4.0 |

## 體積報告

| zone | 名稱 | 樓層 | chunk | B/點 | LoD0 點 | LoD1 點 | LoD2 點 | LoD3 點 | MB |
|---|---|---|---|---|---|---|---|---|---|
| LEVEL0 | level0 | 0 | 195 | 16 | 47,918 | 339,714 | 1,758,085 | 3,461,934 | 85.57 |
| LEVEL1 | level1 | 1 | 278 | 16 | 81,429 | 501,546 | 2,349,785 | 4,673,855 | 116.07 |
| LEVEL2 | level2 | 2 | 265 | 16 | 73,751 | 445,059 | 1,792,628 | 3,561,563 | 89.61 |
| LEVEL3 | level3 | 3 | 239 | 16 | 76,743 | 437,630 | 1,870,597 | 3,975,949 | 97.06 |
| LEVEL4 | level4 | 4 | 221 | 16 | 80,572 | 534,093 | 2,618,299 | 5,461,883 | 132.67 |
| LEVEL5 | level5 | 5 | 156 | 16 | 8,268 | 30,647 | 76,185 | 108,588 | 3.41 |

- 全部 zone 合計：524.39 MB，5416 個 .bin
- 最大單檔：8.69 MB（`chunks/L3_21_18_lod3.bin`）

## 驗證清單（規格第 8 節）

- [x] 每個 .bin 檔案大小 = manifest bytes = points × 每點位元組
- [x] chunk 內點座標落在 chunk bbox（容差 1e-4 m）
- [x] zone 內點座標落在 zone bbox
- [x] 無 NaN/Inf、無重複 chunkId、檔名與 url 一致
- [x] 各 LoD 點數遞增
- [x] 同區格式一致（全 16B 或全 12B）

### 提醒

- 最大單檔 8.69 MB（chunks/L3_21_18_lod3.bin）超過建議的 2 MB，可把 LoD3 voxel 調到 0.012–0.015 m

## 抽樣 hash（sha256）

- `manifest.json`：`11f6b01ff71f8dbe63e081c287611695a512e87011139cc7582e708f97ad1595`
- `chunks/L0_18_8_lod3.bin`：`4db4bd0100ee3abed8d007e665faa37c89abcc4ad5e347c848375fe07685495e`
- `chunks/L1_23_10_lod3.bin`：`d14225c2cd7c0cc914c07068b3831d4ddfabf6f6354bf94aa5937f5c9c486368`
- `chunks/L2_23_14_lod3.bin`：`9654cb42a53825e839652790d91e42fb9befd2174b91bdb15b8f127f0f900670`
- `chunks/L3_21_18_lod3.bin`：`25839bc6a1a6b62b849247458cee671557101b846c83091b2a1a3b4bf8cae470`
- `chunks/L4_20_21_lod3.bin`：`c3208a54f82879c3059b445bbb814b6604c32d1f69be30b8b01c81e78feace04`
- `chunks/L5_26_19_lod3.bin`：`7aacbcb18f106404d912340106d9fd5cc0566c99e9ca3df6e70afde628f63603`

> 只 push 到 GitHub 前端不會自動更新，交付後需通知前端重新打包。
