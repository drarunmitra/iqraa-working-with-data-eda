# Working with Data in R

Exploratory Data Analysis with the tidyverse — a Quarto Reveal.js slide deck.

Part of the **IQRAA Workshop** series by Dr. Arun Mitra (AIIMS Bibinagar).

The deck walks through EDA and the core `dplyr` verbs (`distinct`, `count`,
`arrange`, `filter`, `%in%`, `summarize`, `group_by`, `mutate`, `if_else`,
`case_when`, joins, `pivot`) using the WHO tuberculosis dataset.

## Build

```r
quarto render index.qmd
```

Requires R with `tidyverse`, `here`, and `rio` installed. The rendered
`index.html` is self-contained (images and data embedded).

## Layout

```
index.qmd                       # the deck source
data/who_tubercolosis_data.csv  # WHO TB dataset used in the live code
images/                         # figures
theme/                          # iqraa.scss + code highlighting theme
```
