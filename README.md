# README

## Physical Activity and Depression (NHANES 2017 2018)

**Author:** Mikayla Stelling

**Date:** December 2026

## What this project does

This project asks whether U.S. adults who are more physically active report fewer depressive symptoms. It uses data from the 2017–2018 National Health and Nutrition Examination Survey (NHANES). The write-up is a Quarto data story, `story/final-data-story.qmd`, which renders to a PDF.

## Files

```         
final-data-story/
├── README.md
├── final-data-story.Rproj     ← open this in RStudio
├── data/                      ← NHANES .xpt files (downloaded by the story)
├── output/
│   └── figures/               ← PNG versions of the figures
└── story/
    ├── final-data-story.qmd   ← the data story: code and text
    ├── final-data-story.pdf   ← the rendered story
    └── finalreferences.bib    ← bibliography
```

## How to reproduce

1.  Download or clone this repository and open `final-data-story.Rproj` in RStudio.
2.  Install the R packages if you don't have them: `install.packages(c("tidyverse", "haven", "here", "survey", "scales"))`
3.  Install Quarto, and a LaTeX distribution for PDF output. In R, `tinytex::install_tinytex()` installs one.
4.  Open `story/final-data-story.qmd` and click **Render**.

Rendering downloads the three NHANES files into `data/` (if they aren't already there), cleans them, runs four checks, saves the figures to `output/figures/`, and writes `story/final-data-story.pdf`. If a check fails, the render stops with an error.

## Data

- **Source:** National Health and Nutrition Examination Survey (NHANES), 2017–2018, National Center for Health Statistics, CDC: <https://wwwn.cdc.gov/nchs/nhanes/>
- **Files used:** `DEMO_J` (demographics), `DPQ_J` (depression, PHQ-9), `PAQ_J` (physical activity)
- **Population:** U.S. adults aged 18 and over who live in households (people in institutions are not included)

## How the variables were made

- **Depression score (`phq9`):** the sum of nine PHQ-9 items, each scored 0–3, giving 0–27. The PHQ-9 was developed by Kroenke, Spitzer and Williams, not by me.

- **Activity minutes (`mvpa_min`):** for each of five kinds of activity (vigorous work, moderate work, walking or biking, vigorous recreation, moderate recreation), days × minutes per day, added together.

- **Missing answers:** NHANES uses codes for "refused" and "don't know" (7 and 9 for the PHQ-9 items, 77 and 99 for days, 7777 and 9999 for minutes). These are set to missing (`NA`).

- **"No" answers:** if someone said they did not do an activity, that activity counts as 0 minutes.

- **Removed from the analysis:**

  - 19 people reporting more than 6,720 minutes a week (16 hours a day, every day), which is not realistic.
  - 786 adults with no complete PHQ-9 score.
  - 38 adults with no activity data.

  These people are left out of the analysis, but they are still counted in the sample flow chart.

## Weighting

Percentages and averages use the NHANES exam weights (`WTMEC2YR`), with primary sampling units (`SDMVPSU`) and strata (`SDMVSTRA`), through the `survey` package. Counts of people are unweighted.

## Checks

The `tests` chunk in the story checks that PHQ-9 scores are between 0 and 27, that activity minutes are between 0 and 6,720, that people who answered "no" to every activity question have 0 minutes, and that no person appears twice.

## Figures

| File | Figure | What it shows |
|------------------------|------------------------|------------------------|
| `fig1_flow.png` | Figure 1 | How the analytic sample was built |
| `fig_active.png` | Figure 2 | Share of adults in each activity group |
| `fig_phq9.png` | Figure 3 | Share of adults at each PHQ-9 score |
| `fig_central.png` | Figure 4 | Cumulative PHQ-9 distribution by activity group (the central figure) |
| `fig_intervals.png` | Figure 5 | Share scoring 10 or more, by activity minutes, with 95% confidence intervals |
| `fig_composition.png` | Figure 6 | Share of activity minutes from work, travel and leisure |

Table 1 (characteristics of adults with and without a PHQ-9 score) appears only in the PDF.

## Software

R with the tidyverse, haven, here, survey and scales packages, and Quarto for rendering.
