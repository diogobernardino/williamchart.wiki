# Tooltips
As the tool wants to remain free enough for each developer to adapt their charts to his application's design, no default tooltips are provided, rather than that the library provides the necessary support to implement them on your own.
Tooltips are nothing more than views, as normally customized in a XML layout format and later inflated, which will be passed to the chart when necessary.

This gives you the freedom not just to control the layout of your tooltips with all the help of Android SDK, including animation support, but also to show and dismiss them wherever and whenever decided.

* **show** 

	``chart.showTooltip(view, opt:boolean)``

* **dismiss**

	``chart.dismissTooltip(view)``
	
	``chart.dismissAllTooltip()``


A tooltip can be placed all over the chart (e.g. top of a bar, over a point, filling the whole chart's view, etc). However, in most of the cases we will want to display a tooltip when we get a callback of a click event, so you need to know where in the chart is the entry clicked in order to place the tooltip in the correct position. To get to know this position you can use the Region object passed as an argument in `onClick` method of `OnEntryClickListener`. Moreover, is also possible to find out the area occupied by the entry, which gives you again plenty of space for creativity. You may want to check some examples of tooltip implementations in the sample application.

I still believe there is space for improvements in this topic. I'm opened to suggestions.