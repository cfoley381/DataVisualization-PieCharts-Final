# DataVisualization-PieCharts-Final
Continuation of A3 using our data about pie charts. We want to make an interactive visualization.

<br> Overview:
A3 Pie Chart Ordered is our original data from the experiment. data_tidier.py goes through the data and deletes the duplicate question from our survey and transforms the data if, the |original_value - actual value| > 40, then changes the value to 100 - original_value. This data is the tidied_data.csv. Aggregate.js calculates the values for each type of alignment the average answer, mean abs error, mean error, error std dev, median answer, and total number of recorded answers. Chart-drawer implements functions for drawing the charts based on the tided data, with the correct percentage displayed and what each user guessed based on the alignment. index.html then displays the charts and the aggregation value for each chart.

<br>Progress Book Link: [link text](https://wpi0-my.sharepoint.com/:w:/g/personal/kjgreenwood_wpi_edu/cQqEfDAdnnH1QLG_PisfeCyxEgUCl55prpdjM2DEkI7lPH7bLQ)

<br> URL: [https://cfoley381.github.io/DataVisualization-PieCharts-Final/](https://cfoley381.github.io/DataVisualization-PieCharts-Final/)

<br> Video Link: https://vimeo.com/1254647776?fl=tl&fe=ec&share=copy
