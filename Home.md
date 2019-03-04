# Raspberry Pi Daily Calendar 

The majority of this wiki covers the optional parameters, which are covered below. You can also read more about [randomizing images](https://github.com/ben-etc/rpi-dailycal/wiki/Shuffling-Images) and best practices for [preparing your images](https://github.com/ben-etc/rpi-dailycal/wiki/Preparing-Images) on their own pages.

## Advanced Usage and Examples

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

### Holiday-File

A text file containing a list of holidays can be supplied. This will add a line below the date in the date box listing the holiday. The text file should be supplied with `--holiday-file name_of_file.txt`. One text file is supplied with the program under the name `example-holidays.txt`, which is a list of 2019 US holidays. For more information on making your own holidays file, please see [Holiday Files](https://github.com/ben-etc/rpi-dailycal/wiki/Holiday-Files).

### Language

New in version 1.3+, multiple language support has been added. Languages are stored in additional .py files in the `localization/` folder and is currently shipped with English, Spanish, French, and German. These can be used by adding the `--language` argument and the two-letter country code, e.g. `--language fr`. See [Additional Languages](https://github.com/ben-etc/rpi-dailycal/wiki/Additional-Languages) for more information. The default language is English. Additionally, if you attempt to pass an argument for a language that is not installed, the script is hard-coded with English names and will run with English as a fallback.