## 補充報告：PCA + LDA / QDA / SVM 分類分析（PDF）

- **檔案**：[HW01_Breast_Cancer_PCA_LDA_QDA_SVM.pdf](./reports/HW01_Breast_Cancer_PCA_LDA_QDA_SVM.pdf)（若放獨立 repo 請改為 `./HW01_Breast_Cancer_PCA_LDA_QDA_SVM.pdf`）
- **資料與切分**：WDBC 乳癌資料集（569 筆：良性 357／惡性 212，30 項連續特徵、無缺值），分層抽樣 80/20 切分為訓練集 454 筆／測試集 115 筆（隨機種子 `20261018`）。
- **防洩漏與降維**：中位數填補、標準化與 PCA（取前 5 主成分 PC1–PC5）皆僅於訓練集擬合，解決多重共線性並將 QDA 每組待估參數由 465 個降至 15 個。
- **與本 Repo 主程式差異**：本 PDF 為 **PCA + LDA / QDA / Linear SVM / RBF-SVM** 統計與核函數方法分析，與主程式的 **Logistic Regression + ANN（ROC 與閾值調整）** 各自獨立。

### 測試集（115 筆）效能比較

| 模型 | TP | FP | FN | TN | Accuracy | Sensitivity | Specificity | Precision | F1-Score | Balanced Acc. |
|---|---|---|---|---|---|---|---|---|---|---|
| LDA | 41 | 0 | 2 | 72 | 0.983 | 0.953 | 1.000 | 1.000 | 0.976 | 0.977 |
| QDA | 42 | 1 | 1 | 71 | 0.983 | 0.977 | 0.986 | 0.977 | 0.977 | 0.981 |
| SVM_Linear | 42 | 1 | 1 | 71 | 0.983 | 0.977 | 0.986 | 0.977 | 0.977 | 0.981 |
| SVM_RBF | 41 | 0 | 2 | 72 | 0.983 | 0.953 | 1.000 | 1.000 | 0.976 | 0.977 |

- **結論與臨床取捨**：四模型準確率皆達 98.26%（0.983），但 **QDA 與 Linear SVM 漏判最少（FN = 1，敏感度 0.977）**，在初步篩檢上優於 FN = 2 的 LDA 與 RBF-SVM；SVM 輸出為幾何邊界而非校準機率，本模型僅供輔助警示參考，不能取代病理切片複檢。
