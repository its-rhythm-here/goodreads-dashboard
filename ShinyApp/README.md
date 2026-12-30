# Run the Shiny app

Follow the [package installation steps](../README.md#run-locally) first. If your R session already starts in `ShinyApp/`, run the following commands.

```r
stopifnot(file.exists("app_grp_6.R"), file.exists("data_final_500.csv"))
shiny::runApp("app_grp_6.R", launch.browser = TRUE)
```

The script reads its CSV by relative path. If R cannot open the file, check `getwd()` and switch to the directory containing the app script.

## What to expect

- **Author Information** lists books by the selected author.
- **Book Details** shows the selected title and its share of ratings at each star level.
- **Data Visualization** uses the full dataset. Click **Show Genre Word Cloud** again to return to the plot.
- **Statistical Analysis** applies genre, rating and publication-year filters to the plots in that tab.

## Image paths

The app looks for author portraits in `Authorimages/` and covers in `book_covers/`. If a file is missing it requests `placeholder.jpg` in the same directory. The image files are excluded from version control.

The author image script writes to `AuthorImages/`, with an uppercase I. On case-sensitive systems the app expects a lowercase i. Covers use `cover_<rank>.jpg`. Two titles share rank 403, so the current naming scheme cannot distinguish their covers.
