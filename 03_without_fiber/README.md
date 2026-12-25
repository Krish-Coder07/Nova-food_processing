# NOVA classification without fiber

[Open notebook](03_without_fiber.ipynb) · [Project overview](../README.md)

I dropped fiber before removing incomplete rows. This left 979,302 products and seven features. The split was 685,511 training, 146,895 validation and 146,896 test products.

## Validation

I standardized the inputs for logistic regression using the training set. I tried default weights, balanced weights and custom weights of 1.3, 2.0, 1.5 and 1.0 for NOVA 1–4. The initial forest used 100 trees and depth 20.

| Model | Accuracy | Macro F1 | NOVA 3 recall |
|---|---:|---:|---:|
| Logistic regression | 68.49% | 0.4802 | ~0% |
| Balanced logistic regression | 47.11% | 0.4719 | 53% |
| Custom logistic regression | 68.26% | 0.5118 | 1% |
| Initial Random Forest | 83.13% | 0.7957 | 48% |
| **Tuned Random Forest** | **84.19%** | **0.8104** | **54%** |

Predicting NOVA 4 for every product already gave 63.61% accuracy. Default logistic regression missed almost every NOVA 3 product. Balanced weights improved recall but dropped overall accuracy below that baseline.

## Random Forest search

I used `RandomizedSearchCV` with seed 42 to sample 10 of 1,080 settings. Each ran on three stratified training folds. I chose the highest mean macro F1 so each NOVA group counted equally.

| Run | Trees | Depth | Features | Split | Leaf | Weights | Mean macro F1 | Rank |
|---:|---:|---:|---|---:|---:|---|---:|---:|
| 1 | 50 | 25 | All | 10 | 5 | balanced | 0.77768 | 9 |
| 2 | 50 | Unlimited | All | 2 | 1 | balanced | 0.79181 | 5 |
| 3 | 100 | 20 | sqrt | 2 | 2 | None | 0.78542 | 7 |
| 4 | 150 | Unlimited | sqrt | 10 | 5 | None | 0.78671 | 6 |
| 5 | 150 | 30 | sqrt | 5 | 1 | None | **0.79959** | 1 |
| 6 | 200 | 15 | All | 2 | 2 | None | 0.76441 | 10 |
| 7 | 200 | 30 | sqrt | 5 | 1 | balanced | 0.79943 | 2 |
| 8 | 150 | 20 | sqrt | 10 | 2 | None | 0.78232 | 8 |
| 9 | 100 | 25 | sqrt | 2 | 2 | balanced | 0.79358 | 4 |
| 10 | 200 | 30 | sqrt | 5 | 2 | None | 0.79738 | 3 |

`sqrt` samples two features per split here. `All` considers every feature. Split and Leaf give the minimum samples needed to split a node or form a leaf. [See all three fold scores](cv_scores.csv).

## Hold-out test

The tuned forest scored **84.13% accuracy**, 0.8095 macro F1, 0.8334 weighted F1 and 0.6960 MCC. It identified 15,716 of 29,189 NOVA 3 products (53.84%) and classified 41.72% as NOVA 4. Sodium ranked first in feature importance (20.2%).
