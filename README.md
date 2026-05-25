# Data-Visualization-with-Python-tips-
![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-teal?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

> A complete documentation of everything I learned about **Matplotlib** and **Seaborn** — two of the most powerful Python data visualization libraries.

---

## 📁 Table of Contents

- [Matplotlib](#-matplotlib)
  - [Basic Plotting](#1-basic-plotting)
  - [Figure and Axes](#2-figure-and-axes)
  - [Customizing Plots](#3-customizing-plots)
  - [Marker Styles and Line Styles](#4-marker-styles-and-line-styles)
  - [Subplots and Multiple Figures](#5-subplots-and-multiple-figures)
- [Seaborn](#-seaborn)
  - [Aesthetic Styles and Themes](#1-aesthetic-styles-and-themes)
  - [Visualizing Distributions](#2-visualizing-distributions)
  - [Visualizing Categorical Data](#3-visualizing-categorical-data)
  - [Visualizing Relationships](#4-visualizing-relationships)
  - [FacetGrid and PairGrid](#5-facetgrid-and-pairgrid)
  - [Customizing Seaborn Plots](#6-customizing-seaborn-plots)

---

## 📈 Matplotlib

Matplotlib is the foundational Python library for creating static, animated, and interactive visualizations. It gives full control over every part of a plot.

---

### 1. Basic Plotting

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 30, 40, 50]

# Line Chart
plt.plot(x, y)
plt.title("Basic Line Chart")
plt.xlabel("X Axis")
plt.ylabel("Y Axis")
plt.show()

# Bar Chart
plt.bar(x, y, color="steelblue")
plt.show()

# Scatter Plot
plt.scatter(x, y, color="red")
plt.show()
```

---

### 2. Figure and Axes

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

ax.plot([1, 2, 3], [4, 5, 6])
ax.set_title("Using Figure and Axes")
ax.set_xlabel("X")
ax.set_ylabel("Y")

plt.show()
```

> 💡 **Key Concept:** `Figure` is the whole window/page. `Axes` is the actual plot area inside the figure.

---

### 3. Customizing Plots (Labels, Legends, Titles, Ticks)

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y1 = [10, 20, 30, 40, 50]
y2 = [15, 25, 35, 45, 55]

plt.plot(x, y1, label="Series A")
plt.plot(x, y2, label="Series B")

plt.title("Customized Plot")
plt.xlabel("X Axis Label")
plt.ylabel("Y Axis Label")
plt.legend()
plt.xticks([1, 2, 3, 4, 5])
plt.yticks([10, 20, 30, 40, 50])

plt.show()
```

---

### 4. Marker Styles and Line Styles

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 30, 40, 50]

plt.plot(x, y, linestyle="--", marker="o", color="blue", label="Dashed + Circle")
plt.plot(x, [v+5 for v in y], linestyle="-.", marker="s", color="red", label="Dash-dot + Square")
plt.plot(x, [v+10 for v in y], linestyle=":", marker="^", color="green", label="Dotted + Triangle")

plt.legend()
plt.title("Marker and Line Styles")
plt.show()
```

| Line Style | Code |
|---|---|
| Solid | `-` |
| Dashed | `--` |
| Dash-dot | `-.` |
| Dotted | `:` |

---

### 5. Subplots and Multiple Figures

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 30, 40, 50]

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4))

ax1.plot(x, y, color="blue")
ax1.set_title("Line Chart")

ax2.bar(x, y, color="orange")
ax2.set_title("Bar Chart")

plt.suptitle("Multiple Subplots")
plt.tight_layout()
plt.show()
```

---

## 🌊 Seaborn

Seaborn is built on top of Matplotlib. It produces beautiful statistical plots with much less code and integrates perfectly with Pandas DataFrames.

---

### 1. Aesthetic Styles and Themes

```python
import seaborn as sns
import matplotlib.pyplot as plt

# Available styles: darkgrid, whitegrid, dark, white, ticks
sns.set_style("whitegrid")

tips = sns.load_dataset("tips")
sns.barplot(x="day", y="total_bill", data=tips)
plt.title("Bar Chart with Whitegrid Style")
plt.show()
```

---

### 2. Visualizing Distributions

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# Histogram
sns.histplot(tips["total_bill"], bins=20, kde=True)
plt.title("Distribution of Total Bill")
plt.show()

# KDE Plot
sns.kdeplot(tips["total_bill"], fill=True)
plt.title("KDE Plot")
plt.show()
```

---

### 3. Visualizing Categorical Data

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# Bar Chart
sns.barplot(x="day", y="total_bill", data=tips)
plt.title("Average Bill by Day")
plt.show()

# Box Plot
sns.boxplot(x="day", y="total_bill", data=tips)
plt.title("Bill Distribution by Day")
plt.show()

# Pie Chart (using Matplotlib with Seaborn palette)
sizes = [30, 25, 20, 25]
labels = ["Thu", "Fri", "Sat", "Sun"]
colors = sns.color_palette("pastel")
plt.pie(sizes, labels=labels, colors=colors, autopct="%1.1f%%")
plt.title("Pie Chart - Days")
plt.show()
```

---

### 4. Visualizing Relationships

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# Scatter Plot
sns.scatterplot(x="total_bill", y="tip", data=tips, hue="sex")
plt.title("Bill vs Tip")
plt.show()

# Heatmap (Correlation)
sns.heatmap(tips.corr(numeric_only=True), annot=True, cmap="coolwarm")
plt.title("Correlation Heatmap")
plt.show()
```

---

### 5. FacetGrid and PairGrid

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# FacetGrid
g = sns.FacetGrid(tips, col="sex", row="time")
g.map(sns.scatterplot, "total_bill", "tip")
plt.show()

# PairPlot
iris = sns.load_dataset("iris")
sns.pairplot(iris, hue="species")
plt.show()
```

---

### 6. Customizing Seaborn Plots (Palette, Style, Context)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

sns.set_palette("Set2")
sns.set_context("talk")   # Options: paper, notebook, talk, poster
sns.set_style("darkgrid")

sns.barplot(x="day", y="total_bill", data=tips)
plt.title("Fully Customized Seaborn Plot")
plt.show()
```

---

## 🆚 Matplotlib vs Seaborn — Quick Comparison

| Feature | Matplotlib | Seaborn |
|---|---|---|
| Code Length | More code | Less code |
| Default Style | Basic | Beautiful & modern |
| Best For | Custom/full control | Statistical plots |
| DataFrame Support | Manual | Built-in |
| Built On | Independent | Built on Matplotlib |

---

## ✅ Topics Completed

### Matplotlib
- [x] Basic Plotting
- [x] Figure and Axes
- [x] Customizing Plots (Labels, Legends, Titles, Ticks)
- [x] Marker Styles and Line Styles
- [x] Subplots and Multiple Figures

### Seaborn
- [x] Aesthetic Styles and Themes
- [x] Visualizing Distributions
- [x] Visualizing Categorical Data (Bar Charts, Histograms, Scatter Plots, Pie Charts)
- [x] Visualizing Relationships
- [x] FacetGrid and PairGrid
- [x] Customizing Seaborn Plots (Palette, Style, Context)

---

## 🗺️ What's Next

- [ ] SQL — Querying Databases
- [ ] Power BI / Tableau — Business Dashboards
- [ ] End-to-end Data Analytics Project

---

## 🎯 Goal

To land my **first Data Analyst job** and grow in the analytics field. Open to opportunities! 🚀

---

## 📬 Connect With Me

- 💼 LinkedIn: *[www.linkedin.com/in/satyam-shukla-92615928a]*
- 📧 Email: *[shuklasatyam9568@gmail.com]*

---

> *"The goal is to turn data into information, and information into insight."* — Carly Fiorina
