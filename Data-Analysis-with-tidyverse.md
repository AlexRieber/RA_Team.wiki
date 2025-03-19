The tidyverse is a collection of R packages designed for data science. It provides a coherent, efficient, and readable framework for data manipulation, visualization, and modeling. This guide outlines how to use the tidyverse for data analysis in our research workflow.

---

## 1. Loading tidyverse and Setting Up the Environment

Before starting your analysis, ensure that you have the tidyverse installed:

```r
install.packages("tidyverse")
```

Load the core tidyverse packages:

```r
library(tidyverse)
```

Use `here` to manage file paths correctly:

```r
library(here)
df <- here("data", "raw", "dataset.csv") |> read_csv()
```

For reproducibility, document package versions using `sessioninfo`:

```r
install.packages("sessioninfo")
sessioninfo::session_info()
```

---

## 2. Data Import and Cleaning

### Reading Data

The tidyverse provides functions for reading various file formats:

```r
# CSV
read_csv("data/raw/data.csv")

# Excel
library(readxl)
read_excel("data/raw/data.xlsx", sheet = 1)

# Stata
library(haven)
read_dta("data/raw/data.dta")
```

### Cleaning Data with janitor

To standardize column names and remove duplicates:

```r
library(janitor)
df <- "data/raw/data.csv" |> 
  read_csv() |>
  clean_names() |>
  distinct()
```

---

## 3. Data Manipulation

Use `dplyr` for data wrangling:

```r
# Selecting specific columns
df |> select(id, name, age)

# Filtering rows
df |> filter(age > 30)

# Mutating columns
df |> mutate(age_group = if_else(age > 30, "Senior", "Junior"))

# Grouping and summarizing
df |> group_by(department) |> summarize(avg_salary = mean(salary, na.rm = TRUE))
```

---

## 4. Data Visualization with ggplot2

### Creating Basic Plots

```r
# Scatter plot
ggplot(df, aes(x = age, y = salary)) +
  geom_point()

# Histogram
ggplot(df, aes(x = age)) +
  geom_histogram(binwidth = 5)
```

### Customizing Plots

```r
ggplot(df, aes(x = department, y = salary, fill = department)) +
  geom_boxplot() +
  theme_minimal()
```

---

## 5. Joining and Reshaping Data

### Merging Datasets

```r
left_join(df1, df2, by = "id")
```

### Reshaping Data

```r
# Pivoting from wide to long
df_long <- df |> pivot_longer(cols = starts_with("year"), names_to = "year", values_to = "value")
```

---

## 6. Automating Reports with Quarto

To integrate results into reports:

1. Create a Quarto file (`.qmd`).
2. Add the following YAML header:

```yaml
---
title: "Data Analysis Report"
author: "Your Name"
format: pdf
---
```

3. Source your R scripts in the quarto document where you like to have the figure/table

## 7. Best Practices

- Keep raw data untouched; always work with processed data.
- Use consistent naming conventions.
- Write modular scripts (separate cleaning, analysis, visualization).
- Document assumptions and transformations within scripts.
- Ensure reproducibility using `renv` for dependency management.

