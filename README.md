# 🐼 Pandas notes

[Get data](#getting-data) · [Attributes & functions](#attributes-and-functions) · [Filter & sort](#selecting-filtering-and-sorting) · [Clean](#cleaning-and-creating-columns) · [Plot](#comparing-and-plotting) · [Export](#exporting)

---

## What is Pandas?

Pandas is a Python library for working with data in tables. It helps us clean messy datasets, keep the information relevant to our question and make the results easier to read.

We can use Pandas to calculate statistics like averages and compare groups. For example, we can compare the average mileage of cars by make. To draw a conclusion, we also need to consider how the data was collected and how many cars we have.

Pandas can handle large datasets that fit in memory.

## How I work with data

```mermaid
flowchart LR
    A[Get data] --> B[View and select] --> C[Clean] --> D[Compare] --> E[Plot] --> F[Export]
```

## Getting data

A **DataFrame** is a table with rows and columns. A **Series** is a single labeled sequence of values, like one column of that table.

```python
import pandas as pd

cs = pd.read_csv("../Data/car-sales.csv")
```

This path assumes you run the code from the same folder as your local `intro_pandas.ipynb`.

## Attributes and functions

An **attribute** gives us information about an object. A **function** performs a task. A function we call on an object is called a **method**.

| Example | What it does |
| --- | --- |
| `cs.columns` | Lists the column names |
| `cs.dtypes` | Shows each column’s data type |
| `cs.head()` | Shows the first five rows |
| `cs.tail(3)` | Shows the last three rows |
| `cs.describe()` | Summarizes numeric columns |
| `len(cs)` | Counts rows |

**My notes**

-

## Selecting, filtering and sorting

`cs.Make` and `cs["Make"]` select the same column here. Brackets also work with spaces, as in `cs["Odometer (KM)"]`.

| Goal | Code |
| --- | --- |
| Select two columns | `cs[["Make", "Colour"]]` |
| Select the row labeled 3 | `cs.loc[3]` |
| Select the fourth row | `cs.iloc[3]` |
| Keep only Toyotas | `cs[cs["Make"] == "Toyota"]` |
| Keep cars above 100,000 km | `cs[cs["Odometer (KM)"] > 100000]` |
| Sort by mileage, highest first | `cs.sort_values("Odometer (KM)", ascending=False)` |

> [!TIP]
> **Filtering** chooses which rows to keep. **Sorting** changes their order.
>
> Use `==` to compare values and `=` to assign a value.

For several makes, use `cs[cs["Make"].isin(["Toyota", "Honda"])]`.

**My notes**

-

## Cleaning and creating columns

```python
# Remove currency symbols and convert prices to numbers
cs["Price"] = cs["Price"].str.replace("$", "", regex=False)
cs["Price"] = cs["Price"].str.replace(",", "", regex=False).astype(float)

# Estimate missing mileage using the average
km = cs["Odometer (KM)"]
cs["Odometer (KM)"] = km.fillna(km.mean())

# Add the same value to every row
cs["Number of Wheels"] = 4
```

Use `cs.isna().sum()` to count missing values in each column. Use `cs.dropna()` to return only complete rows.

**My notes**

-

## Comparing and plotting

```python
cs.groupby("Make")["Odometer (KM)"].mean()
pd.crosstab(cs["Make"], cs["Doors"])
```

The first line gives average mileage by make. The second counts cars by make and number of doors.

**Matplotlib** is a Python library for drawing charts. A histogram groups mileage into ranges and shows how many cars fall into each range.

```python
import matplotlib.pyplot as plt

cs["Odometer (KM)"].hist()
plt.xlabel("Mileage (km)")
plt.ylabel("Number of cars")
plt.show()
```

## Exporting

```python
cs.to_csv("exported-car-sales.csv", index=False)
```

Use `index=False` to leave row labels out of the CSV.

---

## 📝 My notes

-
