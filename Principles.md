
1. ## Quick plotting with proper annotation
- Generate plots with all necessary details for others to undertands

2. ## Name the plot by **naming the variable understandably**.
- **Use dim-names:** names, row names, and column names. All plotting functions take these to label axes.
- It makes graphs traceable to the source data, as well as your code more undertandable
- _Custom naming is always possible_

3. ## Use colors defined for each data point
- Almost all plotting functions can label each data point separately (which was not the case)
- Matching colors and legends are easy to generate by `wcolorize()` and `wlegend()`
- Define the color by an object of the same dimension as your plotted variable - the most intuitive way to color each data point individually.
