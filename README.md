# DS-UA 201: Causal Inference — Fall 2026

DS-UA 201 Causal Inference (Fall 2026)

## Lab notebooks

- [Week 1: Introduction to causal inference](labs/1-Introduction.ipynb)
- [Week 2: Probability, dependence, and conditioning](labs/2-Probability.ipynb)
- [Week 3: Statistics—estimation, sampling distributions, and inference](labs/3-Statistics.ipynb)
- [Week 4: Experiments—random assignment, estimation, and interpretation](labs/4-Experiments.ipynb)
- [Week 5: Regression—description, causality, and uncertainty](labs/5-Regression.ipynb)
- [Week 6: Natural experiments and midterm review](labs/6-Natural_Experiments.ipynb)
- [Week 8: Control variables](labs/8-Control_Variables.ipynb)
- [Week 9: Matching and instruments](labs/9-Matching_Instruments.ipynb)
- [Week 10: Instrumental variables](labs/10-Instrumental_Variables.ipynb)
- [Week 11: Regression discontinuity—sharp and fuzzy RDD](labs/11-RDD.ipynb)
- [Week 12: Difference-in-differences](labs/12-DiD.ipynb)
- [Week 13: Practice final](labs/13-Practice_Final.ipynb)

## Running a notebook

Upload the notebook to [Google Colab](https://colab.research.google.com/) and choose **Runtime → Run all**. Each notebook's 'Open in Colab' link works once that notebook has been published to the Fall 2026 GitHub repository; unpublished local notebooks must be uploaded manually.

**Week 4 also uses [data/nsw.dta](data/nsw.dta).** Upload this file in Colab's Files sidebar before running the notebook. Locally, keep the `data/` and `labs/` folders in their repository locations and launch the notebook from either the repository root or `labs/`.

**Week 6 also uses [data/FinalAnon.dta](data/FinalAnon.dta)** for the historical Dutch Postcode Lottery example. Upload it in Colab’s Files sidebar, or keep `data/` and `labs/` in their repository locations when running locally.

**Week 10 also uses [data/sesame.csv](data/sesame.csv)** for the Sesame Street encouragement example. Upload this file in Colab’s Files sidebar, or keep `data/` and `labs/` in their repository locations. Week 10 also requires `linearmodels` for IV estimation and robust standard errors.

**Week 11 also uses [data/lee_data.csv](data/lee_data.csv) and [data/drinking.csv](data/drinking.csv)** for the election diagnostics and drinking-age RDD example. Upload both files in Colab’s Files sidebar, or keep `data/` and `labs/` in their repository locations.

**Week 12 also uses [data/DID_Example.csv](data/DID_Example.csv)** for the New Jersey–Pennsylvania minimum-wage example. Upload it in Colab’s Files sidebar, or keep `data/` and `labs/` in their repository locations.

Alternatively, in a local environment, use Python 3.10 or later. In an activated virtual environment, install the dependencies and start Jupyter:

```bash
python -m pip install jupyterlab numpy pandas matplotlib scipy statsmodels linearmodels
python -m jupyter lab
```

Open the notebook, then choose **Restart Kernel and Run All Cells**. Saved outputs are included for reading without execution.
