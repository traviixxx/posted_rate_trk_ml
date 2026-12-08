# Freight rate prediction

The model estimates the posted price in USD for each truckload in the November–December 2025 validation set. The submission includes [predictions for all 12,000 loads](validation_predictions.csv) and a [two-page assessment report](Assessment_Report.pdf) covering data checks, the train/test split and the fixed December chart from `score.py`. The prediction file follows the supplied template order and contains exactly `load_id,predicted_rate`.

## Results

We compared two estimates against the same observed posted prices. **P50** is the historical median for the directed lane and equipment type. **Advanced** fits log posted prices to shipment features and adjusts for location and lane history. At each of four training cutoffs, both estimators used only earlier records and predicted the next two months.

| Method | Mean absolute error (USD/load) | Mean absolute percentage error | Predictions within 5% of actual |
|---|---:|---:|---:|
| Historical P50 | 106.00 | 4.50% | 62.54% |
| Advanced | 30.45 | 1.29% | 99.64% |

Both estimates were available for **33,698 load–fold observations** covering **25,266 distinct loads**. Some test months appear in two windows. Advanced reduced mean absolute error by **$75.55 per load** on this matched sample, so we used it for the submission.

Across **all 37,785 eligible load–fold observations**, including lanes without a P50 reference, Advanced had **$30.89 MAE**, **$47.04 RMSE** and **1.304% WAPE**. Its historical score was **98.696/100**, above the 95-point target. These results use quality-screened labels. In the September–October test window, MAE was $28.70 on accepted labels and $84.87 with all raw labels included. The final fit retained 47,323 of the 48,000 labeled development rows. [Full validation metrics](reports/validation_metrics.json) · [Model and formulas](Freight_Rate_Model.pdf)

For the fixed Lexington → Fort Wayne Dry Van load (360 miles, 32,000 lb), forecasts ranged from **$844.23 on December 1** to **$884.05 on December 31**. November–December accuracy requires the withheld prices. The supplied scorer checks the submission format and generates the [December forecast chart](scorer_results/candidate_december.png).

## Run from the repository root

Use Python 3.13.12 and the pinned dependencies to score the supplied model and reproduce the CSV and chart.

```sh
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.lock
python predict.py
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```

To rerun training and the four historical backtests, run `python train.py --validate` before prediction. The packaged [model manifest](models/freight_rate_model.manifest.json) records the training cutoff, artifact and data hashes, and library versions.

[Original assessment instructions](Freight_Rate_ML_Assessment.pdf)
