Customizable attributes in xml:

Add the app namespace using `res-auto` to the proper layout, then prefix any attribute you want to change with `app:`.
```
xmlns:app="http://schemas.android.com/apk/res-auto"
...

<com.postmates.android.merchant.widgets.CenterSliderView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="@android:color/black"
    app:baseLineColor="@android:color/white"
    app:baseLineTextColor="@android:color/white"
    app:paintColorFade="@android:color/black"
    app:unitReference="@plurals/minutes" />
```

|attribute|format type| description|
|---|---|---|
|baseLineColor|color| changes the color of the baseline |
|baseLineTextSize|dimension| changes the size of the baseline text |
|baseLineTextColor|color| changes the color of the baseline text |
|centerAnimationDuration|integer| determines the animation duration for re-centering |
|paintColorFade|color| fade color at the ends |
|tickHeightLarge|dimension|height of the large ticks in the baseline|
|tickHeightSmall|dimension|height of the small ticks in the baseline|
|tooltipHeight|dimension| height of the tooltip itself (should leave enough space for the text)|
|tooltipTextColor|color| color of tooltip text|
|tooltipTextSize|dimension| text size of the tooltip|
|unitReference|reference| this should be a reference to a plurals string attribute for the tooltip units|