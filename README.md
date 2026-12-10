# Tic-Tac-Toe

A simple two-player Tic-Tac-Toe game that runs in the console. Player X and Player O take turns choosing a position on a 3 x 3 board.

The game ends when a player completes a row, column, or diagonal, or when every board position has been filled.

![Java](https://img.shields.io/badge/Java-25-orange)
![Application](https://img.shields.io/badge/Type-Console%20Application-blue)

## Table of Contents

- [How the Game Works](#how-the-game-works)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Move Format](#move-format)
- [Example Gameplay](#example-gameplay)
- [Project Structure](#project-structure)
- [How the Code Works](#how-the-code-works)
- [Current Limitations](#current-limitations)

## How the Game Works

1. Player X starts the game.
2. Players enter one move at a time.
3. The program alternates between X and O after each move.
4. The game checks for a win after every move.
5. When no positions remain and nobody has won, the result is a tie.

Winning combinations include:

- Three identical marks in a row
- Three identical marks in a column
- Three identical marks on either diagonal

## Requirements

- JDK 25
- Eclipse IDE or another Java IDE
- A terminal or IDE console that accepts keyboard input

This project is configured as an Eclipse Java project and targets Java SE 25.

## Getting Started

### Run in Eclipse

1. In Eclipse, select **File > Open Projects from File System**.
2. Select the project folder.
3. Open `src/com/tic_toc_toe/TicTacToe.java`.
4. Right-click inside the editor.
5. Select **Run As > Java Application**.

### Run from the Terminal

Open a terminal in the project root and run:

```powershell
javac -d bin src\module-info.java src\com\tic_toc_toe\TicTacToe.java
java --module-path bin -m TicTocToe/com.tic_toc_toe.TicTacToe
```

The first command compiles the source files. The second command starts the game.

## Move Format

The board uses zero-based row and column numbers:

```text
        Column 0  Column 1  Column 2
Row 0       [ ]       [ ]       [ ]
Row 1       [ ]       [ ]       [ ]
Row 2       [ ]       [ ]       [ ]
```

Enter a move as two numbers separated by a space:

```text
row column
```

For example:

```text
1 1
```

The example `1 1` selects the center position.

> Moves must use valid row and column numbers from `0` to `2`. The current implementation does not yet validate occupied or out-of-range positions.

## Example Gameplay

```text
     |     |   
-+-+-+-+-+-+-+-+
     |     |   
-+-+-+-+-+-+-+-+
     |     |   
Player X, enter your move (row, col):
1 1

     |     |   
-+-+-+-+-+-+-+-+
     |  X  |   
-+-+-+-+-+-+-+-+
     |     |   
Player O, enter your move (row, col):
0 0

  O  |     |   
-+-+-+-+-+-+-+-+
     |  X  |   
-+-+-+-+-+-+-+-+
     |     |   
Player X, enter your move (row, col):
```

## Project Structure

```text
TicTocToe/
├── src/
│   ├── module-info.java
│   └── com/
│       └── tic_toc_toe/
│           └── TicTacToe.java   # Main game implementation
├── bin/
│   ├── module-info.class
│   └── com/
│       └── tic_toc_toe/
│           └── TicTacToe.class # Compiled Java output
├── .classpath                   # Eclipse dependencies and source settings
├── .project                     # Eclipse project configuration
└── README.md                    # Project documentation
```

## How the Code Works

The complete game logic is in [TicTacToe.java](src/com/tic_toc_toe/TicTacToe.java).

| Method | Purpose |
| --- | --- |
| `main` | Initializes the board and controls the game loop |
| `printGrid` | Displays the current board in the console |
| `isGameOver` | Checks for a win or a full board |
| `hasWinner` | Checks all possible winning combinations |
| `isRowWin` | Checks a specific row |
| `isColWin` | Checks a specific column |
| `isDiag1Win` | Checks the top-left to bottom-right diagonal |
| `isDiag2Win` | Checks the top-right to bottom-left diagonal |
| `isFull` | Checks whether all board positions are occupied |

The board is stored as a `char[][]` array. Empty positions contain a space character, while player moves place `X` or `O`.

## Current Limitations

- The game supports two people playing at the same console.
- It does not include a computer opponent.
- It does not validate moves before updating the board.
- It does not ask to start a new game after one finishes.
