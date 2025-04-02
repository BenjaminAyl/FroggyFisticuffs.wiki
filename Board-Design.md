### Coordinate System

The coordinate system of the hexagonal grid is as shown
<img width="793" alt="image" src="https://github.com/user-attachments/assets/b59e56fd-de39-4012-91fc-68e607d60714" />
- It's import to keep in mind that with this coordinate system, the user should only be able to place units at the following coordinates
- (-2, 1), (-2, 2), (-1, 1), (-1, 2), (0, 1), (0, 2), (1, 1)
- The function that "flips" the board to be displayed on the opponents side simple takes the negative of all of the coordinates.

calculating angle with if statements because of weird coordinate system?
DIFFERENCE == (tq - cq, tr - cr) = (dq, dr)
- 12 different ways to point (30 degree increments)

CASES
- +dq, -dr and |dq| < |dr| -> 0 deg
- +dq, -dr and |dq| == |dr| -> 30 deg
- +dq, -dr and |dq| > |dr| -> 60
- +dq, dr == 0 -> 90 deg
- +dq, +dr -> 120 deg
- dq == 0, +dr -> 150 deg
- -dq, +dr, |dq| < |dr| -> 180 deg
- -dq, +dr, |dq| == |dr| -> 210 deg
- -dq, +dr, |dq| > |dr| -> 240 deg
- -dq, dr == 0 -> 270 deg
- -dq, -dr -> 300 deg
- dq == 0, -dr -> 330 deg



