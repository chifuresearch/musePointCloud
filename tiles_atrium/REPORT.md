# 點雲切割交付報告（REPORT.md）

- 產生時間：2026-12-12 01:16:26
- 工具：pyPCB tiler 1.0.0
- 專案：Department_Building_BIM_Twin　版本：1.0.0
- 驗證結果：**全部通過**

## 輸入來源與切割參數

- 原始檔：`cloud_0.e57`
- 原始點數：650,594,831（移除 NaN/Inf 0）
- 落入本次樓層範圍：6,495,522 點
- 預先降採樣保留比例：1%
- globalOffset：[301245.5, 2784120.2, 42.1]（輸入座標：local）
- 裁切 BBox：無
- chunk：4 m × 4 m，XY 範圍模式：tight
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
| LEVEL0 | level0 | 0 | 297 | 16 | 42,558 | 248,124 | 861,227 | 1,212,549 | 36.08 |
| LEVEL1 | level1 | 1 | 459 | 16 | 67,143 | 346,610 | 1,144,370 | 1,647,553 | 48.91 |
| LEVEL2 | level2 | 2 | 407 | 16 | 59,619 | 283,530 | 865,223 | 1,260,379 | 37.67 |
| LEVEL3 | level3 | 3 | 367 | 16 | 60,866 | 282,609 | 937,992 | 1,415,418 | 41.15 |
| LEVEL4 | level4 | 4 | 326 | 16 | 71,005 | 383,565 | 1,317,816 | 1,935,120 | 56.57 |
| LEVEL5 | level5 | 5 | 187 | 16 | 5,430 | 16,249 | 31,170 | 37,291 | 1.38 |

- 全部 zone 合計：221.76 MB，8172 個 .bin
- 最大單檔：2.43 MB（`chunks/L3_33_27_lod3.bin`）

## 驗證清單（規格第 8 節）

- [x] 每個 .bin 檔案大小 = manifest bytes = points × 每點位元組
- [x] chunk 內點座標落在 chunk bbox（容差 1e-4 m）
- [x] zone 內點座標落在 zone bbox
- [x] 無 NaN/Inf、無重複 chunkId、檔名與 url 一致
- [x] 各 LoD 點數遞增
- [x] 同區格式一致（全 16B 或全 12B）

### 提醒

- 最大單檔 2.43 MB（chunks/L3_33_27_lod3.bin）超過建議的 2 MB，可把 LoD3 voxel 調到 0.012–0.015 m

## 抽樣 hash（sha256）

- `manifest.json`：`c237115cc26a0d8c0d6d5bba4be1eed9bd991c6858c334112b4e2c5f8a3c4a89`
- `chunks/L0_27_12_lod3.bin`：`2ca9ef892a37947c8e8840542d7f423d6b2e79378cf94fe163b9fad7d6a1250d`
- `chunks/L1_35_15_lod3.bin`：`f700b3bfc3d40265f469096a84e71494f9e12ced890b1ab0c30b16ad82a13fe0`
- `chunks/L2_35_22_lod3.bin`：`7328f469e8f4e19d2e02cd54c535e9c354a4007f4108bf77bab3fec1b8afcd54`
- `chunks/L3_33_27_lod3.bin`：`5917c3c90dfdf0179bb828b34b819f50efe3f9ec3c174734d0dcc030192decb8`
- `chunks/L4_30_29_lod3.bin`：`0e08d7ae172dbd0597834ee5700772a2188aac1ae41bb5d1682818a501aab153`
- `chunks/L5_32_27_lod3.bin`：`8cbb997039229e1db8801c3c6dbff652a62c4684f396de6a9001e6b540d89c6e`

> 只 push 到 GitHub 前端不會自動更新，交付後需通知前端重新打包。
