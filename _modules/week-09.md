---
title: Mar 11&mdash;Data wrangling, visualization and working with transit data
---

How much longer would you have to wait if you just missed a bus? Does it matter what time of day you're traveling?

**In-class**{: .label .label-red }
: We'll use `dplyr` to join the routes, trips, stop times, and stops in [CapMetro's GTFS data](https://data.texas.gov/dataset/CapMetro-GTFS/r4v4-vz24) for a particular service date. How can we tell if we lost any trips or counted some of them twice? We'll use `ggplot2` to plot the gaps between departures by time of day.
: For reference, see [joining tables](https://r4ds.hadley.nz/joins.html) and [data visualization](https://r4ds.hadley.nz/data-visualize.html) in *R for Data Science*.

A timetable tells us when the next bus is due. Did it show up? What else would we need to know to compare service in 2022 and 2027? If we can't find a comparable 2022 schedule, we can still ask whether today's service would work for a trip riders described then.
