# Preparing Open Food Facts

[Open notebook](01_preprocessing.ipynb) · [Project overview](../README.md)

I read the tab-separated [Open Food Facts export](https://world.openfoodfacts.org/data) and kept the product name, NOVA label and nutrient values per 100 g. I excluded product names from training.

- I started with 4,970,524 Open Food Facts records. 75.53% lacked a NOVA label, leaving 1,216,233 labeled products.
- Fiber was missing in 61.29% of the raw records. Missingness ranged from 28.02% for energy to 37.34% for sodium among the other seven features.
- I dropped incomplete rows separately for each panel. I kept energy within 0–900 kcal and each other nutrient within 0–100 g per 100 g.
- I checked boxplots, correlations and means trimmed by 5%, 10% and 15% at each end. Trimming only affected the summaries. Energy and fat had the strongest correlation in both panels (0.79 and 0.81).

| Cleaning step | With fiber | Without fiber |
|---|---:|---:|
| All required values present | 800,756 | 994,376 |
| After range checks | 786,273 | 979,302 |

### Missing values in the raw export

| Field | Missing | Field | Missing |
|---|---:|---|---:|
| NOVA label | 75.53% | Product name | 7.02% |
| Fiber | 61.29% | Sodium | 37.34% |
| Saturated fat | 34.59% | Sugars | 33.00% |
| Fat | 28.70% | Carbohydrates | 28.66% |
| Protein | 28.58% | Energy | 28.02% |

Dropping the fiber column before removing incomplete rows let me keep 193,029 additional products after filtering. NOVA 4 made up about 62–64% of both samples. NOVA 2 was the smallest class.

The notebook writes `with_fiber.parquet` and `without_fiber.parquet` to Drive for the two training runs.
