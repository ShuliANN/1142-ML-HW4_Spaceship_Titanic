# 作業說明（README）

> 本作業以**預測太空船乘客是否被傳送（Spaceship Titanic）**為主題。請從 `sample_code.ipynb` 起步，熟悉資料與評估流程，依規則完成 baseline 與模型改進，並撰寫報告。

---

## 1) 作業介紹

- **任務**：根據乘客相關資訊預測其是否被傳送到另一維度 **Transported**（分類問題）。
- **評估指標**：**Accuracy（正確率）**。所有分數均以評測平台的結果為準。
- **實作重點**
  1. 讀取並理解資料；完成必要的清理與轉換
  2. 建立決策樹分類模型並進行本地驗證
  3. 產出正確格式的提交檔上傳評測
- **起始範例**：`sample_code.ipynb` 提供最小可行流程（讀檔、簡單前處理、模型訓練、輸出提交）。你需要在此基礎上自行改進。

---

## 2) 資料集與特徵

- **檔案結構**
  ```
  data/
    ├─ train.csv            # 訓練資料（含 Transported 目標欄位）
    ├─ test.csv             # 測試資料（不含 Transported）
    └─ sample_submission.csv  # 提交格式範例
  sample_code.ipynb
  ```

- **欄位概述**
  * `PassengerId`: 唯一識別碼，格式為 `gggg_pp`（gggg = 團體編號，pp = 團體內編號）
  * `HomePlanet`: 出發星球（Europa、Earth、Mars）
  * `CryoSleep`: 是否進入冷凍睡眠（True/False）；冷凍中的乘客被限制在艙房內
  * `Cabin`: 艙房編號，格式為 `甲板/號碼/側邊`（例如：`B/0/P`）
  * `Destination`: 目的地星球（TRAPPIST-1e、55 Cancri e、PSO J318.5-22）
  * `Age`: 乘客年齡
  * `VIP`: 是否購買 VIP 服務（True/False）
  * `RoomService`: 客房服務消費金額
  * `FoodCourt`: 美食廣場消費金額
  * `ShoppingMall`: 購物中心消費金額
  * `Spa`: 水療中心消費金額
  * `VRDeck`: VR 娛樂室消費金額
  * `Name`: 乘客姓名
  * `Transported`: **(預測目標)** 是否被傳送到另一維度（True/False）

---

## 3) 評分規則（總分 12 分）

1. **Simple Baseline（3 分）**
   - 依作業說明完成**必要的輕量改動**與基本前處理，並**通過 public easy baseline**。

2. **Medium Baseline（3 分）**
   - 在簡單基線之上做**更完整的調整／特徵設計／模型設定**，並**通過 public medium baseline**。

3. **報告（6 分）**
   - 第一部分：準確度分數 (Accuracy Scores) (1分)
   - 第二部分：我的實驗記錄 (My Experiment Log) (3分)
   - 第三部分：總結與心得 (Conclusion & Reflection) (2分)
   （請參考 `sample_code.ipynb` 的報告部分）

> **模型說明**：本作業以決策樹（`DecisionTreeClassifier`）為主要學習目標，但你也可以嘗試其他模型（如 `RandomForestClassifier`）。若使用非決策樹模型，請在報告中說明選擇原因與觀察。
