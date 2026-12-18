# Learn JavaScript (ES6+)

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Modules-E34F26?style=for-the-badge&logo=html5&logoColor=white)

A structured, hands-on code archive covering modern ECMAScript 2015 (ES6) featuresâ€”from block-scoped variables, destructuring, and arrow functions to ES6 classes, modules, symbols, iterators, and generators.

---

## Table of Contents

- [Repository Curriculum](#repository-curriculum)
- [Quick Start](#quick-start)
- [What is ES6?](#what-is-es6)
- [New Syntax & Features in ES6](#new-syntax--features-in-es6)

---

## Repository Curriculum

| # | Module | Key Concepts Covered | Files |
| :--- | :--- | :--- | :--- |
| **01** | **[New ES6 Syntax](./01-new-es6-syntax)** | `let`, `const`, default parameters, rest/spread, template & numeric literals, `for...of` | `const.js`, `default-function-parameters.js`, `for-of-and-for-in-loop.js`, `let.js`, `object-literal-syntax-extensions.js`, `octal-and-binary-literals.js`, `rest-operator.js`, `spread-operator.js`, `template-literals.js` |
| **02** | **[Destructuring](./02-destructuring)** | Array & object destructuring assignments | `destructuring-assignment.js`, `object-destructuring.js` |
| **03** | **[ES6 Modules](./03-es6-modules)** | Native `import` and `export` across JS and browser HTML | `app.html`, `app.js`, `message.js` |
| **04** | **[ES6 Classes](./04-es6-classes)** | Class declarations, constructors, and `extends` inheritance | `employee.js`, `inheritance.js` |
| **05** | **[Arrow Functions](./05-arrow-functions)** | Concise function syntax and lexical `this` binding | `arrow-functions.js` |
| **06** | **[Symbols](./06-symbols)** | Unique primitive identifiers with `Symbol()` | `symbol.js` |
| **07** | **[Iterators & Generators](./07-iterators-and-generators)** | Custom iteration protocols, `function*`, and `yield` | `generators.js`, `iterators.js`, `yield.js` |

---

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/farhan1386/learn-javascript-es6.git
   cd learn-javascript-es6
   ```

2. **Run any JavaScript file with Node.js**
   ```bash
   node 01-new-es6-syntax/let.js
   ```

3. **Run browser module examples**
   Open `index.html` or `03-es6-modules/app.html` using a local dev server (such as the VS Code **Live Server** extension) so ES module imports load without CORS restrictions.

---

## What is ES6?

ECMAScript 2015 (or **ES2015**) is a major update to the JavaScript programming language and the first significant revision since ES5 was standardized in 2009. Because it was the 6th edition of the ECMAScript standard, ES2015 is widely referred to as **ES6**.

---

## New Syntax & Features in ES6

* **`let`** â€“ Declare block-scoped variables that can be reassigned.
* **`let` vs. `var`** â€“ Understand block scoping versus function scoping and hoisting behavior.
* **`const`** â€“ Define read-only block-scoped constants.
* **Default function parameters** â€“ Set fallback default values for function parameters.
* **Rest parameter (`...args`)** â€“ Collect an indefinite number of arguments into an array.
* **Spread operator (`...`)** â€“ Expand arrays or objects into individual elements or properties.
* **Object literal syntax extensions** â€“ Use shorthand properties, computed property names, and concise method definitions.
* **`for...of` loop** â€“ Iterate directly over values of iterable objects (arrays, strings, maps, sets).
* **Octal and binary literals** â€“ Represent binary (`0b`) and octal (`0o`) numbers cleanly.
* **Template literals** â€“ Embed variables and multi-line strings using backticks (`` ` ``) and `${expression}` interpolation.

---

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).