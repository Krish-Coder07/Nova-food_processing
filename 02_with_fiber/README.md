# NOVA classification with fiber

[Open notebook](02_with_fiber.ipynb) · [Project overview](../README.md)

I used 786,273 products and eight features per 100 g. The split was 550,391 training, 117,941 validation and 117,941 test products.

## Validation

I standardized the inputs for logistic regression using the training set. I tried default weights, balanced weights and custom weights of 1.3, 2.0, 1.5 and 1.0 for NOVA 1–4. The initial forest used 100 trees and depth 20.

| Model | Accuracy | Macro F1 | NOVA 3 recall |
|---|---:|---:|---:|
| Logistic regression | 67.56% | 0.4976 | 1% |
| Balanced logistic regression | ~47% | ~0.45 | 52% |
| Custom logistic regression | ~67% | ~0.52 | 5% |
| Initial Random Forest | 83.32% | 0.8059 | 53% |
| **Tuned Random Forest** | **83.89%** | **0.8147** | **62%** |

Balanced weights helped identify NOVA 3 foods, but NOVA 4 recall fell from 96% to 34%. The two weighted logistic regression reports only show rounded scores.

## Random Forest search

I used `RandomizedSearchCV` with seed 42 to sample 10 of 1,080 settings. Each ran on three stratified training folds. I chose the highest mean macro F1 so each NOVA group counted equally.

| Run | Trees | Depth | Features | Split | Leaf | Weights | Mean macro F1 | Rank |
|---:|---:|---:|---|---:|---:|---|---:|---:|
| 1 | 50 | 25 | All | 10 | 5 | balanced | 0.78669 | 9 |
| 2 | 50 | Unlimited | All | 2 | 1 | balanced | 0.79873 | 5 |
| 3 | 100 | 20 | sqrt | 2 | 2 | None | 0.79470 | 6 |
| 4 | 150 | Unlimited | sqrt | 10 | 5 | None | 0.79252 | 7 |
| 5 | 150 | 30 | sqrt | 5 | 1 | None | 0.80607 | 2 |
| 6 | 200 | 15 | All | 2 | 2 | None | 0.77706 | 10 |
| 7 | 200 | 30 | sqrt | 5 | 1 | balanced | **0.80658** | 1 |
| 8 | 150 | 20 | sqrt | 10 | 2 | None | 0.79133 | 8 |
| 9 | 100 | 25 | sqrt | 2 | 2 | balanced | 0.80020 | 4 |
| 10 | 200 | 30 | sqrt | 5 | 2 | None | 0.80370 | 3 |

`sqrt` samples two features per split here. `All` considers every feature. Split and Leaf give the minimum samples needed to split a node or form a leaf. [See all three fold scores](cv_scores.csv).

## Hold-out test

The tuned forest scored **83.83% accuracy**, 0.8161 macro F1, 0.8346 weighted F1 and 0.7034 MCC. It identified 15,549 of 25,283 NOVA 3 products (61.50%). Sodium ranked first in feature importance (19.6%). Fiber ranked seventh (8.9%).
