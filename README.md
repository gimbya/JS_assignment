# JS-Assignment (Fundamentals of Web Design – Assignment 4)

#Overview

This repository contains solutions to all 6 questions of Assignment 4.
All programs are written in *plain JavaScript* using only:

* `prompt()` for input
* `alert()` for output

No hardcoding is used. All solutions work for general inputs.

---

#Files Included

* `Q1.js` → Digit Gatekeeper
* `Q2.js` → Roll-Seed Lock
* `Q3.js` → Mirror Corridor
* `Q4.js` → Fare Calculator
* `Q5.js` → Skipping Numbers
* `Q6.js` → Contest Score Judge

---

#Approach & Logic

>Question 1: Digit Gatekeeper

* Loop from L to R
* Check divisibility by K
* Extract digits and:

  * ensure no digit is 0
  * calculate sum of digits
* Check if sum is prime
* Count valid numbers

**Time Complexity:** O(N × digits)

---

>Question 2: Roll-Seed Lock

* Repeat transformation 3 times:

  * even → divide by 2 + seed
  * odd → multiply by 3 − seed
* Check:

  * number is 3-digit
  * middle digit equals seed

**Time Complexity:** O(1)

---

>Question 3: Mirror Corridor

* Try values of X from 0 to 100000
* For each:

  * check if N + X is palindrome
  * check divisibility by K
* Return smallest valid X

**Time Complexity:** O(N × digits)

---

>Question 4: Fare Calculator

* Apply fare rules step-by-step:

  1. base + 7 × distance
  2. late penalty
  3. 10% addition if needed
  4. seed adjustment
  5. round up to nearest multiple of 5

**Time Complexity:** O(1)

---

>Question 5: Skipping Numbers

* Start from m = 1
* Add numbers not divisible by (seed + 2)
* Stop when sum ≥ N

**Time Complexity:** O(m)

---

>Question 6: Contest Score Judge

* Compute score = 3a + b − 2c
* Apply conditions:

  * if negative → 0
  * if total attempts > 50 → subtract 10
* Decide PASS or FAIL

**Time Complexity:** O(1)

---

#How to Run

1. Open browser
2. Open Developer Console
3. Paste code
4. Enter values when prompted

---

#Notes

* All constraints are handled
* No advanced JavaScript used
* Beginner-friendly logic

---

#Author

Gimbya Kataria
