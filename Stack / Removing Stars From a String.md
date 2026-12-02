import java.util.Stack;

class Solution {
    public String removeStars(String s) {
        Stack<Character> stack = new Stack<>();

        // Iterate through the string from left to right.
        for (int i = 0; i < s.length(); i++) {

            // Push regular characters onto the stack.
            if (s.charAt(i) != '*') {
                stack.push(s.charAt(i));
            } else {
                // Remove the closest remaining character to the left.
                stack.pop();
            }
        }

        // Build a string from the remaining characters.
        StringBuilder sb = new StringBuilder();

        // Traverse the stack from bottom to top.
        for (char c : stack) {
            sb.append(c);
        }

        // Convert StringBuilder into a String and return it.
        return sb.toString();
    }
}

## Complexity

**Time Complexity: O(n)**

- Iterating through the input string — O(n)
- Iterating through the remaining characters in the stack — O(n)
- Total: O(n + n) = O(n)

**Space Complexity: O(n)**

- `Stack<Character>` — O(n)
- `StringBuilder` — O(n)
- Total: O(n + n) = O(n)

Both the Stack and StringBuilder can store up to n characters in the worst case, where n is the length of the input string.