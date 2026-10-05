# Known Limitations and Roadmap

## Known limitations

- Output size is fixed at 200 × 200, which stretches images that are not square. Characters are also taller than they are wide.
- The input filename and settings are hard-coded. There is no command-line interface yet.
- Windows-only.

## Roadmap ideas

- [ ] Command-line arguments for input file, size, symbol set and color mode
- [ ] Preserve aspect ratio when resizing, with a correction for character height
- [ ] Cross-platform build (CMake)
- [ ] Export colored output to HTML or an image

Have an idea? Open an issue: https://github.com/TymurShashok/Image2ASCII/issues
