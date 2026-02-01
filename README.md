# Laser Grid Game

A simple browser-based laser elimination game implemented as a single HTML file.

## Game Rules

- The game starts with a 10×10 grid.
- Rounds alternate between selecting a **column** and a **row**.
- Each round has exactly one **killer row or column**.
- If the player selects the killer row/column, the game ends.
- If the player survives the round, the selected row or column is removed.
- The grid shrinks after every successful round.
- The game ends when:
  - the player hits a killer row/column,
  - the player chooses to stop, or
  - the grid shrinks to 1×1.

## How to Play

1. Open `index.html` in a web browser.
2. Follow the on-screen instructions to select rows or columns.
3. Try to survive as many rounds as possible.

## Implementation

- Single-file HTML game
- No external libraries
- Uses JavaScript for game logic and rendering

## License

This project is provided for demonstration and educational purposes.
