# External validation on USDA FNDDS 2009–10

[Open notebook](05_external_validation.ipynb) · [Project overview](../README.md)

I used the [MLFoodProcessing files](https://github.com/menicgiulia/MLFoodProcessing/tree/main/input_data) for NOVA labels and USDA nutrient values. I kept NOVA groups 1–4, joined the nutrient tables by nutrient code and reshaped them to one row per food.

I matched 2,970 of 2,971 labeled foods by food code and converted sodium from mg to g. I used both saved forests without retraining. The [paper’s §3.3](https://arxiv.org/pdf/2512.17169#page=9) reports the best model for each panel.

| Panel | Paper accuracy | My accuracy | Macro F1 | Weighted F1 | MCC | NOVA 3 recall |
|---|---:|---:|---:|---:|---:|---:|
| With fiber | 80.7% | 83.10% | 0.7299 | 0.8278 | 0.6353 | 45.28% |
| Without fiber | 81.2% | 81.62% | 0.6887 | 0.8048 | 0.5863 | 35.84% |

The with-fiber model identified 211 of 466 NOVA 3 foods, compared with 167 without fiber. These forests used different training rows and settings. The [controlled ablation](../04_fiber_ablation/) gives a cleaner estimate of fiber's contribution.

![NOVA confusion matrices on FNDDS](confusion-matrices.png)

NOVA 4 accounted for 2,112 foods. The with-fiber model classified 133 NOVA 3 foods as NOVA 4, compared with 193 for the without-fiber model.
