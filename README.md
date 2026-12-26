# zhengdabei-ml

正大杯（全国大学生市场调查与分析大赛）机器学习建模项目。

## 项目结构

```
zhengdabei-ml/
├── README.md          # 本说明
├── requirements.txt   # Python 依赖
├── 建模.ipynb         # 全部建模流程：清洗 → EDA → 特征 → 模型 → 评估 → 出图
├── figs/              # 报告用图（ROC、混淆矩阵、特征重要性等）
└── data/
    └── raw/           # 原始问卷数据（已被 .gitignore 忽略，不上传 GitHub）
```

## 本地复现

1. 安装依赖：
   ```bash
   pip install -r requirements.txt
   ```
2. 把问卷原始数据放到 `data/raw/`。
3. 打开 `建模.ipynb` 按单元依次运行。

## 建模思路

- 基准模型：逻辑回归、随机森林、LightGBM（优先可解释性强的模型，方便写进调查报告）。
- 评价指标：准确率、AUC、F1、混淆矩阵；输出特征重要性。
- 固定随机种子 `RANDOM_STATE = 42`，保证结果可复现。
