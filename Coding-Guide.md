## Introduction

This guide outlines the key principles we follow in writing and maintaining code, based on best practices in computational social science. The primary reference for our coding philosophy is *[[Code and Data for the Social Sciences](http://web.stanford.edu/~gentzkow/research/CodeAndData.pdf)](http://web.stanford.edu/~gentzkow/research/CodeAndData.pdf)* (especially the Code Style appendix and chapters 1, 2, 6, and 7). The goal is to ensure clarity, maintainability, and reproducibility in all research projects.

---

## 1. General Coding Principles

### Be a Good Code Citizen

- When modifying or extending existing code, **always improve** the overall quality.
- Refactor code to maintain **logical structure** as the program grows.
- Prioritize **clarity** over cleverness; write code that is easy to understand.
- Follow language-specific **style guides** (see section below).
- A **small improvement now prevents large problems later.**

### Keep It Short

- **Lines of code:** No line should exceed **100 characters** (adjust your editor settings to show a margin at 100 characters).
- **Functions:** Keep functions **under 200 lines** whenever possible.
- **Modularization:** Break long scripts into **logical, reusable components** (functions, modules, or scripts).

### Use Version Control Effectively

- Store all code in **Git repositories**.
- Follow our **template repositories** (see [[template 1](https://github.com/AlexRieber/RA_Team/wiki/_new#)](#) and [[template 2](https://github.com/AlexRieber/RA_Team/wiki/_new#)](#)).
- Commit frequently with **clear, informative messages**.
- Never commit **raw data** or large output files unless necessary.

---

## 2. Writing Clean Code

### Naming Conventions
- **Variables & Functions:** Use `snake_case` (e.g., `calculate_statistics()`).
- **Constants:** Use `UPPER_SNAKE_CASE` (e.g., `MAX_ITERATIONS`).
- **Classes (for applicable languages like Python/C++):** Use `CamelCase` (e.g., `DataProcessor`).
- **File Names:** Use `snake_case`, avoiding spaces or special characters.

### Formatting & Indentation

- Use **4-space indentation** (consistent with PEP 8 for Python and recommended for R, Stata, and C).
- Use **consistent spacing** in expressions:
  ```python
  total = value1 + value2  # ✅ Good
  total=value1+value2  # ❌ Bad
  ```
  ```r
  mean_salary <- df |> group_by(department) |> summarize(mean_salary = mean(salary, na.rm = TRUE))
  ```
- In R, enforce **tidyverse style** using:
  ```r
  install.packages("styler")
  styler::style_file("script.R")
  ```
- Use **lintr** to check for style issues:
  ```r
  install.packages("lintr")
  lintr::lint("script.R")
  ```
- Refer to the [[Tidyverse Style Guide](https://style.tidyverse.org/)](https://style.tidyverse.org/) for further details.

### Commenting & Documentation

- Write **clear inline comments** explaining non-trivial logic.
- Each script should start with a **header comment**:
  ```r
  # Analysis of Economic Growth
  # Author: Your Name
  # Date: YYYY-MM-DD
  # Purpose: Load and clean economic data, then perform regression analysis.
  ```
- For Python and R, use **docstrings** or `roxygen2` comments for functions.
  ```python
  def calculate_growth(rate, years):
      """Calculates compound growth given a rate and time period."""
      return (1 + rate) ** years
  ```
  ```r
  #' Compute GDP Growth Rate
  #' @param gdp Numeric vector of GDP values
  #' @return Growth rate as a numeric vector
  #' @export
  gdp_growth <- function(gdp) {
      return(diff(gdp) / head(gdp, -1))
  }
  ```

---

## 3. Code Organization

### Refactoring & Code Reuse

- Consolidate repetitive code into **functions or modules**.
- Replace inefficient loops with **vectorized operations** (e.g., in R or [Python](https://github.com/AlexRieber/RA_Team/wiki/_new#)).
- Keep related functions together in **modular scripts**.
- Use **configuration files** instead of hardcoding parameters.

---

## 4. Language-Specific Style Guides

[R](https://style.tidyverse.org/)efer to our detailed style guides for each language:
- **[Python](#)**
- **[R](https://style.tidyverse.org/)**
- **[[Stata](https://github.com/AlexRieber/RA_Team/wiki/_new#)](#)**
- **[[C](https://github.com/AlexRieber/RA_Team/wiki/_new#)](#)**

---

## 5. Further Resources

- *[[Code and Data for the Social Sciences](http://web.stanford.edu/~gentzkow/research/CodeAndData.pdf)](http://web.stanford.edu/~gentzkow/research/CodeAndData.pdf)*
- *Refactoring: Improving the Design of Existing Code* ([[Guide](https://github.com/AlexRieber/RA_Team/wiki/_new#)](#))
- [[PEP 8 - Python Style Guide](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/)
- [[Tidyverse R Style Guide](https://style.tidyverse.org/)](https://style.tidyverse.org/)