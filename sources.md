---
layout: page
title: R and RStudio
permalink: /sources/
---

# R and RStudio

You don't need any prior programming experience for this class. R is the programming language we'll use. RStudio is where we'll write and run our code.

## Before our first lab on March 4

1. Download and install [R](https://cran.r-project.org/) for your operating system.
2. Download and install [RStudio Desktop](https://docs.posit.co/ide/user/download.html). The free version is all you need.
3. Open RStudio. In the Console, type `diff(c(0, 15, 30, 60))` and press Enter. You should see `[1] 15 15 30`.

Suppose a bus is scheduled to leave your stop at 8:00, 8:15, 8:30, and 9:00. The four numbers you typed are minutes after 8:00. R just calculated the time between departures. If you miss the 8:30 bus by a minute, how long will you have to wait?

If you run into trouble, send me a DM on Teams and let me know where you got stuck. If you got an error message, please send that along too.

## References for the labs

There's no need to read all of this before class. Here are a few places to look when you're working through an exercise.

* [R and the Tidyverse](https://datasciencebook.ca/intro.html), the first chapter of *Data Science: A First Introduction*, covers the basics.
* *R for Data Science* has examples of [working with rows, columns, and groups](https://r4ds.hadley.nz/data-transform.html), [joining tables](https://r4ds.hadley.nz/joins.html), and [making plots with `ggplot2`](https://r4ds.hadley.nz/data-visualize.html).
* For maps, see [spatial joins with `sf`](https://r-spatial.github.io/sf/reference/st_join.html) and [plotting spatial data with `ggplot2`](https://ggplot2.tidyverse.org/reference/ggsf.html).
* [Introduction to `r5r`](https://cran.r-project.org/web/packages/r5r/vignettes/r5r.html) walks through an example of calculating travel times.
* [Hello, Quarto](https://quarto.org/docs/get-started/hello/rstudio.html) shows you how to combine your R code, figures, and text in a single document in RStudio.

## Data for practice

If you'd like to try the same methods with different data, here are a few files from earlier versions of the course.

* [CapMetro routes and stops, June 2022](https://catalog.data.gov/dataset/capital-metro-shapefiles-june-2022)
* [2023 U.S. county boundaries](https://drive.google.com/file/d/11eA1Bp1MqdzOTq_7z49DNLt26J9_8Au4/view?usp=share_link) and [American Community Survey five-year estimates of vehicle availability](https://drive.google.com/file/d/1BbPhi-4DnIz4ouj3vsDl7krBEVOmwTOg/view?usp=share_link) with the [data dictionary for table B08201](https://drive.google.com/file/d/1r4c1x_SVLxlMFdBgnPEVY6NpRypSwG2j/view?usp=share_link)
* [New York grocery stores](https://drive.google.com/file/d/1EMS_rk85b23gDaxx2f2R1kTEQKiOi1BP/view?usp=share_link)
