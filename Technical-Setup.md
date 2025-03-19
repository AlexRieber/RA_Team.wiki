## Introduction
This page provides step-by-step instructions to set up your technical environment for working with R, GitHub, and Quarto in our research workflow. Follow the guide carefully to ensure a smooth start.

---

## 1. Install Required Software

### [R](https://cran.r-project.org/) and RStudio
- Install [R](https://cran.r-project.org/)
- Install [[RStudio](https://posit.co/download/rstudio-desktop/)](https://posit.co/download/rstudio-desktop/)

### [Git](https://git-scm.com/downloads) and GitHub Setup
- Install [Git](https://git-scm.com/downloads)
- Configure Git with your name and email:
  ```sh
  git config --global user.name "Your Name"
  git config --global user.email "your.email@example.com"
  ```
- Set up SSH keys for GitHub ([[Guide](https://happygitwithr.com/ssh-keys.html)](https://happygitwithr.com/ssh-keys.html))
- Clone your assigned GitHub repository using:
  ```sh
  git clone git@github.com:your-org/your-repo.git
  ```
- Use **GitHub Desktop** ([[Download](https://desktop.github.com/)](https://desktop.github.com/)) or **GitKraken** ([[Download](https://www.gitkraken.com/)](https://www.gitkraken.com/)) to manage your interactions with GitHub visually.

### [Quarto](https://quarto.org/docs/get-started/) for Documentation
- Install [Quarto](https://quarto.org/docs/get-started/)
- Install LaTeX for PDF output (TinyTeX recommended):
  ```r
  install.packages("tinytex")
  tinytex::install_tinytex()
  ```

---

## 2. Set Up Your R Environment

### Install Essential R Packages
Run the following command in RStudio to install the necessary packages:
```r
install.packages(c("tidyverse", "here", "janitor", "readr", "quarto", "devtools", "usethis"))
```

### Configure Your R Project
- Open RStudio and create a new project
- If using an existing repository, open it as an R project
- Set up the `here` package for relative paths in your scripts

---

## 3. Version Control with GitHub

### Working with Git
- Use the following commands to check status and commit changes:
  ```sh
  git status
  git add .
  git commit -m "Initial setup"
  git push origin main
  ```
- Always **pull** before making changes:
  ```sh
  git pull origin main
  ```

### Branching (If Needed)
- If working on separate features:
  ```sh
  git checkout -b new-feature
  ```
- Merge back into `main` when complete:
  ```sh
  git checkout main
  git merge new-feature
  git push origin main
  ```

---

## 4. Writing Reports with Quarto
- Create a new Quarto document in RStudio (`File -> New File -> Quarto Document`)
- Learn the basics of Quarto ([[Guide](https://quarto.org/docs/authoring/)](https://quarto.org/docs/authoring/))
- Render Quarto documents in **RStudio** using the Render button or via the terminal:
  ```r
  quarto::quarto_render("my_report.qmd")
  ```

---

## 5. Troubleshooting & Help
- If you run into issues, check the [FAQ](../wiki/FAQ)
- Consult the team’s Slack/Teams workspace for quick help
- Refer to external resources like:
  - [[Happy Git with R](https://happygitwithr.com/)](https://happygitwithr.com/)
  - [[R for Data Science](https://r4ds.had.co.nz/)](https://r4ds.had.co.nz/)
  - [[Quarto Documentation](https://quarto.org/docs/)](https://quarto.org/docs/)
