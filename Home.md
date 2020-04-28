Welcome to the Air Partners R data analysis wiki! This repo (`data-analysis-r`) houses our R code for analyzing data from the condensing particle counter (CPC) sensors in our team's sensor boxes. 

## First Things First

We recommend you start by looking at the [[Getting Started]] guide to get up and running with the existing code. If you're new to R and wanting to learn the specifics of the language, here are a few resources:
* [R for Data Science](https://r4ds.had.co.nz/) - also contains examples for plotting data with `ggplot`, which is an R plotting library that is useful to know
* [Introduction to Statistical Learning](http://faculty.marshall.usc.edu/gareth-james/ISL/) - more focused on specific statistical methods, but the first few chapters have useful example code for loading and parsing data

The main statistic we've calculated is the indoor/outdoor UFP ratio; you can see exactly how we go about doing this in the [[Calculating UFP Ratios]] page.

Once you've followed the steps in the Getting Started page and done some analysis, you can make the output easily viewable by publishing it within the repo, as described in the [[Publishing Analysis]] page.

## Next Steps for the Future

By the end of the current semester (SP20), we were able to set up some basic analysis and plotting of indoor/outdoor particle count ratios. (you can check out the results [here!](https://airpartners.github.io/data-analysis-r/ebsc/analysis))

The next major step is to begin incorporating meteorological data, which provides important contextual information to the particle count data (e.g., correlating spikes in particle count with particular wind speeds/directions). The meteorological data is readily available as described [here](https://github.com/airpartners/data-analysis-r/wiki/Accessing-Meteorological-Data). The [openair](https://cran.r-project.org/web/packages/openair/openair.pdf) R package contains a lot of functionality that would be useful here--a good first step would be to start exploring `openair` to determine what functionality would be useful to incorporate into our data analysis pipeline.