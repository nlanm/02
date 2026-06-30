# 实训02：911应急站选址优化

## 一、项目简介

本项目基于 Montgomery County 911 报警数据，完成报警热点分析、现有应急站覆盖评估、候选新站生成、方法对比、MCLP最大覆盖选址优化、EMS/Fire/Traffic多类型差异化分析、鲁棒性测试以及业务建议。

核心业务问题：

在 3.0 公里黄金响应半径内，新增 10 个应急站，如何最大化报警覆盖率？

## 二、数据来源

- 数据来源：Kaggle Emergency - 911 Calls (Montgomery County, PA)
- 数据链接：https://www.kaggle.com/datasets/mchirico/montcoalert
- 数据许可：CC0 1.0
- 下载时间：2026.06.30
- 使用目的：商务数据分析课程实训，仅用于教学与学术学习。

## 三、运行环境

- Python 3.10+
- 依赖库见 `requirements.txt`

## 四、运行步骤

1. 确保原始数据位于 `data/`。
2. 打开 `code/main.ipynb`。
3. 从第1块到最后一块依次运行。
4. 运行完成后，结果输出到 `results/`。

## 五、主要输出文件

- `results/metrics.json`
- `results/predictions.csv`
- `results/selected_new_stations.csv`
- `results/method_comparison.csv`
- `results/candidate_k_sensitivity.csv`
- `results/radius_sensitivity.csv`
- `results/coverage_improvement.csv`
- `results/coverage_by_type_comparison.csv`
- `results/type_specific_mclp_comparison.csv`
- `results/robustness_test.csv`
- `results/business_recommendations.csv`
- `results/figures/*.png`
- `results/maps/*.html`

## 六、核心结果

- 现有站点覆盖率：78.64%
- 新增10个站点后覆盖率：99.38%
- 覆盖率提升：20.74%
- MCLP求解状态：Optimal

## 七、可复现性说明

本项目固定随机种子：`random_state = 42`。

## 八、方法说明

本项目比较三类方法：

1. 规则基线：选择未覆盖且报警量最高的 township；
2. K-Means + MCLP：先聚类生成候选点，再最大覆盖优化；
3. 增强候选集 + MCLP：在 K-Means 候选点基础上加入未覆盖高需求 township 中心点。

最终采用增强候选集 + MCLP 作为主方案。
