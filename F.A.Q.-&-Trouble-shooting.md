


## If you encounter an error please report it in the [**issues section**](https://github.com/vertesy/MarkdownReports/issues/new).


## F.A.Q.

### 1. What is the difference between [R Markdown](http://rmarkdown.rstudio.com/) (of Rstudio) and [MarkdownReports](https://vertesy.github.io/MarkdownReports)? 

| *Feature* | R Markdown | MarkdownReports |
| --- | --- | --- | --- | 
| Code and Report | **Together**: Almost full markdown syntax in the R source code, and R code in the final report. (E.g. tables have extensive syntax) | **Separate**: A report with text and figures only (code can be included) and the R source code with minimal to no markdown *syntax*. |
| Emphasis / Aim | **Explaining a workflow** step by step | Easy, scientific **presentation of the results** of your analysis. |
| Output | "Knit" (export) to a single html or pdf file, etc. | A markdown file, with figures (.pdf) displayed in-line. Can be further exported to html or pdf. | 
| Figures | By generic R plotting functions. | Quick generation of correctly labeled plots. **Convenience features**, e.g.: easy display of filtering by thresholds, 1D or 2D error-bars, etc. Saved as saved as **vector graphic** can use it in any presentation. | 

### 2. How should I name axes, titles etc of plots?

By naming the variable. 

 - The **name of the variable** is used as the Title of the plot and as the name of the file.
 - **Dimension names** (names, row names, column names) are used to label axes.

```
Cherry_size_vs_sugar_contnent_in_2015 = cbind (
		"Size [cm]" = c(1,2,1,2,2,2,3,1),
		"Sugar Content [% dry weight]" = c(3,5,7,6,2,3,9,4) )
)

wplot(Cherry_size_vs_sugar_contnent_in_2015)

``` 



## Trouble shooting

If you encounter an error that a function is missing, it might be a missing dependency on CodeAndRoll. Try to:

       source("https://raw.githubusercontent.com/vertesy/TheCorvinas/master/R/CodeAndRoll.R")
