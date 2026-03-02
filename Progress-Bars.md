Progress bars are used to indicate an on-going progress.

A simple progress bar can be created using the `/progress` slash command, and uses the syntax `[!progress value min max "label"]`

## Examples
- `[!progress 50]` A progress bar at 50%
- `[!progress 100]` A complete progress bar
- `[!progress 10 0 10]` A progress bar with the minumum value of 0 and the maximum value of 10, with the value 10, resulting in 100%.
- `[!progress -5 -10 0]` A progress bar using negative numbers.
- `[!progress 25 "{1}"]` A progress bar at 25%, with a label showing the first value
- `[!progress 75 0 100 "{1}/{3}"]` A progress bar at 75%, with a label showing the first value and the third value
- `[!progress 16 0 20 "{%}%"]` A progress bar showing the percentage.