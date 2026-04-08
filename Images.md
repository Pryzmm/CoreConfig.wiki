Tooltips in configurations can support images, and images also have the choice to be animated. Animated images follow the same as vanilla resource packs, in the sense of stacking frames on top of each other. This mod, however, does **not** require the use of atlases or `.mcmeta`s to make the image animated, and instead only requires 2 extra arguments in the builder.

When making an image in an entry builder, you'll have two options:
```java
image(String path, int width, int height); // normal image
image(String path, int width, int height, int frameHeight, int ticks); // animated image
```

Should be self-explanatory, but just in case:
- `path`: The path to the image, i.e. `textures/config/switch_texture.png`
- `width`: The width of the image
- `height`: The height of the **full image**
- `frameHeight`: Defaults to `height`; the height to display a **frame of the image**
- `ticks`: Defaults to `-1`; the amount of time in ticks before displaying the next frame

> [!NOTE]
> If the `frameHeight` is not a multiple of `height`, your animation will not properly play.
> <br>
> (i.e. a `frameHeight` of 43 and a `height` of 86 will run an animation, but a `frameHeight` of 57 will not)