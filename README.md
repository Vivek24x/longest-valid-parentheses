# Longest Valid Parentheses

A Python solution to find the length of the longest valid (well-formed) parentheses substring using a Stack data structure.

## Problem Statement

Given a string containing only '(' and ')', find the length of the longest valid parentheses substring.

## Approach: Stack

- Initialize a stack with -1 as the base index.
- Push the index whenever an opening parenthesis '(' is encountered.
- Pop the stack whenever a closing parenthesis ')' is encountered.
- If the stack becomes empty, push the current index as the new base.
- Otherwise, calculate the valid substring length and update the maximum.

## Examples

| Input | Output |
|---|---:|
| "(()" | 2 |
| ")()())" | 4 |
| "" | 0 |

## Complexity Analysis

- Time Complexity: O(n)
- Space Complexity: O(n)

## Technologies Used

- Python 3
- Stack
- Data Structures and Algorithms

## How to Run

```bash
python3 longest_valid_parentheses.py
```

## Expected Output

```text
2
4
0
```
