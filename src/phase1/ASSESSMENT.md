# Kotlin Fundamentals Assessment
**Intern:** Setemi  
**Mentor:** Fredrick  
**Purpose:** Gauge current Kotlin knowledge before proceeding with the training plan

---

## Instructions
- Complete all exercises in IntelliJ IDEA
- Each exercise should be a separate `.kt` file inside `src/phase1/assessment/`
- Name your files `Exercise1.kt`, `Exercise2.kt`, etc.
- Do not use Google or any AI tool — the point is to see where you currently are, not where the internet is
- When done, commit and push:
  ```bash
  git add .
  git commit -m "assessment: submit phase 1 exercises"
  git push
  ```

---

## Exercise 1 — Odd or Even *(Warm-up)*

Write a program that asks the user to enter a number and prints whether it is **odd** or **even**.

**Expected output (example):**
```
Enter a number: 7
7 is odd
```

---

## Exercise 2 — Grade Calculator *(Conditionals)*

Write a function called `getGrade` that takes a score (Int) and returns a grade (String) based on the following:

| Score | Grade |
|-------|-------|
| 70 and above | A |
| 60 – 69 | B |
| 50 – 59 | C |
| 45 – 49 | D |
| Below 45 | F |

Call the function from `main` with at least 3 different scores and print the results.

**Expected output (example):**
```
Score 85 -> Grade: A
Score 52 -> Grade: C
Score 40 -> Grade: F
```

---

## Exercise 3 — FizzBuzz with a Twist *(Loops)*

Print the numbers from 1 to 50. But:
- If the number is divisible by 3, print `Fizz` instead
- If the number is divisible by 5, print `Buzz` instead
- If divisible by both 3 and 5, print `FizzBuzz`
- If the number contains the digit `3` (e.g. 13, 23, 33), print `Lucky` instead — this takes priority over everything else

**Expected output (first few lines):**
```
1
2
Lucky
4
Buzz
Fizz
7
...
```

> Hint: Think carefully about the order of your conditions.

---

## Exercise 4 — String Inspector *(String Manipulation + Functions)*

Write a function called `inspectString` that takes a sentence (String) and prints the following about it:

1. The total number of characters (including spaces)
2. The number of words
3. The sentence reversed
4. Whether the sentence is a palindrome (reads the same forwards and backwards, ignoring spaces and casing)

**Example input:** `"racecar"`  
**Expected output:**
```
Characters: 7
Words: 1
Reversed: racecar
Palindrome: true
```

**Example input:** `"Never odd or even"`  
**Expected output:**
```
Characters: 17
Words: 4
Reversed: neve ro ddo reveN
Palindrome: true
```

---

## Exercise 5 — The Suspicious Calculator *(Functions + Edge Cases)*

Write a function called `calculate` that takes two numbers (Double) and an operator (String: `"+"`, `"-"`, `"*"`, `"/"`) and returns the result.

Requirements:
- Handle division by zero — do not let the program crash. Return `null` and print a friendly error message instead.
- If an unrecognised operator is passed, print an error and return `null`
- The function return type must reflect that the result may not always exist

Call the function from `main` with at least 5 cases, including one division by zero and one invalid operator.

**Expected output (example):**
```
10.0 + 5.0 = 15.0
10.0 / 0.0 -> Error: Cannot divide by zero
10.0 % 5.0 -> Error: Unrecognised operator '%'
```

---

## Exercise 6 — Bonus: Number Pattern *(Loops + Logic)*

> This is optional but encouraged. It has no hints.

Print the following pattern for `n = 5`:

```
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
1 2 3 4
1 2 3
1 2
1
```

Your solution must work for any value of `n`, not just 5.
