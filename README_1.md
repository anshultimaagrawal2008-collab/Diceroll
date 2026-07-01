# Dice Rolling Simulator 🎲

A command-line Python program that simulates rolling a single six-sided die, complete with an ASCII-art visual of the rolled face.

## How It Works

1. Run the script.
2. A random number between 1 and 6 is generated.
3. The corresponding die face is displayed using ASCII art (dots arranged like a real die).
4. You're prompted to roll again or exit.

## Requirements

- Python 3.x
- No external dependencies (uses only the built-in `random` module)

## Usage

```bash
python Dice_Rolling_Simulator.py
```

## Example

```
[|-------|]
[|o     o|]
[|   o   |]
[|o     o|]
[|-------|]
---Press Y to play again----OR---Press Anything to Exit---y

[|-------|]
[|       |]
[|   o   |]
[|       |]
[|-------|]
---Press Y to play again----OR---Press Anything to Exit---n

---THANK YOU FOR PLAYING :)---
```

## Controls

- Press `y` to roll again
- Press any other key to exit

## Project Structure

```
Dice_Rolling_Simulator.py   # Main script
```

## Possible Improvements

- Make the "play again" check case-insensitive (currently only `"y"` works, not `"Y"`)
- Support rolling multiple dice at once
- Refactor the repetitive `if/elif` block into a dictionary of face patterns
- Add a tally of roll results across a session

## License

Add your preferred license here (e.g., MIT).
