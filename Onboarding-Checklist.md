## Welcome to the Team!

This checklist will guide you through the necessary steps to get set up and integrated into our research workflow. Please follow the steps in order, and reach out if you have any questions.

## 1. Administrative Tasks

- Read the [Research Assistant Wiki](../wiki/Home)
- Set up a GitHub account and request access to your assigned repository (provide your GitHub handle to the team lead)
- Provide your contact details (mail + GitHub handle) to the team lead

## 2. Install [R](https://cran.r-project.org/)equired Software

- Install [R](https://cran.r-project.org/) and [[RStudio](https://posit.co/download/rstudio-desktop/)](https://posit.co/download/rstudio-desktop/)
- Install Git and configure SSH keys for GitHub ([[Guide](https://happygitwithr.com/ssh-keys.html)](https://happygitwithr.com/ssh-keys.html))
- Install Quarto ([[Installation Guide](https://quarto.org/docs/get-started/)](https://quarto.org/docs/get-started/))
- Install TinyTex (for PDF output in Quarto)

## 3. Set Up Your R Environment

- Install the following R packages:
  ```r
  install.packages(c("tidyverse", "here", "janitor", "readr", "quarto", "devtools"))
  ```
- Clone your assigned GitHub repository and set up a local R project
- Read and follow the [Project Structure Guidelines](../wiki/Project-Structure)
- Configure your `.Rprofile` (if applicable) to include useful defaults

## 4. Understand the Research Workflow

- Read the [Data Management and Cleaning Guide](../wiki/Data-Management)
- Read the [Reproducible Research Guide](../wiki/Reproducible-Research)
- Review the [[Social Science Editors' README Template](https://github.com/social-science-data-editors/template_README/blob/release-candidate/templates/README.md)](https://github.com/social-science-data-editors/template_README/blob/release-candidate/templates/README.md)
- Learn about the use of Quarto for writing reports ([Guide](../wiki/Quarto-Reports))
- Walk through an example analysis using the tidyverse ([Example](../wiki/tidyverse-Analysis))

## 5. First Contribution

- Complete a small coding task assigned by your supervisor
- Push your changes directly to the assigned repository’s main branch
- Get feedback and make necessary revisions

## 6. Communication & Collaboration

- Attend team meetings
- Familiarize yourself with the GitHub Issues workflow for tracking tasks
- Follow team best practices for version control and documentation

## 7. Additional Training (Optional but Recommended)

- Complete an introduction to GitHub & Git ([[Happy Git with R](https://happygitwithr.com/)](https://happygitwithr.com/))
- Take an online R and tidyverse course (e.g., [[R for Data Science](https://r4ds.had.co.nz/)](https://r4ds.had.co.nz/))
- Learn Markdown for writing documentation and Quarto reports ([[Guide](https://quarto.org/docs/authoring/markdown-basics.html)](https://quarto.org/docs/authoring/markdown-basics.html))

---

Once you’ve completed this checklist, you are officially onboarded. Please check in with your supervisor to confirm that you are set up correctly and ready to contribute.