```xml
    <com.db.chart.view.LineChartView
        ... 
    />
```

```java
    LineChartView chartView= new LineChartView()

    LineSet lineSet = new LineSet()
    lineSet.addPoint(new Point(string, float)
    lineSet.addPoint(string, float)
    lineSet.addPoints(string[], float[])
    
    // Style dots
    lineSet.setDots(boolean)
    lineSet.setDotsColor(color)
    lineSet.setDotsRadius(dimen)
    lineSet.setDotsStrokeThickness(dimen)
    lineSet.setDotsStrokeColor(color)
    lineSet.setDotsDrawable(drawable)
    
    // Style line
    lineSet.setLineThickness(dimen)
    lineSet.setLineColor(color)
    
    // Style background fill
    lineSet.setFill(boolean)
    lineSet.setFillColor(color)
    
    // Style type
    lineSet.setDashed(boolean)
    lineSet.setSmooth(boolean)
    
    // Between which index should the line be displayed 
    lineSet.beginAt(index)
    lineSet.endAt(index)

    chartView.addData(lineSet)
    
```