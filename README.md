# Challenge 96: Unilever Future Leaders / Digital Innovation Challenges
**Domain 1 – AI & Data Intelligence | Week 1 (Days 1–5)**

## 1. Baseline Assessment (Day 1)
* **Assessment Completed:** Python & Logic Baseline Quiz (W3Schools)
* **Score:** 20 / 25 (80%)
* **Proof:** Uploaded as `baseline_score.png` in this repository.
* **Self-Assessment:** Comfortable with basic variables, conditions, and simple loops. Need more practice with data structures, functions, and data analysis libraries in upcoming weeks.

## 2. Environment Setup & Verification (Day 2)
* **Tools Used:** Python 3, Google Colab (Jupyter Notebook environment), and GitHub.
* **Verification:** Set up and ran executable `.ipynb` notebooks in Google Colab and organized all outputs in this public GitHub repository.

## 3. Variables, Data Types & Input/Output (Day 3)
* **Supporting Proof:** `day3_variables_io.ipynb`
* **What I Practiced:** Working with `str`, `int`, `float`, and `bool` variables, taking user input with `input()`, and formatting outputs with `print()`.
* **Challenge & Fix:** Initially ran into a `TypeError` when trying to add a number directly to `input()` output; learned that `input()` always returns a string and fixed it using `int()` and `str()` type conversions.

## 4. Conditionals & Loops Exercises (Day 4)
* **Supporting Proof:** `day4_conditionals_loops.ipynb`
* **Exercises Completed:**
  1. Checking whether a number is positive, negative, or zero (`if / elif / else`)
  2. Calculating the sum of even numbers from 1 to 50 (`for` loop)
  3. Generating a multiplication table (`while` loop)
  4. Finding the highest mark in a list without `max()` (`for` loop + conditional)
  5. Solving FizzBuzz from 1 to 15 (`for` loop + compound conditions)
* **Challenges & Fixes:**
  * Adjusted `range(1, 50)` to `range(1, 51)` after noticing `range()` excludes the stop value.
  * Fixed an infinite loop in the `while` exercise by remembering to increment `count = count + 1`.
  * Ordered the `x % 3 == 0 and x % 5 == 0` check first in FizzBuzz so multiples of 15 didn't stop at `"Fizz"`.

## 5. Week 1 Summary & Submission (Day 5)
* Consolidated all baseline quiz proofs, executed notebooks, and debugging reflections into this GitHub repository as required for Week 1.
