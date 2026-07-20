# Longest Valid Parentheses (C++)

## Problem Statement

Given a string containing only the characters `'('` and `')'`, determine the length of the longest valid (well-formed) parentheses substring.

### Examples

**Example 1**

Input:
```
s = "(()"
```

Output:
```
2
```

Explanation:
The longest valid substring is `"()"`.

---

**Example 2**

Input:
```
s = ")()())"
```

Output:
```
4
```

Explanation:
The longest valid substring is `"()()"`.

---

**Example 3**

Input:
```
s = ""
```

Output:
```
0
```

---

## Approach

This solution uses a **Stack** to efficiently keep track of indices while traversing the string.

Instead of storing parentheses characters, we store their **indices**. This allows us to calculate the length of every valid substring in constant time.

A sentinel value **-1** is initially pushed into the stack. It acts as the base index for the first valid substring and helps correctly calculate lengths even when the valid substring starts from index 0.

---

## Algorithm

1. Create an empty stack and push **-1**.
2. Traverse the string from left to right.
3. If the current character is `'('`, push its index onto the stack.
4. If the current character is `')'`:
   - Pop the top element.
   - If the stack becomes empty, push the current index as the new base.
   - Otherwise, calculate the current valid substring length as:

   ```
   currentLength = currentIndex - stack.top()
   ```

   Update the maximum length if necessary.
5. Return the maximum length after completing the traversal.

---

## Why This Solution?

Several approaches exist for this problem:

- Brute Force (O(n³))
- Dynamic Programming (O(n))
- Two-Pass Traversal (O(n))
- Stack-Based Approach (O(n))

The **Stack-Based Approach** was chosen because:

- It is easy to understand and implement.
- It processes the string in a single traversal.
- It efficiently handles nested and consecutive valid parentheses.
- It naturally tracks unmatched parentheses using indices.

This makes it one of the most popular and interview-friendly solutions.

---

## Time Complexity

- **Time Complexity:** **O(n)**

Each character is pushed onto the stack at most once and popped at most once.

---

## Space Complexity

- **Space Complexity:** **O(n)**

In the worst case (all opening parentheses), every index is stored in the stack.

---

## Explanation of `main()` Function

```cpp
int main() {
    string s;
    cin >> s;

    cout << longestValidParentheses(s) << endl;

    return 0;
}
```

### Steps

- Read the input string from the user.
- Call the `longestValidParentheses()` function.
- Print the returned maximum valid parentheses length.
- Return `0` to indicate successful program execution.

---

## Sample Input

```
)()())
```

## Sample Output

```
4
```

---

## Conclusion

This implementation provides an efficient and optimal solution for finding the longest valid parentheses substring.

- ✔ Single-pass traversal
- ✔ Optimal O(n) time complexity
- ✔ Widely accepted interview approach
- ✔ Handles all edge cases correctly
