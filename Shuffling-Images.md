# Shuffling images for a random image each day

Let's say that you want this program to run automatically in the morning every day, but you don't want to have to supply the name of an image manually. This is where the `--image shuffle` argument comes in.

Instead of supplying the name of a .png or .jpg file, you can supply the word `shuffle` in its place. The shuffling routine works in the following method:

1. It checks to see if `shuffle.txt` exists. If not, it creates it.
2. It checks to see if `shuffle.txt` is empty. If it is empty, it adds the name of any file with the name format [name].[jpg or png] to `shuffle.txt` in a randomized order.
3. It takes the first line of `shuffle.txt` and passes that as the name of the image to load from the `images/` directory.
4. It removes the first line and saves the rest of the list back to `shuffle.txt`.

It will pass all other arguments as normal, so both the following are valid:

`python3 dailycal.py --image shuffle`

`python3 dailycal.py --image shuffle --red --date-location detect --no-border`

### Additional considerations

Images that are in subdirectories will _not_ be added to `shuffle.txt`. If you want it to include an image, make sure that it is in the root of `images/`.

There is no way to set per-image settings in the shuffle routine, e.g., you cannot use `--date-location topright` for one image when it comes up in the shuffled list but use `--date-location bottomright` for a different image.

After adding or removing images from the `images/` directory, you may want to delete `shuffle.txt`. Images that have been added will not be included in the list until the list has been totally cleared out and a new one is generated. Worse yet, _removed_ images will not be found by the program and cause errors, and will result in nothing displayed on the screen. However, by deleting the `shuffle.txt` file, it will force the program to create a new list.