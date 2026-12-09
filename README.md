# README

## Physical Activity and Depression (NHANES 2017 2018)

**Author:** Mikayla Stelling

**Date:** December 2026

## What this project is

This project looks at whether adults who are more physically active have lower depression scores.

## Files

```         
final-data-story/
├── README.md
├── final-data-story.Rproj
├── data/        ← NHANES data files
├── scripts/     ← R code
├── output/      ← saved graphs
└── story/
    ├── final-data-story.qmd   ← the data story code and text
    ├── final-data-story.pdf   ← the rendered story
    └── finalreferences.bib         ← bibliography
```

## How to reproduce

1.  Download this folder and open `final-data-story.Rproj` in RStudio.
2.  Install packages: `install.packages(c("tidyverse", "haven", "here"))`
3.  Open `story/final_data_story.qmd` and click **Render**. This downloads the data, cleans it, runs tests, and makes all 4 graphs.

## Data

- **Source:** NHANES 2017–2018, from the CDC (<https://wwwn.cdc.gov/nchs/nhanes/>)
- **Files used:** DEMO_J (demographics), DPQ_J (depression), PAQ_J (physical activity)
- **Downloaded:** December 4, 2026 using code in `final-data-story.qmd`

## How I made the variables

- **Depression score (`phq9`):** added up 9 questions (each 0–3), for a total of 0–27. The questions were written by the PHQ-9 authors, not me.
- **Activity minutes (`mvpa_min`):** days × minutes for 5 kinds of activity, added up.
- **Missing answers:** NHANES uses codes like 7, 9, 77, 99, 7777 and 9999 for "refused" or "don't know." I changed these to missing (NA).
- **"No" answers:** if someone said they did not do an activity, I counted it as 0 minutes.
- **Removed:** people under 18 (the PHQ-9 depression questions are only asked of adults), and people reporting over 16 hours of activity a day (Some people's answers added up to an impossible amount of activity, nearly every hour of the day).

## Graphs

- Graph 1: depression scores
- Graph 2: activity minutes
- Graph 3: average depression score by activity level
- Graph 4: percent with a depression score of 0 by activity group

## Software

R, with the tidyverse and haven packages.
