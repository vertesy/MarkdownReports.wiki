## List of Functions
Updated: 2023/07/22 11:25

For details, please use the `help()` function, or browse the source code. 

- #### 1 `setup_MarkdownReports()`

  Setup the markdown report file and the output directory, create a sub directory in "OutDir".  Its name is stamped with the script name and the modification time. Create the "path_of_report"  variable used by all log-writing and ~wplot functions. 

- #### 2 `create_set_SubDir()`

  Create or set the output directory of the script, and set the "NewOutDir" variable that is  used by all ~wplot functions. Opening pair of the create_set_Original_OutDir function.

- #### 3 `create_set_Original_OutDir()`

  Closing pair of the create_set_SubDir function. Call when chaning back to the main dir.  Set the output directory of the script, and set the "NewOutDir" variable that is   used by all ~wplot functions. 

- #### 4 `continue_logging_markdown()`

  Continue writing to an existing report file.

- #### 5 `create_set_OutDir()`

  Create or set the output directory of the script, and set the "OutDir" variable that is used by  all ~wplot functions. 

- #### 6 `wplot_save_pheatmap()`

  Save the currently active graphic device (for complicated plots).  Insert links to your markdown  report, set by "path_of_report". Name the file by naming the variable!

- #### 7 `wplot()`

  Create and save scatter plots as .pdf, in "OutDir". If mdlink = TRUE, it inserts a .pdf and a .png  link in the markdown report, set by "path_of_report". The .png version is not created, only the  link is put in place, not to overwrite previous versions. The .png version is not created, only  the link is put in place. You can add 2D error bars around the dots, or add lines (ablines) to  your plot, by setting "abline" argument to = FALSE (no line, default), "h" (horizontal, further  specified by a = y-offset), "v" (vertical, further specified by a = x-offset), "ab" (line with an  angle, further specified by a = offset, b = slope). 

- #### 8 `wscatter.fill()`

  A scatterplot with color gradient and color legend. Modified from:  http://stackoverflow.com/questions/20127282/r-color-scatterplot-points-by-col-value-with-legend 

- #### 9 `wbarplot()`

  Create and save bar plots as .pdf, in "OutDir". If mdlink = TRUE, it inserts a .pdf and a .png  link in the markdown report, set by "path_of_report". The .png version is not created, only the  link is put in place, not to overwrite previous versions.

- #### 10 `whist()`

  Create and save histograms as .pdf, in "OutDir". If mdlink = TRUE, it inserts a .pdf and a .png  link in the markdown report, set by "path_of_report". The .png version is not created, only the  link is put in place, not to overwrite previous versions. Name the file by naming the variable!  Cannot be used with dynamically called variables [e.g. call vectors within a loop]. "filtercol"  assumes  >= coloring!

- #### 11 `wboxplot()`

  Create and save box plots as .pdf, in "OutDir". If mdlink = TRUE, it inserts a .pdf and a .png  link in the markdown report, set by "path_of_report". The .png version is not created, only the  link is put in place, not to overwrite previous versions.

- #### 12 `wpie()`

  Create and save pie charts as .pdf, in "OutDir". If mdlink = TRUE, it inserts a .pdf and a .png  link in the markdown report, set by "path_of_report". The .png version is not created, only the  link is put in place, not to overwrite previous versions.

- #### 13 `wstripchart()`

  Create and save strip charts as .pdf, in "OutDir". If mdlink = TRUE, it inserts a .pdf and a .png  link in the markdown report, set by "path_of_report". The .png version is not created, only the  link is put in place, not to overwrite previous versions. 

- #### 14 `wstripchart_list()`

  Create and save stripcharts from a list as .pdf, in "OutDir". This version allows individual  coloring of each data point, by a color-list of the same dimension. If mdlink = TRUE, it inserts a  .pdf and a .png link in the markdown report, set by "path_of_report". The .png version is not  created, only the link is put in place, not to overwrite previous versions.

- #### 15 `wvioplot_list()`

  Create and save violin plots as .pdf, in "OutDir". It requires (and calls) "vioplot" package.  If mdlink = TRUE, it inserts a .pdf and a .png link in the markdown report,  set by "path_of_report". The .png version is not created, only the link is put in place,  not to overwrite previous versions. 

- #### 16 `wviostripchart_list()`

  Create and save violin plots as .pdf, in "OutDir". It requires (and calls) "vioplot" package.  If mdlink = TRUE, it inserts a .pdf and a .png link in the markdown report,  set by "path_of_report". The .png version is not created, only the link is put in place,  not to overwrite previous versions.

- #### 17 `wvenn()`

  Save venn diagrams. Unlike other ~vplot funcitons, this saves directly into a .png,  and it does not use the dev.copy2pdf() function.

- #### 18 `wbarplot_dfCol()`

  wbarplot for a column of a data frame. 

- #### 19 `whist_dfCol()`

  Use this version of whist() if you iterate over columns  or rows of a data frame.  You can name the file by naming the variable.  Cannot be used with dynamically called variables (e.g. call vectors within a loop). 

- #### 20 `pdfA4plot_on()`

  Create A4 PDFs to plot multiple subplots in one file

- #### 21 `pdfA4plot_on.layout()`

  Create A4 PDFs to plot multiple subplots in one file with custom numbers of columns in each row.  Fancy layout version of pdfA4plot_on()

- #### 22 `()`

  The pair of the "pdfA4plot_on()" function; to finish plotting in the A4 pdf.  @export  @import graphics grDevices  @importFrom clipr write_clip  @examples pdfA4plot_on.layout(plotname = "MyA4_w_layout");  hist(rnorm(100)); hist(-rnorm(100))  hist(10+rnorm(100)); pdfA4plot_off()

- #### 23 `error_bar()`

  Put error bars on top of your bar plots. This functionality is now integrated into  MarkdownReporter's wbarplot() function

- #### 24 `wlegend()`

  Quickly add a legend to an existing plot, and save the plot immediately.

- #### 25 `wlegend.label()`

  Quickly add a "text only" legend without a filled color box. to an existing plot,  and save the plot immediately. Never inserts an mdlink.

- #### 26 `barplot_label()`

  Add extra labels to your bar plots at the top or the base.

- #### 27 `wLinRegression()`

  Add linear regression, and descriptors to line to your scatter plot.  Provide the same dataframe as you provided to wplot() before you called this function

- #### 28 `subscript_in_plots()`

  Returns a formatted string that you feed to main, xlab or ylab parameters of a plot  Create an expression with subscript for axis labels.  Parsed when provided to xlab or ylab of a function.

- #### 29 `superscript_in_plots()`

  Returns a formatted string that you feed to main, xlab or ylab parameters of a plot  Create an expression with superscript for axis labels.  Parsed when provided to xlab or ylab of a function.

