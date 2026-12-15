# Taiwan House Price Prediction — XGBoost 台灣房價預測

以 XGBoost regression 結合進階特徵工程（組合特徵、Target Encoding、特徵選擇），從不動產交易資料預測台灣房產總價。

## 亮點 / 成果

- **驗證集 R² > 0.85（預期／原 README 記錄值）**，可解釋超過 85% 的房價變異；相較 Random Forest（R² ≈ 0.75）與基礎 XGBoost（R² ≈ 0.82）有明顯提升。
- **特徵工程貢獻量化**：基礎特徵 R² ≈ 70–75%，進階組合特徵帶來 +10–15% R²，Target Encoding 再帶來 +5–8% R²。
- **最強單一訊號**：「總樓層 × 建物面積」組合特徵與房價相關係數 r = 0.6715；停車相關特徵 r > 0.58。
- **自動特徵選擇**：以 XGBoost feature importance 排名，自動選出 Top 30 最具影響力特徵。
- **完整產出**：最終預測結果輸出為 [`final_house_price_predictions.csv`](final_house_price_predictions.csv)，技術細節另見 [`report.md`](report.md)。

## 技術棧

- Python、Jupyter Notebook
- XGBoost（GPU 加速 `tree_method='gpu_hist'`）、scikit-learn
- pandas、NumPy、openpyxl / xlrd（Excel 讀取）
- matplotlib、seaborn（視覺化）、tqdm、joblib
- 完整版本需求見 [`requirements.txt`](requirements.txt)；模型參數可於 [`config.yaml`](config.yaml) 調整

## 系統架構 / 方法

### 專案目標

- 預測台灣不動產市場的房產總價
- 找出影響房價的關鍵因素
- 提供穩定且準確的房價預測模型
- 輔助不動產決策與投資分析

### 資料集

輸入資料：

- `train-v2.xlsx`：訓練資料集
- `valid-v2.xlsx`：驗證資料集
- `test-reindex-test-v2.1.xlsx`：測試資料集（已納入 repo）

輸出：`final_house_price_predictions.csv`（最終預測結果，已納入 repo）。

### 1. 資料清洗（Data Cleaning）

- **異常值處理**：偵測並移除無效或損壞的價格紀錄
- **日期處理**：從交易日期萃取年份與月份
- **樓層標準化**：將中文樓層描述轉換為數值
- **資料完整性檢查**：確保關鍵欄位完整

### 2. 進階特徵工程（Advanced Feature Engineering）

基本特徵：

- Location：縣市、直轄市旗標
- Area：土地、建物、停車面積組合
- Floor：樓層比例、頂樓／底樓旗標、地下室偵測
- Transaction：有無停車位、交易筆數

衍生特徵：

- 高相關組合特徵：總樓層 × 建物面積（r = 0.6715）
- 停車特徵：停車位數量、停車面積組合（r > 0.58）
- 面積類別：Mini / Small / Medium / Large / Luxury
- 樓層類別：Basement / Low / Mid / High / Super-high
- Luxury index：由面積、樓層、停車特徵組成的複合分數

Target Encoding：

- Price level encoding：將類別特徵轉換為平均價格
- Bayesian smoothing：防止 Target Encoding 過擬合
- Cross encoding：Location × area、building × parking
- Price variability features：捕捉各類別的價格離散程度

原始特徵（部分）：土地移轉面積（m²）、建物移轉面積（m²）、停車移轉面積（m²）、樓層資訊、總樓層數、建物型態、主要建材。

工程特徵範例：總樓層 × 面積（最重要的組合）、Parking value index（停車位數 × 停車面積）、Luxury index、Location–area price encoding、Floor value coefficient。

### 3. 模型架構（XGBoost Regressor）

```python
XGBRegressor(
    n_estimators=2500,
    max_depth=12,
    learning_rate=0.04,
    subsample=0.85,
    colsample_bytree=0.85,
    reg_alpha=0.1,
    reg_lambda=1.2,
    tree_method='gpu_hist'
)
```

特徵選擇：智慧型 feature importance 排名，自動選出 Top 30 最具影響力特徵（以 XGBoost feature importance 排名）。

### 模型可解釋性（Top Feature Importance）

1. 總樓層 × 面積（correlation: 0.6715）
2. 停車特徵（correlation: ~0.59）
3. 建物面積（correlation: 0.4694）
4. 建物數量（correlation: 0.3793）
5. Price-level encoded features

商業價值：房產估值（提供客觀市場價格參考）、投資決策支援、市場分析（找出房價驅動因子）、風險評估（偵測價格異常）。

## 專案結構

```text
Taiwan-House-Price-Prediction/
├── house_price_prediction.ipynb              # 主 Notebook（清洗→特徵→訓練→評估→輸出）
├── config.yaml                               # 模型與特徵選擇設定
├── report.md                                 # 技術報告
├── requirements.txt                          # Python 套件需求
├── test-reindex-test-v2.1.xlsx               # 測試資料
├── test-reindex-test-sample-submission-v2.csv # 繳交格式範例
├── final_house_price_predictions.csv         # 最終預測輸出
└── README.md                                 # 本文件
```

訓練／驗證資料（`train-v2.xlsx`、`valid-v2.xlsx`）未納入 repo，需自行準備並放置於專案根目錄。

## 如何執行

```bash
pip install -r requirements.txt
```

1. 準備資料，將資料集檔案放置於專案根目錄
2. 以 Jupyter 開啟 notebook，依序執行所有 cell
3. 檢查 `final_house_price_predictions.csv` 輸出結果

```bash
jupyter notebook house_price_prediction.ipynb
```

Notebook 流程：

1. Cell 1 – 套件安裝與 imports
2. Cell 2 – 資料載入
3. Cell 3 – 資料清洗
4. Cell 4 – 特徵工程
5. Cell 5 – 模型訓練
6. Cell 6 – 模型評估
7. Cell 7 – 結果輸出

自訂設定：編輯 `config.yaml` 調整參數，例如：

```yaml
model:
  n_estimators: 2500
  max_depth: 12
  learning_rate: 0.04

feature_selection:
  top_k_features: 30
  selection_method: "xgboost_importance"
```

注意事項：所有個人資料已匿名化；建議使用 GPU 加速訓練；最低記憶體需求 8GB RAM；預估訓練時間 10–15 分鐘。

## 實驗結果

評估指標：R² Score（模型解釋的變異比例）、RMSE（TWD）、MAE（TWD）、MAPE（%）。

預期結果（原 README 記錄）：

- 驗證集 R² > 0.85
- 可解釋超過 85% 的房價變異
- 產出穩定且準確的預測

特徵工程影響：

- 基礎特徵：R² ≈ 70–75%
- 進階組合特徵：+10–15% R²
- Target Encoding：+5–8% R²

模型比較：

| Model              | R² Score |
| ------------------ | -------- |
| Random Forest      | ~0.75    |
| XGBoost (basic)    | ~0.82    |
| XGBoost (advanced) | >0.85    |

> 註：上表為原 README 記錄的約略／預期值（`~`、`>`），非精確到小數點的實測紀錄；完整分析見 [`report.md`](report.md)。

---

本專案供學術與研究使用。Last Updated: October 4, 2025 · Version: 1.0.0 · Status: Stable Release
