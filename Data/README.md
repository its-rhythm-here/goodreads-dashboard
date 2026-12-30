# Book data

The saved CSV has 500 rows and 333 distinct author names. The collection script targets the first five pages of the Goodreads [Best Books Ever](https://www.goodreads.com/list/show/1.Best_Books_Ever) list. The list can change, so a new collection may differ from the project snapshot.

| File | Purpose |
| --- | --- |
| `data_final_500.csv` | Saved book, author, genre and rating data |
| `group 6 webscraping code.R` | Reads list and book pages, then cleans fields such as page counts and prices |
| `AuthorImage.R` | Collects links to author portraits and attempts local downloads |
| `Books_images.R` | Collects book-cover links and downloads images by position |

## Reading the snapshot

The first CSV column stores the exported row index. From this directory, inspect the data in R with the following commands.

```r
books <- read.csv("data_final_500.csv")[, -1]
nrow(books)
length(unique(books$authorName))
head(sort(table(books$top_genre), decreasing = TRUE))
```

`rater` counts ratings. `avg_rating` records a title’s average score. Use `Title` and `authorName` to identify books because rank 403 occurs twice.

The [app](../ShinyApp/README.md) and [report](../Report/README.md) each read a local copy of the same CSV. The collection scripts depend on the website’s page structure and are unnecessary for either workflow.
