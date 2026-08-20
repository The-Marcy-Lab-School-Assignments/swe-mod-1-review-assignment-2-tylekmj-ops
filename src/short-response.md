# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

Read the following code:

```js
const playlist1 = { name: "My Favorites", songCount: 10 };
const playlist2 = playlist1;
playlist2.songCount = 15;
console.log(playlist1.songCount);
```

Part A: What will be logged to the console? Why?

Part B: How would you modify the code so that reassigning `playlist2.songCount` does NOT affect `playlist1`.songCount? Write the corrected code below your response (we've provided the broken code again for you to fix).

### Response 1

Part A: `15` gets logged. Objects are assigned by reference in JavaScript, so `playlist2 = playlist1` doesn't create a new object, it just points `playlist2` to the exact same object in memory that `playlist1` points to. Changing `playlist2.songCount` is really just changing that one shared object, so `playlist1` sees the update too.

Part B: You'd need to create a new object instead of copying the reference, using something like the spread operator.

**Corrected Code:**

```js
// fix this!
const playlist1 = { name: "My Favorites", songCount: 10 };
const playlist2 = { ...playlist1 };
playlist2.songCount = 15;
console.log(playlist1.songCount);
```

---

## Prompt 2

```js
const students = [
  { name: "Maya", grade: 92, passed: true },
  { name: "Jamal", grade: 78, passed: true },
  { name: "Destiny", grade: 88, passed: true },
  { name: "Marcus", grade: 95, passed: true }
];
```

For each task below, identify which array method (forEach, filter, map, find, or reduce) you would use.

1. You need to get an array containing only students who scored above 85.
2. You need to find the student named "Destiny" and update their grade to 90.
3. You need to calculate the average grade of all students.
4. You need to create an array of strings in the format: "Maya: 92"

### Response 2

1. `filter`
2. `find`
3. `reduce`
4. `map`

---

## Prompt 3

We should expect that the code below prints the array `[ 'A', 'B', 'C', 'D' ]` but an error is thrown when the third line of code is executed.

Explain why this error occurs, how to fix it, and provide a suggestion for how to avoid this error in the future.

```js
const letters = ['a', 'b', 'c', 'd'];
const capitalize = (str) => str.toUpperCase();

const upperCaseLetters = letters.map(capitalize());
// Uncaught TypeError: Cannot read properties of undefined (reading 'toUpperCase')

console.log(upperCaseLetters);
```

### Response 3

The error happens because `letters.map(capitalize())` immediately calls `capitalize()` with no arguments and passes its return value into `.map()`, instead of passing the `capitalize` function itself for `.map()` to call on each element. Since `capitalize()` runs with no argument, `str` is `undefined` inside it, so `str.toUpperCase()` throws. The fix is to pass the function reference without calling it:

```js
const upperCaseLetters = letters.map(capitalize);
```

To avoid this in the future, remember that array methods like `.map()` expect a function to call for you, not the result of calling a function yourself, so you should only add `()` after a callback name if you're intentionally invoking it before passing it in.


---

## Prompt 4

Given this code:

```js
const orders = [
  { id: 1, total: 45 },
  { id: 2, total: 23 },
  { id: 3, total: 67 }
];

const grandTotal = orders.reduce((sum, order) => {
  return sum + order.total;
}, 0);
```

- Part A: What will `grandTotal` equal after this code runs?
- Part B: Explain what the `0` at the end of the reduce method does. Why is it important?
- Part C: Walk through what happens in the FIRST iteration of reduce:
    - What is the value of sum?
    - What is the value of order?
    - What gets returned?

### Response 4

Part A: `grandTotal` will equal `135`.

Part B: The `0` is the initial value for `sum` on the very first iteration. It's important because without it, `reduce` would default to using the first element of the array as the starting value instead, which works fine when you're summing numbers directly but breaks here since the first element is an object, not a number, so `sum` would start out as `{ id: 1, total: 45 }` instead of `0`.

Part C: In the first iteration, `sum` is `0` (the initial value), `order` is `{ id: 1, total: 45 }` (the first element), and the callback returns `0 + 45`, which is `45`, becoming the `sum` for the next iteration.