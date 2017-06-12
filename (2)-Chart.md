# Chart
Every WilliamChart extends [`ChartView`][1] class which encapsulates common chart features, as well as animation support. 
The data model has been also abstracted in a way that each chart will have his own extension of a generic data object, [`ChartSet`][6]. This object will keep a set of [`ChartEntry`][8] elements. Once again `ChartEntry` class is extended by each chart entry representation (e.g. [`Point`][9]). Note that defining a property in a set will always override previous customization of the same property among the entries belonging to that set.

To add dataset to be displayed by your chart.

* **Add dataset** - The type of the dataset depends on which chart you're implementing.

	``chartView.addData(set)``

	``chartView.addData(ArrayList<set>)``

Once you have the data and its customization in place you can use `show()` to draw your data. The entrance and exit of data can be done in one single invalidation or animated through several invalidations. Animation stuff is discussed in [Animation][3] page.

* **Show** - Show all datasets or only a specific one.

	``chart.show(opt:index)``

* **Dismiss** - Identically to ``show()``, the dismiss of data can be applied to all datasets or only to a specific one.

	``chart.dismiss(opt:index)``

* **Update** - Updating current datasets is also possible using the methods below. Separation of both methods was decided due to the possibility of updating more than one set in one shot.

	``chart.updateValues(index, float[])``

	``chart.notifyDataUpdate()``

* **Reset** - Resetting the chart entirely is also possible using the method below, in case the number of data points has changed or if other configuration elements should be reset.

	``chart.reset()``


## Customization
Customization described here applies to all charts extending [`ChartView`][1] class.

* **Axis** - Decide whether you want to have axis or not.	
	``chart.setAxisX(boolean)`` 
	
	``chart.setAxisY(boolean)``
	
	* **Thickness**
		
		``chart:chart_axisThickness="dp"`` ``chart.setAxisThickness(dimen)``
		
	* **Spacing** - Spacing of both borders and spacing of the outside border. 
	
		``chart:chart_axisBorderSpacing="dp"`` ``chart.setBorderSpacing(dimen)``

		``chart:chart_axisTopSpacing="dp"`` ``chart.setTopSpacing(dimen)``

	* **Color**
	
		``chart:chart_axisColor="color"`` ``chart.setAxisColor(color)``
		
	* **Step** - Distance between labels.

		``chart.setStep(integer)``
	
	* **Limits** - Define axis minimum and maximum values.
		``chart.setAxisBorderValues(int, int, int)``


* **Grid**

	``chart.setGrid(GridType.FULL/HORIZONTAL/VERTICAL, paint)``

* **Threshold line** - Draws two horizontal line along the whole chart. In order to produce a single line, the start and end value will be equal.

	``chart.setValueThreshold(float startValue, float endValue, Paint paint)``

* **Labels**
	
	``chart.setYLabels(LabelPosition.NONE/OUTSIDE/INSIDE)`` 
	
	``chart.setXLabels(LabelPosition.NONE/OUTSIDE/INSIDE)``

	* **Size**
		
		``chart:chart_fontSize="px"`` ``chart.setFontSize(integer)``
		
	* **Typeface**
		
		``chart:chart_typeface="typeface"`` ``chart.setTypeface(typeface)``

	* **Color**
	
		``chart:chart_labelColor="color"`` ``chart.setLabelsColor(color)``

	* **Format**

		``chart.setLabelsFormat(DecimalFormat)``
	* **Spacing** - Set spacing between Labels and Axis. Will be applied to both X and Y.

		``chart.setAxisLabelsSpacing(float)``

* **Shadow** - Configure the shadow of your elements (e.g. bars, points, bubbles, lines, etc).

	``chart:chart_shadowDx="dp"``

	``chart:chart_shadowDy="dp"``

	``chart:chart_shadowRadius="dp"``

	``chart:chart_shadowColor="color"``


## Touch Events
Implement interface [`OnEntryClickListener`][10] to define callbacks when an entry gets clicked. 
It gives you visibility over which dataset and entry was clicked, as well as information about the region associated to that entry. This information is useful in case you would like to display tooltips. 

```java
chart.setOnEntryClickListener(new OnEntryClickListener(){
	@Override
		public void onClick(int setIndex, int entryIndex, Rect entryRect) {
			//Do things
		}
	});
```

The usual `OnClickListener` is also provided.

```java
chart.setOnClickListener(new OnClickListener(){
	@Override
		public void onClick() {
			//Do more things
		}
	});
```


[1]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/ChartView.java
[2]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/view/AxisController.java
[3]: https://github.com/diogobernardino/WilliamChart/wiki/(7)-Animation
[4]: https://github.com/diogobernardino/WilliamChart/wiki/%282%29-Data
[5]: https://github.com/diogobernardino/WilliamChart/tree/master/library/src/com/db/chart/model
[6]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/ChartSet.java
[7]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/LineSet.java
[8]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/ChartEntry.java
[9]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/model/Point.java
[10]: https://github.com/diogobernardino/WilliamChart/blob/master/library/src/com/db/chart/listener/OnEntryClickListener.java