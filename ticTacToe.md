# Tic-Tac-Toe
A two-player game in which each player, `X` or `O`, tries to get three in a row on a 3×3 grid.

## Setup
Draw a grid that is 3 squares by 3 squares:

```
   |   |
---+---+---
   |   |
---+---+---
   |   |
```

## Gameplay
1. Toss a coin to decide who goes first.
2. The winner of the coin toss draws their letter in any square.
3. The other player draws their letter in any open square.
4. Continue taking turns until the game ends in one of two ways:
   - **Win:** A player has three letters in a row (horizontal, vertical, or diagonal).
   - **Draw:** All nine squares are filled and neither player has three in a row.

In the next round, the winner goes first. After a draw, toss the coin again.

This is a winning game for `X`, with three in a diagonal row:

```
 X | O |
---+---+---
 O | X |
---+---+---
   |   | X
```

## Strategy
- **Take the center if you can.** It's part of four possible lines: one horizontal, one vertical, and two diagonal.
- **Choose corners next.** Each corner is part of three lines, while each side square is part of only two.
- **Block your opponent.** If they have two letters in a row and the third square is open, draw your letter there.
- **Play for a draw when you go second.** A draw leads to a new coin toss, which gives you a chance to go first.

Going first is an advantage, but if neither player makes a mistake, the game ends in a draw.
