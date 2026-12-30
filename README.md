# Goodreads dashboard

Compare how readers rate books across genres, authors and publication years. This R Shiny dashboard explores **500 books by 333 authors** from a Goodreads list, with an accompanying R Markdown analysis.

![Shiny dashboard comparing average book ratings across Fantasy, Young Adult, Fiction, Romance and Classics](docs/genre-ratings.png)

## Try a comparison

1. Open **Statistical Analysis → Genre Ratings**. Add Fantasy, Classics, Young Adult and Romance alongside Fiction.
2. Move the publication-year slider to see how the distributions change. Each box summarises the average ratings of books in one genre.
3. Switch to **Variable Relationships** and compare **Number of Pages** with **Average Rating**.
4. Use **Book Details** for a single title’s star-rating distribution, or **Author Information** for a table of that author’s books.

The **Data Visualization** tab also includes genre and format charts, scatter plots and a genre word cloud.

## Run locally

Open R in the repository root. Install the packages once, then start the app. This workflow was tested with R 4.5.1.

```r
install.packages(c(
  "shiny", "shinythemes", "ggplot2", "dplyr",
  "RColorBrewer", "wordcloud2", "reactable"
))
setwd("ShinyApp")
shiny::runApp("app_grp_6.R", launch.browser = TRUE)
```

The app reads `ShinyApp/data_final_500.csv` from its working directory. You can explore the saved data without running the collection scripts. Stop the app with `Ctrl+C` in a terminal or `Esc` in RStudio.

> [!NOTE]
> The dataset captures a selected list of popular books. Rating counts measure activity on Goodreads and cannot establish book sales or readership across the wider market.

## Project structure

| Folder | Contents |
| --- | --- |
| [ShinyApp](ShinyApp/README.md) | Shiny interface, reactive filters, tables and plots |
| [Data](Data/README.md) | Goodreads collection and cleaning scripts using rvest, httr and tidyverse |
| [Report](Report/README.md) | R Markdown analysis of ratings, genres, page counts and prices |
| `docs/` | Screenshot of the genre comparison |

<details>
<summary>Render the analysis separately</summary>

Start a fresh R session in the repository root after installing the app packages. You also need Pandoc, available with RStudio.

```r
install.packages("rmarkdown")
rmarkdown::render("Report/Group_6 final report.Rmd")
```

The report uses its own copy of the same CSV. See the [report notes](Report/README.md) for details.

</details>

## Status

Completed group project for MTH208 (Data Science Lab I), Group 6, IIT Kanpur. The author portraits and book covers are optional local assets. The image areas may appear blank without them. Charts and tables use the CSV.
