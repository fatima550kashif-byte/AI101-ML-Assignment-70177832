# Data Access - Task A2 (Concrete Compressive Strength)

This task uses the Concrete Compressive Strength dataset from the UCI Machine Learning Repository (id=165, I-Cheng Yeh, 1998).

## How to Load the Dataset
The dataset is fetched programmatically inside `A2_notebook.ipynb` using `ucimlrepo`:
- Package: `ucimlrepo` (`fetch_ucirepo(id=165)`)
- Source URL: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- Size: 1,030 rows x 8 input features + 1 continuous target (strength in MPa)
