# Spinning Flower ASCII Art Project

A beautiful terminal-based ASCII art animation that displays a rotating bouquet of flowers, written in Python. The ASCII hearts form a 3D spinning bouguet effect with customizable messages, colors, and interactive controls.

## Features

- **Animated ASCII Flowers**: Hearts (♥) and other characters arranged to create a spinning flower/bouquet visualization
- **Interactive Controls**:
  - `Space` - Pause/Resume rotation
  - `+ / -` - Adjust spin speed
  - `R` - Reverse rotation direction
  - `N` - Next message
  - `Q` - Quit the program
- **Customization via Environment Variables**:
  - `BOUQUET_TO="someone"` - Add recipient name above bouquet
  - `BOUQUET_FROM="your name"` - Change signature creator name
  - `BOUQUET_MESSAGE="custom text"` - Replace rotating messages with your own
  - `BOUQUET_INTRO=0` - Skip the blooming intro animation
  - `BOUQUET_FPS` / `BOUQUET_SPIN` / `BOUQUET_TILT` / `BOUQUET_CAMERA_DISTANCE` - Animation parameters

## Installation & Running

1. Ensure Python 3.x is installed on your system
2. Save the code to a file named `art_gui.py` (or any name you prefer)
3. Run with: `python art_gui.py`

## Tips for Best Experience

- Run in a terminal with a larger width/columns for more detailed ASCII graphics
- Increase terminal font size or zoom out (Ctrl + minus on most terminals) to see finer detail
- Consider using a dark terminal background for better contrast with the white/gray heart characters

## Files in This Project

- `art_gui.py` - Main Python program with ASCII art animation
- `README.txt` - This file describing the project

## Credits

Created as an artistic hyperfixation project by Red Ivan Clay (configurable via environment variable)

---

*Enjoy the spinning flowers! 🌸💖*
