# Predicting NOVA groups from nutrition labels

I tried to replicate the seven- and eight-nutrient Random Forest experiments in [Arora et al., *Application of machine learning to predict food processing level using Open Food Facts*](https://arxiv.org/abs/2512.17169). I wanted to see how often the models missed NOVA 3 foods and whether fiber helped.

## How close were the results?

| Nutrients | Paper products | My products | Paper RF accuracy | My hold-out accuracy | Paper RF MCC | My MCC |
|---|---:|---:|---:|---:|---:|---:|
| 8, with fiber | 479,090 | 786,273 | 84% | 83.83% | 0.68 | 0.7034 |
| 7, without fiber | 681,950 | 979,302 | 84% | 84.13% | 0.68 | 0.6960 |

The paper also tested LightGBM and CatBoost. LightGBM reached 85% with eight nutrients. I focused on Random Forest and added logistic regression as a baseline. The product sets, filtering and evaluation differ, so these are approximate comparisons. See [§2.1](https://arxiv.org/pdf/2512.17169#page=4) and [Table 1](https://arxiv.org/pdf/2512.17169#page=22).

## What I found

- With the same training rows and settings, removing fiber lowered NOVA 3 recall by 0.92 percentage points.
- On 2,970 USDA foods, the separately tuned models scored 83.10% with fiber and 81.62% without. Both missed more than half of NOVA 3.

## Notebooks and results

Each folder has a notebook and a short README. The training folders include results for all ten Random Forest configurations.

| Step | Contents |
|---|---|
| [01 · Preprocessing and EDA](01_preprocessing/) | Missing values, range checks, boxplots and correlations |
| [02 · With fiber](02_with_fiber/) | Eight features and 786,273 products |
| [03 · Without fiber](03_without_fiber/) | Seven features and 979,302 products |
| [04 · Controlled fiber ablation](04_fiber_ablation/) | Same products and settings, one feature removed |
| [05 · External validation](05_external_validation/) | USDA FNDDS 2009–10 and comparison with the paper |

## Run in Google Colab

1. Download the compressed [Open Food Facts export](https://world.openfoodfacts.org/data). Put `en.openfoodfacts.org.products.csv.gz` in `My Drive/Food_Processing_Research/`, or edit `folder` in each notebook.
2. Run 01, then 02 and 03 in separate runtimes. I used stratified 70/15/15 splits and seed 42. I fitted the scaler on training rows for logistic regression only.
3. Run 04 after 02, and 05 after both training notebooks. Keep the saved models and splits in the same Drive folder. Notebook 05 downloads the external files and installs `mdbtools` if needed.

[Python dependencies](requirements.txt) are listed for setup. Both runs used scikit-learn 1.6.1. The original export date and other package versions were not recorded. A new export may give different counts and scores. The notebooks include saved outputs for review.

## Credits

Thanks to Prof. Ganesh Bagler and Mansi Goel. The original study is by Nalin Arora and coauthors, including Prof. Bagler. I used [Open Food Facts contributors’ data](https://world.openfoodfacts.org/data) and USDA FNDDS nutrient tables with NOVA labels from [Giulia Menichetti’s MLFoodProcessing repository](https://github.com/menicgiulia/MLFoodProcessing/tree/main/input_data).
