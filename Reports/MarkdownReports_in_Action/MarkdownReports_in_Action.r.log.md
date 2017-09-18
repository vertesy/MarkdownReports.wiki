		Modified: 09/03/2016 | 13:08 | by: MarkdownReports_in_Action.r

_I will show an (imaginary) example workflow on complitely made up data._

**See the [MarkdownReports_in_Action.manual.r](https://github.com/vertesy/MarkdownReports/blob/83bd17a64c639163fd87308f0c0b66abcb95c041/Examples/MarkdownReports_in_Action.manual.r) for the code generating this report.**

<br><br><br>
### Hey Snowflake collector, welcome back from Reykjavik! How big are the snowflakes over there?

![](SnowflakeSizes_Reykjavik.barplot.pdf)

![](Reports/MarkdownReports_in_Action/SnowflakeSizes_Reykjavik.barplot.png)

The code:

     wbarplot(SnowflakeSizes_Reykjavik, mdlink = T)


<br><br>
### At first we would like to throw away every  measurement where the measurement bias (reported by your snowflake collecting machine) is above 10%:

![](Measurement_Bias.barplot.pdf)

![](Reports/MarkdownReports_in_Action/Measurement_Bias.barplot.png)

 76.9 %  or  10  of  13  entries in  Measurement_Bias  fall below a threshold value of:  10

The code:

      wbarplot(Measurement_Bias, ylab = "Measurement Bias (%)", 
      hline = thresholdX, filtercol = -1, mdlink = T)

<br><br>      
### Let's see how it compares with snow flakes from other cities?

![](SnowflakeSizes.stripchart.pdf)

![](Reports/MarkdownReports_in_Action/SnowflakeSizes.stripchart.png)

The code:

     wstripchart(SnowflakeSizes, tilted_text = T, mdlink = T)


<br><br>
### Let's say, we also measured the temperature of the flakes. We can color flakes that had temperature below -10:

![](SnowflakeSizes_colored_by_temp.stripchart.pdf)

![](Reports/MarkdownReports_in_Action/SnowflakeSizes_colored_by_temp.stripchart.png)

The code:

      wstripchart_list(SnowflakeSizes_colored_by_temp, 
      tilted_text = T, bg = colore, mdlink = T)

*Where `colore` is a list defining colors of each data point. It is always a list with the same dimension as the data itself.*



<br><br>
### And let's see how the correlation looks like for snowflakes in each city:

![](Mean_Snowflake_Size_and_Temp.plot.pdf)

![](Reports/MarkdownReports_in_Action/Mean_Snowflake_Size_and_Temp.plot.png)

The code:

     wplot(Mean_Snowflake_Size_and_Temp, col =3:5, cex=2,
     errorbar = T, upper = Snowflakes_SEM[,"Size"], 
     left = Snowflakes_SEM[,"Temperature"])
     
     
*And to re-save it with the legend:*

     legend("topleft", legend = rownames(Mean_Snowflake_Size_and_Temp), fill = 3:5, bty="n")
     wplot_save_this(plotname = plotnameLastPlot, mdlink = T)
