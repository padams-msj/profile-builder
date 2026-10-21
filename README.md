# Profile Builder

Copy this code to your computer and open it in VS Code.

It contains a partially built profile builder. Improve it!

## Tasks

1. Complete the `checkIfComplete()` function so the page displays a message when all questions have been answered.
2. Add more questions to the builder, and update the `profile` object and `questionCount` to match.
3. Improve the HTML and add CSS in `style.css`.
4. Make it a chatty profile builder! Add some feedback to the answers. For example:
    - If the user's age is above 30, display "wow ur old."
    - If the favorite color is `"red"`, display "red is the best color!"
    - Or figure out a way to compliment whatever color is entered.

## Prompts always return strings!

If you want to do something with the age the user enters, convert it to a number first with `Number()`:

```js
const age = Number(prompt('What is your age?'));
```
