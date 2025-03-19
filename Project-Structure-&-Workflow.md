## Introduction

To ensure consistency and reproducibility, all research projects follow a standardized structure inspired by best practices in data science and social science research. This guide outlines how to structure a project, manage files, and follow an efficient workflow.

---

## 1. Project Directory Structure
Each project should be organized as follows:
```
project-name/
│-- README.md               # Project overview
│-- paper/                  # Quarto or LaTeX paper/report files
│   │-- manuscript.qmd       # Main paper file (Quarto format)
│   │-- references.bib       # Bibliography (if applicable)
│   │-- figures/            # Figures used in the paper
│-- data/                   # Raw and processed data (DO NOT edit raw data manually)
│   │-- raw/                # Original raw data
│   │-- processed/          # Cleaned and transformed data
│-- R/                      # R scripts for analysis
│   │-- 01_cleaning.R       # Data cleaning script
│   │-- 02_analysis.R       # Analysis script
│   │-- 03_visualization.R  # Visualization script
│-- output/                 # Generated outputs (tables, figures, logs)
│-- .gitignore              # Files to exclude from Git tracking
```

- **Never modify raw data manually**—always create processing scripts.
- **Keep analysis scripts modular** (e.g., separate cleaning, analysis, and visualization scripts).
- **Use relative paths** via the `here` package to ensure portability ([[Guide](https://r4ds.hadley.nz/workflow-projects.html#paths-and-the-here-package)](https://r4ds.hadley.nz/workflow-projects.html#paths-and-the-here-package)).

---

## 2. Workflow Guidelines

Our workflow is based on [[GitHub Flow](https://guides.github.com/introduction/flow/)](https://guides.github.com/introduction/flow/) and assumes familiarity with its concepts.

### Step 1: Open an Issue
- Summarize the goals in the title.
- Describe the deliverables in the issue description:
  - **Production deliverables** include modifications to the production pipeline.
  - **Ephemeral deliverables** are confined to an issue subfolder `./issue` relative to the root of the repository.
- Assign one or more assignees.

### Step 2: Work on the Issue
- Open a [[linked issue branch](https://docs.github.com/en/get-started/quickstart/github-flow#working-on-a-branch)](https://docs.github.com/en/get-started/quickstart/github-flow#working-on-a-branch).
- Comment whenever:
  - You have a question (tagging the relevant person).
  - You have completed a discrete chunk of work.
  - You have devoted at least one day of work to the issue since the last update.
  - You have not worked on the issue for at least 5 business days since the last update.
  - You have a substantive interaction about the issue outside of GitHub (e.g., in a meeting).

### Step 3: Open a Pull Request (PR)
- When the goals of the issue are completed, open a PR.
- Assign one or more reviewers.
- Assign one or more assignees (usually the original issue assignees).
- Reviewers check for:
  - **Production deliverables:** Compliance with code clarity and data integrity standards.
  - **All deliverables:** Clear errors or potential reproducibility issues.
- Reviewers approve the PR once all review threads are resolved.

### Step 4: Close the Pull Request
- **Squash-merge** the issue branch back to `main` (for production deliverables).
- **Delete the issue branch** (for all deliverables).
- Comment in the original issue summarizing accomplishments and include permanent links to:
  - The latest version of the deliverable.
  - The issue subfolder (for ephemeral deliverables).
  - The final version of the issue branch before merging.
- Link the summary comment to the PR.

### Step 5: Prioritize Work
- Work should be prioritized in the following order:
  1. Older pull requests
  2. Newer pull requests
  3. Older issues
  4. Newer issues
- Age is defined by GitHub numbering.

---

## 3. Best Practices
- **Follow the project directory structure** strictly.
- **Keep all scripts modular** (separate cleaning, analysis, and visualization).
- **Use Quarto for documentation** (store reports in `paper/`).
- **Follow the Social Science Editors' [[README template](https://github.com/social-science-data-editors/template_README/blob/release-candidate/templates/README.md)](https://github.com/social-science-data-editors/template_README/blob/release-candidate/templates/README.md)** for documentation.
- **Use version control effectively** (commit regularly, write clear commit messages).
- **Ensure reproducibility** by using `renv` to manage R package dependencies.
  ```r
  install.packages("renv")
  renv::init()
  ```