---
layout: default
title: Deng Borui | Data Science Portfolio
---

# Deng Borui

I study how data can answer practical questions, from interpreting online discussions about e-bikes to analyzing housing and automobile sales. Each project below explains how the data was used, what the figures support, and where the conclusions stop.

**Technical skills:** Python, pandas, exploratory data analysis, linear regression, Matplotlib, Plotly Dash, reproducible workflows, Git, and GitHub Pages.

## Semester project · E-bike governance in Guangzhou

**Research question:** Which governance concerns and incidents appear in Guangzhou-related e-bike discussions on Xiaohongshu, and how do speaker categories and stances shape interpretation?

In the **20,314 comments** coded by Class A Team 02, residents accounted for **61.3%**. Neutral comments (4,084) and negative evaluations (4,057) occurred at nearly the same frequency. Another 1,941 comments were coded as unclear about enforcement rules.

![Horizontal bars showing the shares of seven stance labels. Neutral and negative evaluation have almost equal counts.](assets/ebike-stance.png)

**Limitation:** The corpus covers one platform and selected hashtags. These comment frequencies do not estimate citywide opinion or the number of real-world incidents.

**Status:** Completed team project. The linked portfolio case study includes two figures and code to reproduce them from aggregate counts.

[Semester project code, aggregate data, and documentation](https://github.com/BArry12231/data-science-project/tree/main/semester-project)

## Assignment 01 · King County house sales

**Research question:** How well do living area and other house features explain sale prices in the King County teaching dataset?

Larger homes generally sold for more. On the same held-out set, R² increased from **0.491** with living area alone to **0.648** with eleven features.

![Scatter plot showing a positive relationship between living area in square feet and sale price in dollars.](assets/king-county-living-area.png)

**Limitation:** The sample represents one county from May 2014 to May 2015. A random split does not measure performance in a later housing market.

**Status:** Completed portfolio showcase based on the Assignment 01 final project.

[Assignment 01 analysis, results, and reproduction instructions](https://github.com/BArry12231/data-science-project/tree/main/assignments/01-king-county-housing)

## Assignment 02 · Automobile sales during recessions

**Research question:** How do monthly automobile sales differ during and outside recessions, overall and by vehicle type?

Across the 528 monthly records, average sales were 649 vehicles during recessions and 2,817 outside recessions, rounded to whole vehicles. Sports cars had the largest absolute difference among the recorded categories.

![Grouped bars comparing mean monthly sales during and outside recessions for each vehicle type.](assets/automobile-sales-by-type.png)

**Limitation:** The mix of vehicle types and years differs between periods. The summaries describe the course dataset.

**Status:** Completed notebook and local interactive dashboard.

[Assignment 02 notebook, dashboard, and reproduction instructions](https://github.com/BArry12231/data-science-project/tree/main/assignments/02-automobile-sales)

## Practice 09 · Iris petal measurements

**Question:** How clearly do petal length and width separate three iris species?

![Scatter plot showing iris flowers by petal length and width](petal_scatter.png)

The setosa flowers sit apart from the other two species. Versicolor and virginica overlap, so a simple boundary between them would be less reliable. The box plot below makes the difference in typical petal length easier to compare.

![Box plot comparing petal length across iris species](petal_length_boxplot.png)

The median petal lengths are 1.50 cm for setosa, 4.35 cm for versicolor, and 5.55 cm for virginica. This dataset is small and historical, so I would not assume the same pattern holds for every population of iris flowers.

**Status:** Completed descriptive analysis

**Code, data, and methods:** [Iris petal measurements on GitHub](https://github.com/BArry12231/data-science-project)

The data comes from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/53/iris) and is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
