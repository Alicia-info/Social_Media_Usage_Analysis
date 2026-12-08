# 📱 Social Media Usage & Age Differences

An interactive data dashboard that looks at how **age** shapes **social media habits**: daily time spent, platform preference, and whether screen time crowds out physical activity.

**Authors:** Alicia Liu, Aarav Tyagi
**Tools:** R · dplyr / tidyr · ggplot2 · Plotly · Quarto

## Research questions

1. Does daily social media use (in hours) differ across age groups, and does it crowd out physical activity?
2. Which platforms dominate among younger (≤18) and older users?
3. Is there a relationship between age group and average daily social media use?

## Data

| Dataset | Source | Notes |
|---|---|---|
| Social Media Impact on Daily Lives | [Mendeley Data](https://data.mendeley.com/datasets/9s2nmbxkrs/2) (Tuhin, Kayum & Hasan, Daffodil International University) | 522 Google Forms survey responses |
| Effects of Social Media (Responses) | [data.world](https://data.world/maheepmahat/data-of-usage-of-social-media-by-students-between-age-17-22) (Maheep Mahat) | Students aged 17–22 |

The two datasets are joined by age and split into age groups for comparison.

**Limitations:** all responses are self-reported, and the samples lean toward students, so the results may not generalize to the wider population.

## Files

| File | Description |
|---|---|
| `final project data dashbroad.qmd` | Quarto source: data cleaning, joining and visualizations |
| `final project data dashbroad.html` | Rendered interactive dashboard (download it and open it in a browser) |
| `Final Project Outline_ Social Media Usage and Age Differences.pdf` | Project outline |

## Reproduce

```r
install.packages(c("dplyr", "ggplot2", "tidyr", "stringr", "readxl", "plotly"))
```
Download the two datasets into the project folder, then render the dashboard with `quarto render "final project data dashbroad.qmd"`.
