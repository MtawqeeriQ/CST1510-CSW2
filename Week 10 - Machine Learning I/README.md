# Week 10: Machine Learning I

**This week your project gains:** nothing new inside `CST1510_CW2` itself. The deliverable is
`LAB/W10_Lab.ipynb` — a worked data-science notebook on the penguins table, covering k-nearest
neighbours, evaluation metrics, scaling, encoding and decision trees. `fetch_data.py`, `auth.py` and
`DATA/` from Weeks 8 and 9 stay exactly as they are.

```
CST1510-CSW2/
  fetch_data.py                     (Week 8)
  auth.py                           (Week 9)
  DATA/raw.csv
  DATA/users.txt                    (created when someone registers; never committed)
  Week 10 - Machine Learning I/
    DATA/penguins.csv               the data the lab uses
    LAB/W10_Lab.ipynb               the lab, completed
```

---

## Lab

Everything is in `LAB/W10_Lab.ipynb`. Every question from the activity sheet is answered in a markdown
cell under its question, and the code that produces the numbers is the cell below it.

| Activity | What it asks you to do |
|---|---|
| 1 | Familiarisation: explore the TensorFlow Playground and Genetic Cars 2, then tell parameters from hyperparameters |
| 2 | 3-nearest neighbours by eye: predict the sex of the nine penguins whose sex was not recorded |
| 3 | Classify Pebble and Pongo; read the three nearest neighbours and the distances; judge your confidence |
| 4 | Evaluation: a train/test split, one correct and one incorrect penguin, and the rare-disease trap |
| 5 | Count TP / FP / FN / TN; invent a perfectly specific and a perfectly sensitive rule |
| 6 | Z-transform Pebble and Pongo; compare `k` from 1 to 25 with a `Pipeline` |
| 7 | Twenty random train/test splits; report best, worst and average accuracy |
| 8 | Direct encoding versus one-hot encoding of species and island |
| 9 | Decision tree: which island should a lost penguin be returned to? |

## Running it

```bash
pip install pandas matplotlib scikit-learn
jupyter lab "LAB/W10_Lab.ipynb"      # then: Run All
```

`scikit-learn` must be 1.2 or newer (for `OneHotEncoder(sparse_output=...)`). The notebook finds
`DATA/penguins.csv` relative to itself, so it runs wherever the repository is cloned. Run it top to
bottom: later cells use variables from earlier ones.

## The data

`DATA/penguins.csv` is the Palmer penguins table (Horst, Hill & Gorman): 344 penguins over three
species and three islands, with bill length, bill depth, flipper length, body mass, sex and year.

- 333 rows have a sex recorded — these are the labelled penguins used for training and testing.
- 11 rows have no sex; 2 of those have no measurements either, so 9 can be predicted (Activity 2).

## A note on the title

The activity sheet is headed **"Lab 9 Activity Sheet — Machine Learning I"**, but it is the Machine
Learning I lab for Week 10; the numbering in the sheet is a slip in the course material. The folder and
notebook follow the Week 10 naming used by the rest of the repository.

## Folder

| | |
|---|---|
| `LAB/` | the notebook, completed |
| `DATA/` | the penguins data it reads |
