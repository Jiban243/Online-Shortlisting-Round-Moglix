# Online Shortlisting Round - Moglix

## Problem
Given a string containing only '(' and ')', return the length of the longest valid (well-formed) parentheses substring.

## Language
C++

## Approach
Used a stack to keep track of indices of unmatched parentheses. A sentinel value (-1) is initially pushed to handle edge cases. For every valid matching pair, the length of the current valid substring is computed and the maximum is updated.

## Time Complexity
O(n)

## Space Complexity
O(n)
