One useful feature of using R Markdown files to do our data analysis is the ability to easily publish our results on the Web without needing to add the data files to the repo. 

## Knitting .Rmd files

RStudio uses an engine called ![knitr](https://yihui.org/knitr/) to typeset code in R Markdown files. In RStudio, open up the `.Rmd` file you want to publish. Click the dropdown next to the 'Knit' button at the top, and select 'Knit to HTML.' This should run all the blocks of R code in the `.Rmd` file, and once it's done it will output an HTML file by the same name. Check this file into Git, commit it, and push your changes.

## Viewing the R markdown

Now that your HTML file is in the repo, it's accessible on the Web since the repo is published on Github Pages. To access the output, go to `https://airpartners.github.io/data-analysis-r/your_folder/your_HTML_file_name`. For instance, one published R markdown file can be found at ![https://airpartners.github.io/data-analysis-r/ebsc/analysis](https://airpartners.github.io/data-analysis-r/ebsc/analysis).