# Image2ASCII Wiki

**Image2ASCII** is a small C++ console application that converts an image into ASCII art. Each pixel is mapped to a character based on its brightness. The result is printed to the console (optionally in full 24-bit color) and saved to a text file.

## Pages

- [[Getting Started]] – requirements, installation, first run
- [[How It Works]] – the conversion pipeline step by step
- [[Architecture]] – source files and classes
- [[Configuration]] – character sets, color modes, output size
- [[Troubleshooting]] – common build and display problems
- [[Known Limitations and Roadmap]] – what is missing and what is planned
- [[Contributing]] – how to help

## Quick facts

| | |
|---|---|
| Language | C++ |
| Image library | OpenCV |
| Platform | Windows (uses `<windows.h>`) |
| Color modes | Black & white, true-color (RGB, ANSI) |
| Default output | 200 × 200 characters, saved to `image.txt` |
| License | MIT |

## Links

- Repository: https://github.com/TymurShashok/Image2ASCII
- Issues: https://github.com/TymurShashok/Image2ASCII/issues
- Author: [Tymur Shashok](https://github.com/TymurShashok)
