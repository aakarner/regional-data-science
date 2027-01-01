---
title: Mar 25&mdash;Spatial data analysis and accessibility modeling
---

Starting today, you may use generative AI to help you write and debug R code. If you do, check the code yourself and follow the [disclosure and citation guidelines in the syllabus]({{ '/syllabus/' | relative_url }}#generative-artificial-intelligence).

**In-class**{: .label .label-red }
: We'll use `sf` to match bus stops to neighborhoods. Then we'll compare a half-mile circle around a stop with the area you can reach by walking half a mile along the street network. Map the places where the two disagree.
: For reference, see [spatial joins in `sf`](https://r-spatial.github.io/sf/reference/st_join.html) and [calculating travel times with `r5r`](https://cran.r-project.org/web/packages/r5r/vignettes/r5r.html).

What would we miss if we used neighborhood averages to describe individual riders? What difference would a gap in the [sidewalk network](https://datahub.austintexas.gov/Transportation-and-Mobility/Sidewalks/pc5y-5bpw) make?
