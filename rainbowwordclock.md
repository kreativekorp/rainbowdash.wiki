A background process that drives a word clock display on the Rainbowduino.
The [rainbowd](/kreativekorp/rainbowdash/wiki/rainbowd) process must be running.

| Option      | Description                                                                                                                                                              |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `‑f` *path* | Specifies the path to the named pipe used for input to `rainbowd`. Defaults to `/tmp/rainbowduino`. Can also be specified with the environment variable `RAINBOWD_PIPE`. |
| `-l` *lang* | Specifies the language of the word clock. Defaults to English. Can also be specified with the environment variable `RAINBOWWORDCLOCK_LANGUAGE`.                          |

You will need to cover the LED matrix with a mask of the letters of the word
clock for the display to make any sense. The mask can be made easily by printing
a 60mm black square with evenly-spaced white letters on a piece of paper. Masks
are provided below in SVG format.

English
-------

![English](https://raw.githubusercontent.com/kreativekorp/rainbowdash/master/Wiki/wordclocks/wordclock-eng.png)

[Download SVG](https://raw.githubusercontent.com/kreativekorp/rainbowdash/master/Host/wordclock-eng.svg)

Specify `-l en`, `-l eng`, or `-l english`.

Mikiana
-------

![Mikiana](https://raw.githubusercontent.com/kreativekorp/rainbowdash/master/Wiki/wordclocks/wordclock-qmk.png)

[Download SVG](https://raw.githubusercontent.com/kreativekorp/rainbowdash/master/Host/wordclock-qmk.svg)

Specify `-l qmk` or `-l mikiana`