# Moglix-Assignment
# Longest Valid Parentheses

This is the classic problem where we have to find the longest substring of "(" and ")" that is properly balanced.

I solve it using stack, where instead of storing brackets i store there indexes. Whenever bracket doesn't have any match, i reset the base index, and if it match then i calculate the length using current index and top of stack.
