# Raspberry Pi Daily Calendar Advanced Usage and Examples

Note: all images from this point on are simulated.

## Image options

### Screencolor modes

**Options:** `(default) | --red | --yellow`

The program supports 3 different screen modes. By default, if `--red` or `--yellow` are not supplied, the program will run in grayscale mode. Grayscale works on all three screen types to create a grayscale image.

[[/images/color_mode_grayscale.png|grayscale image]]

If you are using a color display, the `--red` or `--yellow` argument should be given to generate an image for that type of screen.

`--red`

[[/images/color_mode_red.png|An image for red screens]] 

`--yellow`

[[/images/color_mode_yellow.png|An image for yellow screens]]

The underlying code will still work if you use the wrong color mode (e.g., using `--yellow` on a red screen), but you will see unexpected results as the screen will show yellow elements in the original image as red.

### Date-Location modes

**Options:** ``topleft | topright | bottomright | bottomleft | detect | manual``

A "date box" is added to the image showing today's date. The default behavior is to place this date box in the bottom right corner (the same thing as passing the `--date-location bottomright` argument). The four standard options place the date box in one of the four corners as shown below:

`--date-location topleft`

[[/images/location_topleft.png|Datebox in the upper left]]

***

`--date-location topright`

[[/images/location_topright.png|Datebox in the upper right]]

***

`--date-location bottomright` or with no `--date-location` argument.

[[/images/location_bottomright.png|Datebox in lower right]]

***

`--date-location bottomleft`

[[/images/location_bottomleft.png|Datebox in the lower left]]

***

There are two additional modes to place the date box. The `detect` mode searches for the _first_ instance (as measured from left to right, then top to bottom) of a solid blue pixel (0, 0, 255) or (0, 0, 255, 255) in RGBA mode. It will place the date box's upper left corner on that pixel. When you are preparing images, you can place a blue pixel to decide where to place the date box. It is also important to note that this pixel may not be found if the image had to be shrunk down due to it being too large, or if the image is saved in .jpg format due to compression.

`--date-location detect`

[[/images/location_detect.png|Datebox placed where it detected the blue pixel]]

***

If you know the image coordinates for the date box but don't want to add the blue pixel, you can also simply pass the coordinates as arguments with `--date-location manual --date-coords x y`. Note that there are no commas or parentheses around the coordinates. 0, 0 is the upper left of the image, and moves to the right as X increases and moves down as Y increases. In the below image, the date box was placed at (38, 128).

`--date-location manual --date-coords 38 128`

[[/images/location_38_128.png|Datebox placed at 38, 128]]

### Letterbox-Color modes

The image provided to the display _must_ be in the correct size. Anything larger than the screen size of 640x384 will be shrunk down. If the image is too small, or not in the correct aspect ratio, a letterbox (and/or pillarbox) will be added around the image. It defaults to black, but can be set to white or the screen's color (i.e., red or yellow). Note that this argument will have _no effect_ if the image is in the correct size and aspect ratio.

`--letterbox-color black` or no argument given

[[/images/letterbox_black.png|Image has black pillarbox around the sides]]

***

`--leterbox-color white`

[[/images/letterbox_white.png|Image has no visible border]]

Although a border was added, because the background on the image is white already, it hides the fact that a border was added.

***

`--letterbox-color red`

[[/images/letterbox_red.png|Image has red pillarbox around the sides]]

## Date Box formatting options

The date box can be formatted in a few different ways before it is added to the image.

### No-Border option

By default, a black border is added around the date box for clarity, but this can be removed with `--no-border`.

Default mode. No additional arguments were given.

[[/images/color_mode_red.png]]

***

`--no-border`

[[/images/no_border.png|Image where the datebox has no border]]

***

### Margin size

By default, a 5 pixel margin placed around the text in the date box. The size can be altered with the `--margin` argument.

`--margin 0`

[[/images/margin_0.png|The datebox with no margin]]

***

`--margin 5` or with no `--margin` argument given.

[[/images/margin_5.png|The datebox with a 5 pixel margin]]

***

`--margin 20`

[[/images/margin_20.png|The datebox with a large 20 pixel margin]]

### Font options

The script only comes with one font, but additional fonts can be installed into the **/fonts/** directory. Once a new font is added to this directory, the `--font` option can be passed with the name of the font. Note that you _must_ include the font's full name _and_ file extension.

`--font Roboto-Italic.ttf` (after the font Roboto-Italic.ttf was installed into **/fonts/**)

[[/images/font_roboto.png|The datebox with the Roboto Italic font]]

## Image Preparation

The example images above were all generated specifically for this program, but full color .png and .jpg images can be put into the program as well. If a screencolor argument was given, it will attempt to isolate that color. The results are not always perfect, so for _best_ results, you can prepare your images ahead of time in a photo editor.

Higher contrast images tend to produce better results. Images with a lot of yellow may be picked up as reddish when running with the `--red` parameter. Images may also lose a lot of detail due to the low resolution (640x384) of the display, but the results still tend to be usable. However, the more complex an image is, the muddier it will look. Remember that the term _grayscale_ as used above isn't even accurate! The screen uses one or two (depending on screen mode) monocolor bitmaps to generate its images. All shades of gray are actually dithered, single color bitmaps, which can make complex images look rather muddy.

If you use an image and get a muddy result, try increasing the contrast in an image editor, or converting it to black and white ahead of time with more specific color mixing options than what this script can provide.

As an example of using full-color images, I've converted the image (used under a CC0 license) located at [https://stocksnap.io/photo/8QNYADRPNH](https://stocksnap.io/photo/8QNYADRPNH) into grayscale, red, and yellow examples:

`--image stock_photo.png`

[[images/stock_photo_grayscale.png|Stock photo converted to grayscale]]

***

`--image stock_photo.png --red`

[[images/stock_photo_red.png|Stock photo converted to red screen]]

***

`--image stock_photo.png --yellow`

[[images/stock_photo_yellow.png|Stock photo converted to yellow screen]]