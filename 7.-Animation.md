# Animation
Quite a lot of effort has been put in providing a wide range of features making the motion design flexible in order to fit any application.

Animate the enter and exit of data in your chart.

* **Show** - Enter animation for all datasets or only a specific one.

	``chart.show(animation)``

* **Dismiss** - Identically to `show` methods, the dismiss of data can be applied to all datasets or only a specific one.

	``chart.dismiss(animation)``     

Create your Animation object:

``Animation anim = new Animation(opt:duration)``


## Customization

* **Duration** - You can also set the duration (in [milliseconds](https://developer.android.com/reference/android/view/animation/Animation.html#setDuration(long))) of the animation with the following method.

	``anim.setDuration(integer)``

* **Easing** - Set the easing of your animation. Details about easing mentioned below.

	``anim.setEasing(EasingMethod)``

* **End Action** - Set an action to be executed once the animation is finished.

	``anim.setEndAction(runnable)``

* **Overlap and Ordering** - Animation overlap between entries, and also following a specific order.

	``anim.setOverlap(float, opt: int[])``

* **Starting point** - Specify where in the view you want the animation to start.

	``anim.setStartPoint(float, float)``

*  **Alpha** - Define how quick would you like your alpha to animate when following the translation animation.

	``anim.setAlpha(int)``



Implementing the interface ``BaseEasingMethod`` you can create your own easing function. I've implemented a few (credits to [Jesus Gollonet](http://jesusgollonet.com/)):

* ``LinearEase``
* ``BounceEase``
* ``ElasticEase``
* ``CircEase``
* ``CubicEase``
* ``ExpoEase``
* ``QuadEase``
* ``QuartEase``
* ``QuintEase``
* ``SineEase``

I recommend [this](http://easings.net/) project in case you want to understand a bit more about easing.

## Dataset Animation
Datasets animations intend to create a continuous movement of a dataset in a chart. To start the animation use the following method requiring the index to which dataset the animation will be applied and the desired animation.

	``chartView.animateSet(index, BaseStyleAnimation)``

By extending ``BaseStyleAnimation`` and implementing the abstract ``nextUpdate(set)`` method you can animate any set's attribute (e.g. set's thickness). Be creative! So far these are the style-animations provided:

* ``DashAnimation`` - Produces a forward or backward movement of a line. This effect can only be observed when having a dashed line.