```xml
    <com.db.chart.view.StackBarChartView
        ... 
        chart:chart_barSpacing="dp"
        chart:chart_setSpacing="dp"
    />
```

```java
    StackBarChartView stackBarChart = new StackBarChartView()
    stackBarChart.setBarSpacing(dimen)
    stackBarChart.setSetSpacing(dimen)
    stackBarChart.setBarBackground(boolean)
    stackBarChart.setBarBackgroundColor(color)
    stackBarChart.setRoundCorners(dimen)

    BarSet barSet = new BarSet()
    barSet.addBar(string, float)
    barSet.addBars(string[], float[])

    Bar bar = new Bar(string, float)
    bar.setColor(color)
    barSet.addBar(bar)

    stackBarChart.addData(barSet)
```