A background process that drives a constantly-changing display of random colors
on the Rainbowduino. The [rainbowd](/kreativekorp/rainbowdash/wiki/rainbowd)
process must be running.

| Option      | Description                                                                                                                                                              |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `‑f` *path* | Specifies the path to the named pipe used for input to `rainbowd`. Defaults to `/tmp/rainbowduino`. Can also be specified with the environment variable `RAINBOWD_PIPE`. |
