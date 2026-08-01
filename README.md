# JavaScript Interview Notes

![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000)
![Interview](https://img.shields.io/badge/Interview-Questions-blue?style=for-the-badge)
![Beginner Friendly](https://img.shields.io/badge/Beginner-Friendly-success?style=for-the-badge)
![Open Source](https://img.shields.io/badge/Open%20Source-Welcome-brightgreen?style=for-the-badge)

A curated collection of JavaScript interview notes designed to help you understand **how JavaScript works**, not just memorize interview answers.

Every topic focuses on reasoning through code, predicting outcomes, verifying results, and understanding the concepts behind JavaScript's behavior.

---

## Repository Overview

This repository is a structured learning resource for developers preparing for JavaScript interviews or strengthening their core JavaScript fundamentals.

Instead of collecting random interview questions, the repository explains **why** JavaScript behaves the way it does.

Every question encourages you to:

1. Read the code
2. Predict the output
3. Run the code
4. Compare the result
5. Understand the explanation

The goal is to build intuition rather than memorization.

---

# Topics Covered

### Core JavaScript

- Execution Context
- Call Stack
- Scope
- `var`
- `let`
- `const`
- Hoisting
- Temporal Dead Zone (TDZ)
- Closures
- JavaScript Interview Questions

### Browser Environment

- DOM
- BOM
- Event Handling
- Event Bubbling
- Event Capturing
- Event Delegation
- Local Storage
- Session Storage
- Browser Interview Questions

### Asynchronous JavaScript

- Callbacks
- Promises
- Async / Await
- Event Loop
- Microtasks vs Macrotasks
- Fetch API
- Async Error Handling
- Async JavaScript Interview Questions

---

# Repository Structure

```text
JS_Interview_Notes/
│
├── Core-JavaScript/
│   ├── Execution-Context.md
│   ├── Call-Stack.md
│   ├── Scope.md
│   ├── Var-Let-Const.md
│   ├── Hoisting.md
│   ├── TDZ.md
│   ├── Closures.md
│   └── Interview-Questions.md
│
├── Browser/
│   ├── DOM.md
│   ├── BOM.md
│   ├── Event-Handling.md
│   ├── Event-Bubbling-vs-Capturing.md
│   ├── Event-Delegation.md
│   ├── Local-Storage.md
│   ├── Session-Storage.md
│   └── Interview-Questions.md
│
├── Async-JavaScript/
│   ├── Callbacks.md
│   ├── Promises.md
│   ├── Async-Await.md
│   ├── Event-Loop.md
│   ├── Microtask-vs-Macrotask.md
│   ├── Fetch-API.md
│   ├── Error-Handling.md
│   └── Interview-Questions.md
│
├── LICENSE
└── README.md
```

---

# Learning Method

Every interview question follows the same learning pattern.

### Question

A JavaScript code snippet that tests your understanding.

### Prediction

Before running the code, predict the output yourself.

### Actual Output

Run the code and compare your prediction with the real result.

### Explanation

Understand the JavaScript concept responsible for the output.

This approach develops problem-solving skills, improves debugging ability, and helps you explain JavaScript behavior confidently during interviews.

---

# Why This Repository?

- Learn concepts instead of memorizing answers.
- Understand the reasoning behind JavaScript behavior.
- Practice real interview-style questions.
- Improve debugging and code-reading skills.
- Build confidence for technical interviews.
- Well-structured notes for quick revision.
- Beginner-friendly while still useful for experienced developers.

---

# Who Should Use This?

This repository is suitable for:

- JavaScript Beginners
- Students
- Frontend Developers
- Interview Candidates
- Self-Learners
- Anyone revising JavaScript fundamentals

---

# Sample Preview

## Question

```javascript
console.log(a);

var a = 10;
```

### Prediction

Try predicting the output before executing the code.

### Actual Output

```text
undefined
```

### Explanation

Variable declarations created with `var` are hoisted to the top of their scope and initialized with `undefined`.

The code is interpreted similarly to:

```javascript
var a;

console.log(a);

a = 10;
```

This is why the program prints `undefined` instead of throwing an error.

---

# Recommended Learning Order

1. Execution Context
2. Call Stack
3. Scope
4. `var`, `let`, and `const`
5. Hoisting
6. Temporal Dead Zone (TDZ)
7. Closures
8. DOM
9. BOM
10. Event Handling
11. Event Bubbling & Capturing
12. Event Delegation
13. Local Storage
14. Session Storage
15. Callbacks
16. Promises
17. Async / Await
18. Event Loop
19. Microtasks vs Macrotasks
20. Fetch API
21. Async Error Handling
22. Solve Interview Questions

---

# Interview Tips

- Predict the output before executing the code.
- Explain *why* the output occurs instead of only stating it.
- Draw execution contexts and call stacks on paper.
- Understand the JavaScript engine rather than relying on memory.
- Practice writing explanations in your own words.
- Revisit difficult questions after a few days to reinforce understanding.

---

# Contributing

Contributions are welcome.

If you'd like to improve explanations, fix mistakes, add interview questions, or enhance documentation, feel free to open an issue or submit a pull request.

---

# License

This project is licensed under the **MIT License**.

---

# Star This Repository

If you find this repository helpful, consider giving it a ⭐.

It helps others discover the project and motivates future improvements.
