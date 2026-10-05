# Troubleshooting

### The build cannot find OpenCV headers or libraries
The project contains absolute paths from the author's machine. Update the include and library directories as described in [[Getting Started]].

### The program starts but immediately fails with a missing DLL error
Copy `opencv_world500.dll` (Release) or `opencv_world500d.dll` (Debug) next to the `.exe`, or add the OpenCV `bin` folder to your `PATH`.

### Linker error about `opencv_world500d.lib`
Use the `d` version for Debug builds and the one without `d` for Release builds. Also confirm that the build is **x64**.

### Nothing is printed or the image is not found
The program looks for `image1.jpg` in the working directory. Place the file there or change the filename in the source.

### The output wraps and looks broken
The output is 200 characters wide. Reduce the console font size, zoom out, or lower the output size.

### Colors look wrong or I see strange characters like `[38;2;...`
Your terminal does not support 24-bit ANSI colors. Use Windows Terminal, or switch to `BlackWhite` mode.

### The picture looks stretched
The output is fixed at 200 × 200, so non-square images are distorted. See [[Known Limitations and Roadmap]].

### It does not build on Linux or macOS
The renderer uses `<windows.h>`, so the project is currently Windows-only.
