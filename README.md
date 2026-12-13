# Injury Risk Prediction in Sports Using Large Language Models

Dhruv Mutatkar · August 2026

A short research paper testing whether free AI chatbots (Claude, Gemini and DeepSeek) can classify athletes as high or low injury risk from tabular data, with no task-specific training.

📄 [Read the paper](AI%20Sports%20Injury%20Prediction%20Dhruv%20M.docx)

## Results

| Model | Accuracy (600 athletes) |
|---|---|
| Claude | 97% |
| Gemini | 95% |
| DeepSeek | 93% |
| Baseline (always "high risk") | 59.5% |

All three models clearly beat the baseline. However, the dataset is synthetic and its labels came from a formula based on the same features, so this shows the models can recover that formula, not that they can predict real injuries.

## Dataset

[SIRP-600: Sports Injury Risk Prediction Dataset](https://www.kaggle.com/datasets/yuanchunhong/sirp-600-sports-injury-risk-prediction-dataset) on Kaggle: 600 synthetic athletes, 15 features, binary risk label.

## Method

The risk label was removed, and all 600 records were given to each model at once through its free chat website (June–August 2026). Each model was asked to label every athlete as high or low risk and was run once.
