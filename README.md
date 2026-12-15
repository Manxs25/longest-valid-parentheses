
# Longest Valid Parentheses

## Problem Statement
Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

## Approach
This problem is solved using a Stack.

- Initialize a stack and push -1 as the base index.
- Traverse the string character by character.
- If the character is '(', push its index onto the stack.
- If the character is ')', pop the top element.
- If the stack becomes empty, push the current index as the new base index.
- Otherwise, calculate the length of the valid substring using the current index and the top element of the stack.
- Keep updating the maximum length.

## Complexity Analysis
- Time Complexity: O(n), as the string is traversed once.
- Space Complexity: O(n), as the stack may store indices of the characters.

## Examples

**Example 1**
Input: `(()`
Output: `2`

**Example 2**
Input: `)()())`
Output: `4`

**Example 3**
Input: ``
Output: `0`

## Technology Used
- Language: C++
- Data Structure: Stack

## Files
- `main.cpp` - Contains the complete C++ implementation.
- `README.md` - Problem description, approach, and complexity analysis.

