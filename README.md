# refhub-ascii

> // terminal_identity for refhub.io

bibbi, the refhub octopus, drawn with printable ascii and a diagonal true-color gradient.

## // usage

choose the file that matches your terminal background.

```sh
# dark terminal
cat logo_ascii.txt

# light terminal
cat logo_ascii_light.txt
```

both files use the same 50-column, 24-line silhouette. allow at least 50 columns to avoid wrapping. each line resets its ansi colors so the next prompt keeps your terminal theme.

## // color_palette

| file | gradient |
|---|---|
| `logo_ascii.txt` | orchid `#CD9BCE` to lilac `#AE72BC` |
| `logo_ascii_light.txt` | deep violet `#653D82` to violet `#8C54A6` |

use a monospace font and a terminal with 24-bit ansi color support. no dependencies or build step.
