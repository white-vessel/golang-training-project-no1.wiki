a function that manages a small inventory of books. The function should:

1. Accept a slice of book titles (strings) as input.
2. Use a map to count how many times each book title appears in the slice.
3. Use a `defer` statement to print a message once the counting process is complete.
4. Return the map containing the count of each book title.

### Requirements

- The function should be named `CountBooks`.
- The function should take one parameter: `books []string`.
- The function should return a `map[string]int` where the keys are book titles and the values are the number of times each title appears in the input slice.
- Use `defer` to print the message `"Counting complete!"` after the map has been populated.
