Customizable attributes in xml:

Add the app namespace using `res-auto` to the proper layout, then prefix any attribute you want to change with `app:`.  The example below shows the defaults.
```
xmlns:app="http://schemas.android.com/apk/res-auto"
...

<com.postmates.android.merchant.widgets.CenterSliderView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="@android:color/black"
    app:baseLineColor="@android:color/white"
    app:baseLineTextColor="@android:color/white"
    app:baseLineTextSize="15sp"
    app:centerAnimationDuration="300"
    app:paintColorFade="@android:color/black"
    app:tickHeightLarge="12dp"
    app:tickHeightSmall="6dp"
    app:tooltipHeight="48dp"
    app:tooltipTextColor="@android:color/white"
    app:tooltipTextSize="18sp"
    app:unitReference="@plurals/center_slider_view_units" />
```

|attribute|format type| description|
|---|---|---|
|baseLineColor|color| changes the color of the baseline |
|baseLineTextColor|color| changes the color of the baseline text |
|baseLineTextSize|dimension| changes the size of the baseline text |
|centerAnimationDuration|integer| the re-centering animation duration in milliseconds |
|paintColorFade|color| fade color at the ends |
|tickHeightLarge|dimension|height of the large ticks in the baseline|
|tickHeightSmall|dimension|height of the small ticks in the baseline|
|tooltipHeight|dimension| height of the tooltip itself (should leave enough space for the text)|
|tooltipTextColor|color| color of tooltip text|
|tooltipTextSize|dimension| text size of the tooltip|
|unitReference|reference| this should be a reference to a plurals string attribute for the tooltip units|