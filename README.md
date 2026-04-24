# Triangle Checker in Python

This project is a simple Python program that checks if 3 side lengths can make a triangle.
It is written for beginners and explained in clear, easy language.

## What This Program Does

The script in [Triangles.py](Triangles.py) asks the user to enter 3 numbers:

1. First side length
2. Second side length
3. Third side length

Then it checks triangle rules and prints one result:

- Yes, it can be a triangle.
- No, it cannot be a triangle.

## Triangle Rule Used

Three sides can make a triangle only if all of these are true:

- a + b > c
- b + c > a
- c + a > b

If any one of these is false, the sides cannot make a triangle.

## Function in the Script

### is_a_triangle(a, b, c)

This function returns:

- `True` if the 3 sides can make a triangle
- `False` if they cannot

## How to Run

Open a terminal in this folder and run:

```bash
python Triangles.py
```

## Example Run

Example input:

- 3
- 4
- 5

Expected output:

Yes, it can be a triangle.

## Notes

- Use positive numbers for side lengths.
- You can enter decimal numbers too, like `2.5`.

## Learning Goal

This project helps you practice:

- writing Python functions
- using user input
- using logical conditions
- understanding basic geometry rules
