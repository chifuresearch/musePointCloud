# 點雲切割交付報告（REPORT.md）

- 產生時間：2026-12-13 15:00:03
- 工具：pyPCB tiler 1.2.0
- 專案：Department_Building_BIM_Twin　版本：1.0.0
- 驗證結果：**全部通過**

## 輸入來源與切割參數

- 原始檔：`cloud_0.e57`
- 原始點數：650,594,831（移除 NaN/Inf 0）
- 落入本次樓層範圍：24,582,958 點
- 預先降採樣保留比例：4%
- globalOffset：[301245.5, 2784120.2, 42.1]（輸入座標：local）
- 裁切 BBox：X -12 ~ 30，Y -44 ~ 8（只裁 X、Y）
- chunk：4 m × 4 m，XY 範圍模式：crop，自訂格線錨點 (-13.1, -42.9)
- 輸出方式：pack（packUrl + offset）：LoD0/1 整層一包，其餘每 2×2 chunk 一包
- 點格式：16B xyzrgbc；RGB 來源：原始掃描色彩（voxel 內平均）
- 本次重切的 zone：LEVEL1, LEVEL2, LEVEL3, LEVEL4, LEVEL5
- 降採樣：voxel 質心 + RGB 平均，確定性（同輸入同輸出）；class 一律 0（未分類）
- 樓層重疊帶內的點會同時出現在上下兩個 zone（依使用者設定的重疊線，屬預期行為）
- 未執行離群點（飛點）濾除；重複點於 LoD3 voxel 內合併

## LoD 設定與全棟總量

| LoD | voxelSize (m) | maxDistance (m) | 總點數 | MB |
|---|---|---|---|---|
| 0 | 0.6 | 120.0 | 61,013 | 0.93 |
| 1 | 0.3 | 28.0 | 263,134 | 4.02 |
| 2 | 0.1 | 14.0 | 1,963,195 | 29.96 |
| 3 | 0.035 | 4.5 | 9,316,537 | 142.16 |

- 全部 zone 合計：11,603,879 點，177.06 MB，350 個檔案
- 最大單檔：3.51 MB（`packs/L4_lod3_3_4.bin`）

## 每層每 LoD 點數

| zone | 名稱 | 樓層 | chunk | B/點 | LoD0 | LoD1 | LoD2 | LoD3 |
|---|---|---|---|---|---|---|---|---|
| LEVEL1 | level1 | 1 | 88 | 16 | 8,125 | 34,598 | 278,469 | 1,446,395 |
| LEVEL2 | level2 | 2 | 113 | 16 | 13,350 | 56,191 | 428,963 | 2,113,124 |
| LEVEL3 | level3 | 3 | 100 | 16 | 9,403 | 41,613 | 325,978 | 1,504,401 |
| LEVEL4 | level4 | 4 | 113 | 16 | 11,688 | 53,120 | 378,455 | 1,691,506 |
| LEVEL5 | level5 | 5 | 119 | 16 | 18,447 | 77,612 | 551,330 | 2,561,111 |

## 每層每 LoD 體積（MB）

| zone | LoD0 | LoD1 | LoD2 | LoD3 | 合計 |
|---|---|---|---|---|---|
| LEVEL1 | 0.12 | 0.53 | 4.25 | 22.07 | 26.97 |
| LEVEL2 | 0.20 | 0.86 | 6.55 | 32.24 | 39.85 |
| LEVEL3 | 0.14 | 0.63 | 4.97 | 22.96 | 28.71 |
| LEVEL4 | 0.18 | 0.81 | 5.77 | 25.81 | 32.57 |
| LEVEL5 | 0.28 | 1.18 | 8.41 | 39.08 | 48.96 |

## 每層每 LoD 檔案數 / 最大單檔（MB）

| zone | LoD0 | LoD1 | LoD2 | LoD3 |
|---|---|---|---|---|
| LEVEL1 | 1 / 0.12 | 1 / 0.53 | 29 / 0.43 | 29 / 2.56 |
| LEVEL2 | 1 / 0.20 | 1 / 0.86 | 35 / 0.56 | 35 / 3.32 |
| LEVEL3 | 1 / 0.14 | 1 / 0.63 | 31 / 0.53 | 31 / 3.46 |
| LEVEL4 | 1 / 0.18 | 1 / 0.81 | 38 / 0.58 | 38 / 3.51 |
| LEVEL5 | 1 / 0.28 | 1 / 1.18 | 37 / 0.57 | 37 / 3.20 |

## walkBBox 與 spawnPoint

| zone | walkBBox X | walkBBox Y | spawnPoint |
|---|---|---|---|
| LEVEL1 | -12 ~ 30 | -44 ~ 8 | [1.862, -4.347, -11.0] |
| LEVEL2 | -12 ~ 30 | -44 ~ 8 | [11.162, -5.178, -4.2] |
| LEVEL3 | -12 ~ 30 | -44 ~ 8 | [11.504, -6.88, 0.0] |
| LEVEL4 | -12 ~ 30 | -44 ~ 8 | [11.479, -6.808, 3.2] |
| LEVEL5 | -12 ~ 30 | -44 ~ 8 | [7.161, -8.003, 6.8] |

## 驗證清單

- [x] 每個條目 bytes = points × bytesPerPoint，且與實際檔案相符
- [x] pack：offset + bytes 不超出 pack，區段首尾相接、填滿整個檔案
- [x] chunk 內點座標落在 chunk bbox（容差 1e-4 m）
- [x] zone 內點座標落在 zone bbox
- [x] 無 NaN/Inf、無重複 chunkId
- [x] 各 LoD 點數遞增
- [x] 同一 zone 同一 LoD 的點格式一致

### 提醒

- LEVEL1: zone bbox 水平方向比實際點雲大 2.9 m（移動範圍請以 walkBBox 為準）
- LEVEL2: zone bbox 水平方向比實際點雲大 2.9 m（移動範圍請以 walkBBox 為準）
- LEVEL3: zone bbox 水平方向比實際點雲大 2.9 m（移動範圍請以 walkBBox 為準）
- LEVEL4: zone bbox 水平方向比實際點雲大 2.9 m（移動範圍請以 walkBBox 為準）
- LEVEL5: zone bbox 水平方向比實際點雲大 2.9 m（移動範圍請以 walkBBox 為準）

## 抽樣 hash（sha256）

- `manifest.json`：`11337777b8f13913ef134fa66a9c2ed7be3f79a41037111049feec2897edf0a2`
- `packs/L1_lod3_2_4.bin`：`83aba263b688a77ec23e2fc5b01c1a5c2396dd4df4bea04346c4c8b256d2a505`
- `packs/L2_lod3_3_4.bin`：`335920a43ae9caa114270b7747c4560dabab1f7f06d9057921b01d2366fb7ec0`
- `packs/L3_lod3_3_4.bin`：`c30939b8b25a12212f220e2457e9fda55d2f81ee5253954efab52d99fa3fafc6`
- `packs/L4_lod3_3_4.bin`：`da78cb766cae81a0b4bc66d39c5ed6f16ce2f6ef02860f0379a1c9b2dc35e2d9`
- `packs/L5_lod3_3_4.bin`：`8282e2fe295d598f85be59301d02106a1a10b744cc171a9fecdce8c3398e6931`

> 只 push 到 GitHub 前端不會自動更新，交付後需通知前端重新打包。
