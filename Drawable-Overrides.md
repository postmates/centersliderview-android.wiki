# Drawable Override Values
It's possible to further customize the CenterSliderView's dragger or tooltip drawables, by overriding a these specific values.

| resource type |  name | default value |
|--|--|--|
|color|CenterSliderView__draggerFillColor | `@android:color/white` |
|color|CenterSliderView__draggerStrokeColor|`@android:color/transparent`|
|color|CenterSliderView__draggerArrowFillColor| `@android:color/black`|
|color|CenterSliderView__draggerArrowStrokeColor|`@android:color/transparent`|
|color|CenterSliderView__tooltipFillColor|`#4A565E`|
|color|CenterSliderView__tooltipStrokeColor| `@android:color/transparent`|
|integer|CenterSliderView__draggerStrokeWidth| `1`|
|integer|CenterSliderView__draggerArrowStrokeWidth| `1`|
|integer|CenterSliderView__tooltipStrokeWidth| `1`|

## Below are examples of how your files should look
`colors.xml`
```
<resources xmlns:tools="http://schemas.android.com/tools" >

   ...

    <color name="CenterSliderView__draggerFillColor" tools:override="true">@android:color/holo_orange_light</color>
    <color name="CenterSliderView__draggerStrokeColor" tools:override="true">@android:color/holo_green_light</color>
    <color name="CenterSliderView__draggerArrowFillColor" tools:override="true">@android:color/holo_blue_bright</color>
    <color name="CenterSliderView__draggerArrowStrokeColor" tools:override="true">@android:color/holo_green_dark</color>
    <color name="CenterSliderView__tooltipFillColor" tools:override="true">@android:color/holo_purple</color>
    <color name="CenterSliderView__tooltipStrokeColor" tools:override="true">@android:color/holo_red_light</color>
```

`integers.xml`
```
<resources xmlns:tools="http://schemas.android.com/tools">

   ...

    <integer name="CenterSliderView__draggerStrokeWidth" tools:override="true">5</integer>
    <integer name="CenterSliderView__draggerArrowStrokeWidth" tools:override="true">10</integer>
    <integer name="CenterSliderView__tooltipStrokeWidth" tools:override="true">8</integer>
```

The combination of these resource values would produce an image like this:
![Demo Overrides](https://github.com/postmates/centersliderview-android/blob/master/doc_files/override_drawable_demo.png)
