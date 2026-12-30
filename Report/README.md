# Book analysis report

The [R Markdown source](Group_6%20final%20report.Rmd) explores how genres, author ratings, book length and prices relate to the ratings of 500 books.

## Build the HTML report

Start R in `Report/` with Pandoc available. RStudio includes Pandoc.

```r
install.packages(c(
  "rmarkdown", "ggplot2", "dplyr", "RColorBrewer",
  "wordcloud2", "shinythemes", "reactable"
))
rmarkdown::render("Group_6 final report.Rmd")
```

Keep `data_final_500.csv` beside the source file. Open the generated HTML file locally to inspect the figures. The build does not need the Shiny server or the image collection scripts.

The analysis is descriptive. A book’s rating count cannot be used to infer its sales.
