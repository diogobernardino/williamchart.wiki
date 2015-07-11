# Bar Chart
Bar Chart is represented by [BarChartView][3] class and extends [ChartView][1]. Before you go through it I would recommend you to take a look at the [Chart][7] section where the generic chart implementation is described. Everything which is stated in this page applies to [HorizontalBarChartView][4] as well, even when not explicitly mentioned.

Implement this chart by defining it in your XML layout:

```xml
	<com.db.chart.view.BarChartView
		xmlns:chart="http://schemas.android.com/apk/res-auto"
		android:id="@+id/linechart"
		android:layout_width="match_parent"
		android:layout_height="100dp"/>
```


## Customization
Customization described here refers to [BarChartView][3] and [HorizontalBarChartView][4] specific configuration. General chart customization can be found in [Chart][7].

* **Data spacing**

	``chart:chart_barSpacing="dp"`` ``chart.setBarSpacing(dimen)`` 

	``chart:chart_setSpacing="dp"`` ``chart.setSetSpacing(dimen)``

* **Bars background** (Not Fill)

	``chart.setBarBackgroundColor(color)``

	``chart.setRoundCorners(dimen)``


## Dataset
[BarChartView][3] makes use of [BarSet][4], which extends [ChartSet][2], to manage the data to be displayed. BarSet keeps a list of objects of type [Bar][5]. Customization can be done at both, BarSet or Bar, levels.

* **Add entries**

	``dataset.addBar(new Bar(string, float))``

	``dataset.addBar(string, float)``

	``dataset.addBars(string[], float[])``

### Customization

* **Color** - Set color to the whole set or only to a specific bar.

	``dataset.setColor(color)``
	
	``bar.setColor(color)``

	``dataset.setGradientColor(colors, positions)``

[1]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/ChartView.java
[2]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/ChartSet.java
[3]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/BarChartView.java
[4]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/HorizontalBarChartView.java
[5]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/BarSet.java
[6]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/Bar
[7]: https://github.com/diogobernardino/WilliamChart/wiki/%282%29-Chart