# Configuration

Settings are currently changed **in the source code** and require a rebuild. There is no command-line interface yet.

| Setting | Where | Default | Options |
|---|---|---|---|
| Input image | `Image2ASCII.cpp` | `image1.jpg` | any OpenCV-readable file |
| Symbol set | `ASCIIConverter.h` | `mediumSymb` | `smallSymb`, `mediumSymb`, `largeSymb` |
| Color mode | `Renderer.h` | `RGB` | `BlackWhite`, `RGB` |
| Output size | `Renderer.cpp` | 200 × 200 | change `new_width` / `new_height` |

> The README lists the entry file as `ASCII_ART_.cpp`. If the setting is not where you expect, search the project for the image filename.

## Choosing settings

- **Maximum detail:** `largeSymb` + `RGB`
- **Clean, retro look:** `smallSymb` + `BlackWhite`
- **Fit a small console:** lower `new_width` / `new_height` (for example 100 × 100)
- **Plain text for sharing:** use `image.txt`, it never contains color codes
