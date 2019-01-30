# Preparing images for best results

The example images on [the homepage](https://github.com/ben-etc/rpi-dailycal/wiki) were all generated specifically for this program, but full color .png and .jpg images can be put into the program as well. If a screencolor argument was given, it will attempt to isolate that color. The results are not always perfect, so for _best_ results, you can prepare your images ahead of time in a photo editor.

Higher contrast images tend to produce better results. Images with a lot of yellow may be picked up as reddish when running with the `--red` parameter. Images may also lose a lot of detail due to the low resolution (640x384) of the display, but the results still tend to be usable. However, the more complex an image is, the muddier it will look. Remember that the term _grayscale_ as used above isn't even accurate! The screen uses one or two (depending on screen mode) monocolor bitmaps to generate its images. All shades of gray are actually dithered, single color bitmaps, which can make complex images look rather muddy.

If you use an image and get a muddy result, try increasing the contrast in an image editor, or converting it to black and white ahead of time with more specific color mixing options than what this script can provide.

As an example of using full-color images, I've converted the image (used under a CC0 license) located at [https://stocksnap.io/photo/8QNYADRPNH](https://stocksnap.io/photo/8QNYADRPNH) into grayscale, red, and yellow examples. This should provide some context as to what you can expect with a photograph.

`--image stock_photo.png`

[[images/stock_photo_grayscale.png|Stock photo converted to grayscale]]

------

`--image stock_photo.png --red`

[[images/stock_photo_red.png|Stock photo converted to red screen]]

------

`--image stock_photo.png --yellow`

[[images/stock_photo_yellow.png|Stock photo converted to yellow screen]]