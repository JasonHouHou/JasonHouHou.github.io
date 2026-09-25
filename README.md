# Jason's Personal Portfolio

## About

This repository contains my personal portfolio website built with Quarto. 
It showcases my background, projects, and data science work throughout the 
UBC Master of Data Science in Computational Linguistics (MDSCL) program.

The portfolio includes projects using R and Python to demonstrate skills in 
data analysis, visualization, and reproducible research. Current projects 
include an exploratory analysis of the Palmer Penguins dataset.

## Website

The published portfolio is available at:

https://JasonHouHou.github.io

## Requirements

The following software is required to reproduce this website:

- Quarto: 1.10.18
- R: 4.6.1
- uv: 0.12.7

Python and R package dependencies are recorded in `uv.lock` and `renv.lock`, 
respectively.

## Repository Structure

The main directories and files are:

- `posts/` — Quarto source files for portfolio posts and case studies
- `docs/` — rendered website files used for GitHub Pages
- `pyproject.toml` — Python project configuration and dependencies
- `uv.lock` — locked Python dependencies
- `renv.lock` — locked R dependencies
- `_quarto.yml` — Quarto website configuration

## Build Instructions

### 1. Clone the Repository

Run the following commands in the terminal:

```bash
git clone https://github.com/JasonHouHou/JasonHouHou.github.io.git
cd JasonHouHou.github.io
```

All subsequent commands should be run from the root directory of the repository.

### 2. Restore the Python Environment

Run in the terminal:

```bash
uv sync
```

This creates the Python environment and installs the dependencies recorded 
in `uv.lock`.

### 3. Restore the R Environment

Start R from the project directory:

```bash
R
```

Then, in the R console, run:

```r
renv::restore()
```

This installs the R packages recorded in `renv.lock`.

Exit R after the packages have been restored:

```r
q()
```

### 4. Render the Quarto Website

Return to the terminal and run:

```bash
uv run quarto render
```

This renders the website and writes the generated files to the `docs/` directory.

## Preview the Website Locally

To preview the website locally, run from the repository root:

```bash
uv run quarto preview
```

Quarto will start a local server and provide an address that can be opened 
in a web browser.

## Data

The case studies use the Palmer Penguins dataset from the Palmer Station 
Antarctica LTER.

[Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/)

The R case study accesses the dataset through the `palmerpenguins` R package, 
which is restored using `renv`.

The Python case study loads the Penguins dataset using Seaborn's 
`load_dataset()` function. An internet connection may therefore be required 
when building the Python case study if the dataset is not already cached locally.
