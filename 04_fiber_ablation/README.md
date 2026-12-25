# Controlled fiber ablation

[Open notebook](04_fiber_ablation.ipynb) · [Project overview](../README.md)

I cloned the [eight-feature forest](../02_with_fiber/) with 200 trees, depth 30 and balanced weights. I removed only fiber and retrained on the same 550,391 products without further tuning. On the same 117,941 validation foods, accuracy fell by **0.63 percentage points** and NOVA 3 recall by **0.92 points**.

| Validation | Accuracy | Macro F1 | Weighted F1 | MCC | NOVA 3 recall |
|---|---:|---:|---:|---:|---:|
| With fiber | 83.89% | 0.8147 | 0.8354 | 0.7045 | 61.99% |
| Fiber removed | 83.26% | 0.8079 | 0.8290 | 0.6932 | 61.08% |

![Validation scores before and after removing fiber](validation.png)

The [separate seven-feature run](../03_without_fiber/) included more products and used different settings. This comparison keeps both fixed. I used the validation split only.
