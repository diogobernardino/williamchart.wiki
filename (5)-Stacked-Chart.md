# Stacked Bar
Bar Chart is represented by [StackBarChartView][3] class and extends [ChartView][1]. Before you go through it I would recommend you to take a look at the [Chart][7] section where the generic chart implementation is described. Everything which is stated in this page applies to HorizontalStackBarChartView as well, even when not explicitly mentioned.

Implement this chart by defining it in your XML layout:

```xml
	<com.db.chart.view.StackBarChartView
		xmlns:chart="http://schemas.android.com/apk/res-auto"
		android:id="@+id/linechart"
		android:layout_width="match_parent"
		android:layout_height="100dp"/>
```


## Customization
Customization described here refers only to [StackBarChartView][3] specific configuration. General chart customization can be found in [Chart][6].

* **Data spacing**

	``chart:chart_barSpacing="dp"`` ``chart.setBarSpacing(dimen)``

* **Bars background** (Not Fill)

	``chart.setBarBackground(boolean)``

	``chart.setBarBackgroundColor(color)``

	``chart.setRoundCorners(dimen)``


## Data
Since the StackBarChartView is also based on [BarSet][4], same as [BarChartView][6], details won't be duplicated here. Instead check [Bar Chart][7] page.


[1]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/ChartView.java
[2]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/ChartSet.java
[3]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/StackBarChartView.java
[3]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/HorizontalStackBarChartView.java
[4]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/BarSet.java
[5]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/Bar
[6]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/BarChartView.java
[7]: https://github.com/diogobernardino/WilliamChart/wiki/%282%29-Chart