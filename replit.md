# C Lists and Stacks Lab

## Overview
This is a C programming lab focused on implementing List (ArrayList) and Stack data structures. It is a student exercise template imported from GitHub.

## Project Structure
- `arraylist.h` / `arraylist.c` — ArrayList (List) implementation
- `stack.h` — Stack implementation (wraps the List)
- `exercises.c` — Student exercise file (only this file should be modified)
- `test.c` — Test suite (do not modify)
- `test.sh` — Script to compile and run tests

## Running
The workflow runs `bash test.sh`, which:
1. Compiles `test.c` with GCC
2. Runs `./a.out` to execute the test suite
3. Displays results and optionally pushes progress to GitHub

## Notes
- Only `exercises.c` should be modified (per lab instructions)
- No frontend or web server — this is a pure C console project
- GCC is available via the Nix environment
