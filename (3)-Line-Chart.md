# Line Chart
Line Chart is represented by [LineChartView][3] class and extends [ChartView][1]. Before you go through it I would recommend you to take a look at the [Chart][6] section where the generic chart implementation is described. 

Implement this chart by defining it in your XML layout:

```xml
	<com.db.chart.view.LineChartView
		xmlns:chart="http://schemas.android.com/apk/res-auto"
		android:id="@+id/linechart"
		android:layout_width="match_parent"
		android:layout_height="100dp"/>
```
## Customization
Customization described here refers to [LineChartView][3] specific configuration. Generic chart customization can be found in [Chart][7].

* **Clickable Area**

	``chart.setClickablePointRadius(radius)``


## Dataset
[LineChartView][3] makes use of [LineSet][4], which extends [ChartSet][2], to manage the data to be displayed. LineSet keeps a list of objects of type [Point][5].

* **Add entries**

       ` LineSet dataset = new LineSet(String[] labels, Float[] values);`

	``dataset.addPoint(new Point(string, float))``

	``dataset.addPoint(string, float)``

### Customization

* **Dots**

	* **Color**

		``dataset.setDotsColor(color)``
	
	* **Radius**
	 
		``dataset.setDotsRadius(dimen)``
   
   * **Stroke** 
	
		``dataset.setDotsStrokeThickness(dimen)``
    
		``dataset.setDotsStrokeColor(color)``

	* **Drawable**

		``dataset.setDotsDrawable(drawable)``

   * Note: the above methods will only affect points in the dataset at the time of method execution; points added afterwards will not have these same options set

* **Line**

	* **Type**
		
		``dataset.setDashed(intervals)``

		``dataset.setSmooth(boolean)``

	* **Thickness**

		``dataset.setThickness(dimen)``
	
	* **Color**

		``dataset.setColor(color)``
	
	* **Begin/End**
    
		``dataset.beginAt(index)``

		``dataset.endAt(index)``

* **Fill**

	``dataset.setFill(color)``

	``dataset.setGradientFill(color[], float[])``


[1]: https://github.com/diogobernardino/WilliamChart/blob/master/williamchart/src/main/java/com/db/chart/view/ChartView.java
[2]: https://github.com/diogobernardino/WilliamChart/blob/master/williamchart/src/main/java/com/db/chart/model/ChartSet.java
[3]: https://github.com/diogobernardino/WilliamChart/blob/master/williamchart/src/main/java/com/db/chart/view/LineChartView.java
[4]: https://github.com/diogobernardino/WilliamChart/blob/master/williamchart/src/main/java/com/db/chart/model/LineSet.java
[5]: https://github.com/diogobernardino/WilliamChart/blob/master/williamchart/src/main/java/com/db/chart/model/Point.java
[6]: https://github.com/diogobernardino/WilliamChart/wiki/%282%29-Chart