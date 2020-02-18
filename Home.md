Welcome to the `android-image-slider` wiki!

## Image Loader

`android-image-slider` comes in different flavours. Each with a different Image Loader.
If you use: 

- [Coil](https://github.com/coil-kt/coil) then you must include `com.ouattararomuald:slider-coil:<version>`.
- [Glide](https://github.com/bumptech/glide) => `com.ouattararomuald:slider-glide:<version>`. 
- [Picasso](https://github.com/square/picasso) => `com.ouattararomuald:slider-picasso:<version>`.

If you want to use another library which is not currently supported, you must extend `ImageLoader#Factory` and pass your factory to `SliderAdapter`. You can take a look at the `PicassoImageLoaderFactory` implementation below.

**PicassoImageLoaderFactory**

```kotlin
class PicassoImageLoaderFactory(
  @DrawableRes private val errorResId: Int = 0,
  @DrawableRes private val placeholderResId: Int = 0,
  private val eventListener: ImageLoader.EventListener? = null
) : ImageLoader.Factory<PicassoImageLoader> {

  override fun create(): PicassoImageLoader = PicassoImageLoader(errorResId, placeholderResId, eventListener)
}
````

**PicassoImageLoader**

```kotlin
class PicassoImageLoader(
  @DrawableRes private val errorResId: Int,
  @DrawableRes private val placeholderResId: Int,
  eventListener: EventListener? = null
) : ImageLoader(eventListener) {

  /** Loads an image into the given [imageView] using the specified [path]. */
  override fun load(path: String, imageView: ImageView) {
    Picasso.get().load(path).apply {
      if (placeholderResId > 0) {
        placeholder(placeholderResId)
      }
      if (errorResId > 0) {
        error(errorResId)
      }
      fit()
      into(imageView)
    }
  }
}
```

## Animations

A slider needs (generally) animations between each slide. To create a transition, you must implement `ViewPager.PageTransformer` and pass it to `ImageSlider#pageTransformer` just like in the example below:


```kotlin
class MainActivity : AppCompatActivity() {
  
  companion object {
    private const val SLIDE_NUMBER = 10
  }

  private lateinit var imageSlider: ImageSlider
  private val imageUrls = arrayListOf(
    "http://i.imgur.com/CqmBjo5.jpg", 
    "http://i.imgur.com/zkaAooq.jpg", 
    "http://i.imgur.com/0gqnEaY.jpg"
  )

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    imageSlider = findViewById(R.id.image_slider)
    imageSlider.adapter = SliderAdapter(
      this,
      PicassoImageLoaderFactory(),
      imageUrls = imageUrls,
      descriptions = Data.generateDescriptions(imageUrls.size)
    )
    imageSlider.pageTransformer = MyPageTransformer() // Custom Page Transformer
  }
}
```

## XML Attributes

The attributes below are available for usage in your `xml` files:

Attributes | Descriptions
------------ | -------------
autoRecoverAfterTouchEvent | Determines whether or not the ImageSlider should recover after user touch event.
indicatorBackground | Reference to a background to be applied to Slider's indicator.
initialSlideDelay | Delay in milliseconds before the first slide change.
initWithAutoCycling | Determines whether or not the ImageSlider should immediately starts its transitions.
sliderBackground | Reference to a background to be applied to Slider.
slideTransitionInterval | Time in milliseconds between successive slide changes.
indicatorFillColor | Color of the filled circle that represents the current page.
indicatorPageColor | Color of the filled circles that represents pages.
indicatorRadius | Radius of the circles. This is also the spacing between circles.
indicatorSnap | Whether or not the selected indicator snaps to the circles.
indicatorStrokeColor | Color of the open circles.
indicatorStrokeWidth | Width of the stroke used to draw the circles.
indicatorsLeftMargin | Indicators left margin size.
indicatorsTopMargin | Indicators top margin size.
indicatorsRightMargin | Indicators right margin size.
indicatorsBottomMargin | Indicators bottom margin size.