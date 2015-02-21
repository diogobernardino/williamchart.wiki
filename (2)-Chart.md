To create a new chart that requires axis extend the class ``ChartView`` and implement the necessary abstract methods. I believe the data you get from those methods should be enough to draw whatever you feel like.

```xml

    <com.db.chart.view.ChartView
        xmlns:chart="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="dp"
        ...
        chart:chart_shadowDx="dp"
        chart:chart_shadowDy="dp"
        chart:chart_shadowRadius="dp"
        chart:chart_shadowColor="color"
        chart:chart_fontSize="dp"
        chart:chart_typeface="typeface"
        chart:chart_axisBorderSpacing="dp"
        chart:chart_axisThickness="dp"
        chart:chart_axisTopSpacing="dp"
        chart:chart_axisColor="color"
        chart:chart_labelColor="color"
    />

```

```java
    
    // Customize labels
    chart.setYLabels(NONE/OUTSIDE/INSIDE)
    chart.setXLabels(NONE/OUTSIDE/INSIDE)
    chart.setLabelColor(color)
    chart.setLabelsMetric(string)
    chart.setFontSize(integer)
    chart.setTypeface(typeface)

    // Define grid
    chart.setGrid(gridtype, paint)
    
    // Show threshold line
    chart.setThresholdLine(float, paint)
	
	// Y Axis border labels
    chart.setAxisBorderValues(integer, integer, integer)
    // Step value between Y labels
    chart.setStep(integer)
    
    // Y Axis top spacing
    chart.setTopSpacing(dimen)
    
    // X Axis side spacing
    chart.setBorderSpacing(dimen)
    
    chart.setAxisX(boolean)
    chart.setAxisY(boolean)
    
    // Show both chart and its data
    chart.show(opt:index, opt:animation)
    
    // Dismiss data from chart
    chart.dismiss(opt:animation)
    chart.dismiss(index)
    
    // Update values of a given set
    chart.updateValues(int, array)
    // Notify chart about updated values
    chart.notifyDataUpdate()

    // Tooltip support
    chart.showTooltip(view, opt:boolean)
    chart.dismissTooltip(view)
    
    // Movement effect
    chartView.animateSet(index)
    
```
