# FDE course notebooks

The Google Colab notebooks for the free course *Forward Deployed AI/ML Engineer*. Most of the course's code runs in your browser, on the lesson page. A few libraries cannot run there, so their parts of a day live here as notebooks.

| Day | Notebook | What it does |
| --- | --- | --- |
| Week 3, Day 2 | [`notebooks/week-3/day-2-catboost.ipynb`](notebooks/week-3/day-2-catboost.ipynb) | Fits CatBoost on the logistics client's late deliveries, with category columns as plain text, and puts it on the day's scorecard. About 25 minutes. |
| Week 3, Day 4 | [`notebooks/week-3/day-4-umap.ipynb`](notebooks/week-3/day-4-umap.ipynb) | Draws the digits and the client's accounts in two dimensions with UMAP, beside t-SNE and PCA, and places new rows on a picture already drawn. About 15 minutes. |
| Week 3, Day 5 | [`notebooks/week-3/day-5-prophet.ipynb`](notebooks/week-3/day-5-prophet.ipynb) | Forecasts the client's weekly parcels with Prophet and with a seasonal ARIMA that is too slow for the browser, scores both on last year's peak beside the lesson's method, and shows how far reasonable methods disagree about November and December 2026. About 20 minutes. |
| Week 3 | [`notebooks/week-3/model-card-template.ipynb`](notebooks/week-3/model-card-template.ipynb) | An empty frame for the week's deliverable: five headings and the cells that load the client's files. |
| Week 4, Day 2 | [`notebooks/week-4/day-2-pytorch.ipynb`](notebooks/week-4/day-2-pytorch.ipynb) | PyTorch: tensors, autograd, the training loop, Monday's network rebuilt with its bill, dropout and batch normalisation; then a filter and a small CNN on photos of box blanks, and transfer learning with ResNet-18, frozen and fine-tuned. Needs the T4 GPU for Parts 4 to 6. About 50 minutes inside the lesson. |
| Week 4, Day 2 lab | [`notebooks/week-4/day-2-lab.ipynb`](notebooks/week-4/day-2-lab.ipynb) | The day's lab: build the tensors, a split by box, a small CNN, the training loop and a frozen ResNet-18 for the box photos, then a CNN of your own for handwritten digits. Every step checks itself. Needs the T4 GPU. About 50 minutes. |
| Week 4, Day 3 | [`notebooks/week-4/day-3-text.ipynb`](notebooks/week-4/day-3-text.ipynb) | An LSTM that reads the client's support tickets and answers "is it urgent?", built from an embedding layer, an LSTM layer and one neuron, with four gaps to fill; then spaCy: tokens, lemmas, named entities and the Matcher; GloVe as a starting point; ten starts against a tuned baseline; extraction scored with precision and recall; and November's predictions saved for Friday. No GPU needed. Part 1 in class, Parts 2 to 5 at home. |
| Week 4, Day 3 lab | [`notebooks/week-4/day-3-lab.ipynb`](notebooks/week-4/day-3-lab.ipynb) | The day's Colab lab: a vocabulary, padded rows, an LSTM for the five ticket categories with CrossEntropyLoss, the training loop, a score beside TF-IDF, and patterns for order numbers and postcodes scored against true values. Seven steps, each with a check; ends in a receipt for the lab page. No GPU needed. About 35 minutes. |
| Week 4, Day 4 | [`notebooks/week-4/day-4-bert.ipynb`](notebooks/week-4/day-4-bert.ipynb) | Fine-tune DistilBERT on the client's support tickets to answer "is it urgent?": the tokenizer and its word pieces, a batch, a new last layer, the training loop with a very small learning rate and a rule for which epoch to keep, with five gaps to fill; then three seeds, the misses beside counted words, speed, and November's predictions saved for Friday. Needs the T4 GPU. Parts 1 and 2 in class, Parts 3 to 5 at home. |
| Week 4, Day 4 lab | [`notebooks/week-4/day-4-lab.ipynb`](notebooks/week-4/day-4-lab.ipynb) | The day's Colab lab (problem 3 on the lab page): fine-tune DistilBERT on the five ticket categories, score it beside TF-IDF and time it. Six steps, each with a check; ends in a receipt for the lab page. Needs the T4 GPU. |
| Week 4, Day 5 | [`notebooks/week-4/day-5-report.ipynb`](notebooks/week-4/day-5-report.ipynb) | Score your models on the client's November tickets once, by rules fixed beforehand, compare them on the same tickets, and build the table for your comparison report. Three gaps to fill. No GPU needed. |

## Open it in Colab

[Open Week 3 Day 2 in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-3/day-2-catboost.ipynb)

[Open Week 3 Day 4 in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-3/day-4-umap.ipynb)

[Open Week 3 Day 5 in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-3/day-5-prophet.ipynb)

[Open Week 4 Day 2 in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-4/day-2-pytorch.ipynb)

[Open the Week 4 Day 2 lab in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-4/day-2-lab.ipynb)

[Open Week 4 Day 3 in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-4/day-3-text.ipynb)

[Open the Week 4 Day 3 lab in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-4/day-3-lab.ipynb)

[Open Week 4 Day 4 in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-4/day-4-bert.ipynb)

[Open the Week 4 Day 4 lab in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-4/day-4-lab.ipynb)

[Open Week 4 Day 5 in Colab](https://colab.research.google.com/github/talhaturab/fde-course-notebooks/blob/main/notebooks/week-4/day-5-report.ipynb)

Colab needs a Google account. Once it opens, press **Runtime → Run all**. The first cell installs the library the notebook needs, and the notebook reads its data from this repository, so there is nothing to upload.

## Read it without a Google account

Click the notebook in the table above. GitHub shows it with every output from the saved run already printed, so you can follow the whole thing without running anything.

## Run it on your own computer

You need Python 3 and these packages.

```bash
git clone https://github.com/talhaturab/fde-course-notebooks.git
cd fde-course-notebooks
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install catboost==1.2.10 pandas scikit-learn jupyter
jupyter notebook notebooks/week-3/day-2-catboost.ipynb
```

For Week 3 Day 4, install `umap-learn==0.6.0 matplotlib` in place of CatBoost and open `notebooks/week-3/day-4-umap.ipynb`. For Week 3 Day 5, install `prophet==1.5.0 statsmodels matplotlib` and open `notebooks/week-3/day-5-prophet.ipynb`.

Each notebook reads its data from GitHub by default. To use the copies in `data/` instead (for example, offline), set `DATA_DIR` before starting Jupyter:

```bash
DATA_DIR=../../data jupyter notebook notebooks/week-3/day-2-catboost.ipynb
```

The path is relative to the notebook's own folder.

## The data

`data/shipments_history.csv` (21,511 delivered shipments, January 2024 to September 2026), `data/shipments_history_october.csv` (994 parcels dispatched in October 2026, with no delivery times) and `data/customers_history.csv` (240 accounts) belong to the course's fictional logistics client. The client, its accounts, names and shipments are all made up for the course. No real company, person or shipment is described.

`data/box-photos/` holds 384 real photos of cardboard box blanks, used in Week 4 Day 2. They are changed copies from a public set and are shared under CC BY-NC-SA 4.0 (non-commercial, credit, share-alike). That licence covers that folder only; its own `README.md` has the credit and what was changed.

`data/ticket-messages/` holds the fictional client's support ticket messages, used in Week 4 Days 3 to 5, and `glove_tickets_50d.csv`, a cut of Stanford's GloVe word vectors under the Public Domain Dedication and License v1.0. That folder's `README.md` has the credit and what was changed. November's messages come without their answers, which are held back until the week's models are compared.
