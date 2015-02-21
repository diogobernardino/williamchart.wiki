```java
    Animation anim = new Animation()

    anim.setDuration(integer)
    anim.setEasing(easingFunction)
    anim.setEndAction(runnable)
    
    // Animation overlap between entries
    anim.setOverlap(float)
    // Animation overlap between entries in a specific order
    anim.setOverlap(float,int[])
    // Animation starting point
    anim.setStartPoint(float, float)
    // Include alpha transition
    anim.setAlpha(int)
    
    // Starts animation
    chart.animate(animation)
```

Implementing the interface ``BaseEasingMethod`` you can create your own easing function. I've implemented a few (credits to [Jesus Gollonet](http://jesusgollonet.com/)):

* ``LinearEase``
* ``BounceEaseOut``
* ``ElasticEaseOut``
* ``CircEaseOut``
* ``CubicEaseOut``
* ``ExpoEaseOut``
* ``QuadEaseOut``
* ``QuartEaseOut``
* ``QuintEaseOut``
* ``SineEaseOut``


StyleAnimation
--------------
By extending ``BaseStyleAnimation`` and implementing the abstract ``nextUpdate(set)`` method you can animate any set's attribute (e.g. set's thickness). Be creative! So far these are the style-animations provided:

* ``DashAnimation``
