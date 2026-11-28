# Linear Regression on Energy Efficiency Data

A regression study on the **Energy Efficiency** dataset, which describes 768
simulated building shapes by features such as relative compactness, surface
area, wall area, roof area, height, orientation and glazing area. I use those
features to predict each building's **heating load** and look at how
regularisation changes the model.

## What I did

1. **Renamed the columns** from `X1` to `X8` and `Y1`, `Y2` to readable
   names such as `Relative_Compactness`, `Heating_Load` and `Cooling_Load`.
2. **Simple linear regression:** plotted cooling load against relative
   compactness with a fitted regression line.
3. **Multiple linear regression:** normalised the data with `MinMaxScaler`,
   split it 70/30, and predicted heating load from all eight features.
4. **Measured performance** with MAE, residual sum of squares, RMSE and R², and
   plotted actual against predicted values.
5. **Penalisation methods:** fitted Ridge and Lasso regression and compared the
   feature weights of all three models, showing how Lasso can be used for
   feature selection.

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib and seaborn.

## Running the notebook

Open it in [Google Colab](https://colab.research.google.com/) or run it locally with Jupyter:

```bash
git clone https://github.com/Qwamzz/Linear-Regression-on-Energy-Efficiency-Data.git
cd Linear-Regression-on-Energy-Efficiency-Data
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
jupyter notebook
```

The dataset (`ENB2012_data.xlsx`) is available from the
[UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/242/energy+efficiency).
Place it next to the notebook.

> On Windows the notebook's file name is long. If cloning fails with "Filename
> too long", run `git config --global core.longpaths true` first.
