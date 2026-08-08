

# js-y-combinator

A JavaScript exploration of the Y combinator and recursive currying. This repository demonstrates how to achieve recursion without explicit function self-reference, culminating in a formal implementation of the Y combinator, and applies it to build a smart currying utility.

## 📦 Contents

- `y-combinator.js`: Step-by-step derivation of a recursive factorial function. Shows the transition from traditional recursion to self-passing functions, eventually condensing into the standard Y combinator definition. Includes examples for factorial and Fibonacci sequences, along with comments explaining fixed-point theory.
- `curry.js`: A practical implementation of currying using the Y combinator. The `curry` function automatically tracks argument count, accumulating partial calls until the original function's arity is met, then executes it.

## 🚀 Usage

No package manager installation is required. This repository is designed for educational exploration and can be run directly in a Node.js environment or a browser console.

```bash
# Run the Y combinator derivation and examples
node y-combinator.js

# Run the currying implementation and test
node curry.js
```

Alternatively, open `y-combinator.js` or `curry.js` in any modern browser and inspect the console output.

## 🧠 Concepts Demonstrated

- **Fixed-Point Combinators**: How `Y` enables recursion by finding a fixed point (`f(Y(f)) = Y(f)`) without naming the function.
- **Self-Application (`g(g)`)**: The core mechanism that replaces traditional `self` or `arguments.callee` references, enabling anonymous recursion.
- **Smart Currying**: Dynamically determining when enough arguments have been provided to invoke the original function, leveraging Y for recursive argument accumulation.

## 📝 Notes

This project is primarily educational. While it faithfully implements functional programming principles in JavaScript, production code typically favors native recursion or standard currying utilities (e.g., `lodash.curry`). Use this as a reference for understanding lambda calculus, recursion schemes, and higher-order functions in JS.
