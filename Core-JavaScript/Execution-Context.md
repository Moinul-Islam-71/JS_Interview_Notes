# Execution Context

Execution Context is one of the most important concepts in JavaScript. If you understand how Execution Context works, many other JavaScript concepts—such as hoisting, scope, closures, the call stack, and even asynchronous programming—become much easier to understand.

When people say *"JavaScript executes code line by line,"* that statement is only partially true. Before JavaScript executes a single line of code, it first prepares an environment where the code can run. That environment is called the **Execution Context**.

Think of it as JavaScript setting up a workspace before starting its work.

Understanding Execution Context is essential not only for interviews but also for debugging real-world applications.

---

# Why This Topic Matters

Execution Context is the foundation of how JavaScript runs code. Many confusing behaviors in JavaScript are actually easy to explain once you understand what happens inside an execution context.

Without this knowledge, topics like hoisting, scope, closures, recursion, and asynchronous JavaScript often feel like "JavaScript magic."

### Interview Importance

Execution Context is one of the most frequently asked JavaScript interview topics.

Interviewers often combine it with questions about:

- Hoisting
- Scope
- Call Stack
- Closures
- `this`
- Function Invocation
- Memory Allocation
- Variable Initialization

A solid understanding allows you to explain *why* JavaScript behaves the way it does instead of memorizing outputs.

### Real-World Importance

Every JavaScript application relies on execution contexts.

Examples include:

- Running React components
- Executing event handlers
- Calling API functions
- Processing user input
- Handling recursive functions
- Executing asynchronous callbacks

Whenever JavaScript executes code, an execution context is involved.

---

# Prerequisites

Before learning Execution Context, you should already know:

- Variables (`var`, `let`, `const`)
- Functions
- Basic Scope
- Objects
- Basic JavaScript syntax

Knowing these topics will make it much easier to understand what JavaScript is doing internally.

---

# Core Concept

## What Is an Execution Context?

An **Execution Context** is the environment in which JavaScript executes code.

It contains everything JavaScript needs to run your program, including:

- Variables
- Functions
- Function parameters
- The value of `this`
- Scope information
- References to outer scopes

You can think of it as JavaScript's **workspace**.

Before executing code, JavaScript creates this workspace, stores the necessary information inside it, and then starts executing the code.

---

## A Simple Analogy

Imagine you're about to cook a meal.

Before cooking, you don't immediately start using the stove.

Instead, you:

1. Gather ingredients.
2. Arrange utensils.
3. Place everything on the kitchen counter.
4. Read the recipe.
5. Then start cooking.

JavaScript behaves in a similar way.

Before executing code, it first prepares everything it needs.

That preparation phase is the creation of an execution context.

```
Prepare Workspace

↓

Store Variables

↓

Store Functions

↓

Initialize Environment

↓

Execute Code
```

---

## A More Technical Definition

An Execution Context is an internal data structure created by the JavaScript engine whenever code begins execution.

It stores metadata required to execute the current piece of code.

Internally, it manages things such as:

- Variable bindings
- Function declarations
- Lexical environment
- Scope chain
- `this` binding

Although you never create an execution context yourself, JavaScript creates one automatically whenever necessary.

---

## When Is an Execution Context Created?

JavaScript creates a new execution context whenever it starts executing a piece of code.

Common situations include:

- Running a JavaScript file
- Calling a function
- Evaluating module code
- Using `eval()` (rarely recommended)

---

## Types of Execution Context

JavaScript mainly has three types of execution contexts.

| Type | Created When | How Many? |
|-------|--------------|-----------|
| Global Execution Context | When the JavaScript program starts | One |
| Function Execution Context | Every time a function is called | Many |
| Eval Execution Context | When using `eval()` | Rare |

In modern JavaScript, you'll almost always work with the first two.

---

## 1. Global Execution Context (GEC)

The first execution context created is called the **Global Execution Context**.

It represents the entire JavaScript program.

There is only **one** Global Execution Context for a program.

Everything outside functions belongs to the Global Execution Context.

Example:

```javascript
const name = "Alice";

function greet() {
    console.log("Hello");
}

console.log(name);
```

The following belong to the Global Execution Context:

- `name`
- `greet`
- `console.log(name)`

---

## 2. Function Execution Context (FEC)

Whenever a function is called, JavaScript creates a brand-new execution context for that function.

Example:

```javascript
function greet() {
    const message = "Hello";
    console.log(message);
}

greet();
```

When `greet()` is called:

1. JavaScript creates a Function Execution Context.
2. Allocates memory.
3. Stores local variables.
4. Executes the function.
5. Destroys the execution context after the function finishes.

Every function call gets its own independent execution context.

Even calling the same function multiple times creates multiple execution contexts.

Example:

```javascript
function sayHi(name) {
    console.log(name);
}

sayHi("Alice");
sayHi("Bob");
sayHi("Charlie");
```

Three separate Function Execution Contexts are created.

---

## 3. Eval Execution Context

JavaScript also has an Eval Execution Context.

It is created when using:

```javascript
eval("console.log('Hello')");
```

Modern applications rarely use `eval()` because it:

- creates security risks
- hurts performance
- makes debugging difficult

Most style guides recommend avoiding it.

---

# How JavaScript Executes Code

One of the biggest misconceptions is that JavaScript immediately starts executing code from top to bottom.

Instead, JavaScript performs two distinct phases.

```
Create Execution Context

↓

Memory Creation Phase

↓

Code Execution Phase
```

These phases happen every time an execution context is created.

---

## Phase 1 — Memory Creation Phase

This phase is also known as:

- Creation Phase
- Memory Allocation Phase

During this phase, JavaScript scans the code before executing it.

It allocates memory for:

- Variables
- Functions
- Parameters

No actual execution happens here.

Think of it as preparing the workspace.

Example:

```javascript
console.log(a);

var a = 10;

function greet() {
    console.log("Hello");
}
```

Before executing the first line, JavaScript already knows:

- a variable named `a` exists
- a function named `greet` exists

This explains why function declarations can be called before they appear in the source code.

---

### What Happens During Memory Creation?

JavaScript performs tasks such as:

- Creating variable bindings
- Registering function declarations
- Creating the lexical environment
- Determining the outer environment reference
- Setting up `this`
- Reserving memory

At this point:

- `var` variables are initialized with `undefined`.
- `let` and `const` are created but remain uninitialized (Temporal Dead Zone).
- Function declarations are stored with their full implementation.

---

## Phase 2 — Code Execution Phase

After memory has been prepared, JavaScript starts executing the program line by line.

During this phase:

- Values are assigned.
- Expressions are evaluated.
- Functions are invoked.
- Objects are created.
- Loops run.
- Conditions are checked.
- Function calls create new execution contexts.

Example:

```javascript
var age = 22;

function showAge() {
    console.log(age);
}

showAge();
```

Execution order:

1. Create Global Execution Context.
2. Allocate memory.
3. Store `age`.
4. Store `showAge`.
5. Assign `22` to `age`.
6. Call `showAge()`.
7. Create Function Execution Context.
8. Execute `console.log(age)`.
9. Destroy Function Execution Context.
10. Finish Global Execution Context.

---

# Internal Working

Execution Context isn't just a concept—it is implemented internally by the JavaScript engine using several interconnected components.

While different JavaScript engines (such as **V8**, **SpiderMonkey**, or **JavaScriptCore**) have their own implementations, they all follow the ECMAScript specification.

At a high level, JavaScript performs the following steps whenever it executes code.

```
JavaScript Source Code

↓

JavaScript Engine

↓

Create Execution Context

↓

Allocate Memory

↓

Initialize Environment

↓

Execute Code
```

---

## The JavaScript Engine's Role

The JavaScript engine is responsible for reading, preparing, and executing your code.

Its responsibilities include:

- Parsing source code
- Creating execution contexts
- Managing memory
- Executing instructions
- Handling function calls
- Maintaining the call stack
- Performing garbage collection

Without the engine, JavaScript code cannot run.

---

## Components of an Execution Context

Conceptually, every execution context contains three important parts.

| Component | Purpose |
|-----------|----------|
| Lexical Environment | Stores variables and functions |
| Outer Environment Reference | Connects to the parent scope |
| `this` Binding | Determines the current `this` value |

These components work together to allow JavaScript to resolve variables and execute functions correctly.

---

## Lexical Environment

A **Lexical Environment** is the internal structure that stores identifiers such as variables, function declarations, and parameters.

It also records where the current code was written so JavaScript can resolve variables using lexical scope.

Conceptually, it looks like this:

```text
Lexical Environment

├── Variables
├── Functions
├── Parameters
└── Reference to Outer Environment
```

Every execution context has its own lexical environment.

---

## Outer Environment Reference

JavaScript supports nested functions.

When a variable isn't found in the current execution context, JavaScript doesn't stop immediately.

Instead, it follows a reference to the outer lexical environment and searches there.

This chain of references forms the basis of lexical scoping and the scope chain (covered in detail in the Scope documentation).

Conceptually:

```text
Current Function

↓

Outer Function

↓

Global Scope

↓

Not Found
```

---

## `this` Binding

Every execution context also determines the value of `this`.

The exact value depends on how the current code is executed.

Examples include:

- Global execution
- Function calls
- Method calls
- Constructor calls
- Arrow functions

The behavior of `this` is a separate topic and will be covered in detail in **This.md**.

---

## Memory During Execution

Execution contexts are closely tied to memory management.

During the creation phase:

- Memory is reserved for identifiers.
- Function declarations are stored.
- Variable bindings are created.

During execution:

- Variables receive values.
- Objects are allocated on the heap.
- Primitive values are stored.
- Function calls create additional execution contexts.

Although memory management is largely automatic, understanding execution contexts helps explain many JavaScript behaviors related to variables, scope, and function execution.

---

## Execution Context Lifecycle

Every execution context follows the same lifecycle.

```text
Execution Context Created
            │
            ▼
 Memory Creation Phase
            │
            ▼
 Code Execution Phase
            │
            ▼
 Execution Finished
            │
            ▼
 Execution Context Removed
```

This lifecycle repeats every time a function is invoked, allowing JavaScript to manage nested function calls efficiently and maintain predictable execution.


# Visual Explanation

Understanding Execution Context becomes much easier when you can visualize what JavaScript is doing internally. The following diagrams show how execution contexts are created, managed, and removed during program execution.

---

## 1. Overall Execution Flow

Whenever JavaScript starts executing a program, it follows the same sequence.

```text
JavaScript File

        │
        ▼

Create Global Execution Context

        │
        ▼

Memory Creation Phase

        │
        ▼

Code Execution Phase

        │
        ▼

Program Finished
```

---

## 2. Global and Function Execution Context

Every JavaScript program starts with a Global Execution Context (GEC).

Whenever a function is called, JavaScript creates a new Function Execution Context (FEC).

```text
Global Execution Context

│
├── Variables
├── Functions
├── this
└── Global Scope

        │
        ▼

Function Call

        │
        ▼

Function Execution Context

│
├── Local Variables
├── Parameters
├── this
└── Local Scope
```

---

## 3. Nested Function Calls

Each function call creates a completely new execution context.

```text
Global()

│
▼

first()

│
▼

second()

│
▼

third()
```

Each function has:

- Its own memory
- Its own local variables
- Its own execution context

---

## 4. Execution Context Lifecycle

```text
Execution Context Created

        │

        ▼

Memory Creation Phase

        │

        ▼

Code Execution Phase

        │

        ▼

Execution Finished

        │

        ▼

Execution Context Destroyed
```

---

## 5. Call Stack Overview

Execution contexts are managed by a data structure called the **Call Stack**.

The Call Stack follows the **LIFO (Last In, First Out)** principle.

```text
Call Stack

┌───────────────┐
│ third()       │ ← Executes first
├───────────────┤
│ second()      │
├───────────────┤
│ first()       │
├───────────────┤
│ Global()      │
└───────────────┘
```

When `third()` finishes, it is removed.

```text
┌───────────────┐
│ second()      │
├───────────────┤
│ first()       │
├───────────────┤
│ Global()      │
└───────────────┘
```

Then `second()` finishes.

```text
┌───────────────┐
│ first()       │
├───────────────┤
│ Global()      │
└───────────────┘
```

Finally only the Global Execution Context remains.

---

## 6. Memory Creation vs Execution Phase

During the first phase, JavaScript prepares everything.

```text
Memory Creation Phase

Scan Code

↓

Allocate Memory

↓

Store Function Declarations

↓

Initialize var → undefined

↓

Create let & const bindings
(TDZ)
```

Then the execution phase begins.

```text
Code Execution Phase

↓

Assign Values

↓

Evaluate Expressions

↓

Call Functions

↓

Create New Execution Contexts
```

---

## 7. Variable Lookup

When JavaScript cannot find a variable inside the current execution context, it searches outward.

```text
Current Scope

↓

Outer Scope

↓

Global Scope

↓

ReferenceError
```

This process is called the **Scope Chain**.

---

## 8. Multiple Function Calls

```javascript
function greet(name) {
    console.log(`Hello ${name}`);
}

greet("Alice");
greet("Bob");
greet("Charlie");
```

Internally:

```text
Global Context

↓

greet("Alice")

↓

Destroyed

↓

greet("Bob")

↓

Destroyed

↓

greet("Charlie")

↓

Destroyed
```

Even though the same function is used, each call gets its own execution context.

---

# Syntax

Execution Context is an internal JavaScript concept.

There is **no special syntax** for creating one.

JavaScript creates execution contexts automatically whenever code needs to execute.

Examples that create execution contexts include:

```javascript
// Global Execution Context

const language = "JavaScript";
```

```javascript
// Function Execution Context

function greet() {
    console.log("Hello");
}

greet();
```

```javascript
// Another Function Execution Context

function add(a, b) {
    return a + b;
}

add(5, 10);
```

---

# Simple Example

Let's start with the simplest possible example.

### Example

```javascript
const language = "JavaScript";

function greet() {
    console.log("Hello!");
}

greet();

console.log(language);
```

---

### Output

```text
Hello!
JavaScript
```

---

### Line-by-Line Explanation

```javascript
const language = "JavaScript";
```

- Memory is reserved.
- `language` is created.
- During execution, `"JavaScript"` is assigned.

---

```javascript
function greet() {
    console.log("Hello!");
}
```

- The function is stored in memory during the creation phase.
- The function body is **not** executed yet.

---

```javascript
greet();
```

JavaScript:

1. Creates a Function Execution Context.
2. Pushes it onto the Call Stack.
3. Executes `console.log()`.
4. Removes the execution context.

---

```javascript
console.log(language);
```

JavaScript searches for `language`.

It finds it inside the Global Execution Context.

---

# Multiple Practical Examples

The following examples progress from beginner-friendly to interview-level scenarios.

---

## Example 1 — Global Execution Context

### Example

```javascript
const firstName = "Alice";
const age = 22;

console.log(firstName);
console.log(age);
```

### Output

```text
Alice
22
```

### Explanation

Everything executes inside the Global Execution Context.

No additional execution contexts are created because no function is called.

---

## Example 2 — Function Execution Context

### Example

```javascript
function greet() {
    console.log("Hello");
}

greet();
```

### Output

```text
Hello
```

### Explanation

JavaScript creates:

1. Global Execution Context
2. Function Execution Context
3. Executes the function
4. Removes the Function Execution Context

---

## Example 3 — Function with Parameters

### Example

```javascript
function multiply(a, b) {
    console.log(a * b);
}

multiply(4, 5);
```

### Output

```text
20
```

### Explanation

When `multiply()` is called:

- A new execution context is created.
- Parameters `a` and `b` are stored in the local environment.
- The multiplication is evaluated.
- The execution context is destroyed after completion.

---

## Example 4 — Multiple Function Calls

### Example

```javascript
function greet(name) {
    console.log(`Hello ${name}`);
}

greet("Alice");
greet("Bob");
greet("Charlie");
```

### Output

```text
Hello Alice
Hello Bob
Hello Charlie
```

### Explanation

Three different Function Execution Contexts are created.

Although the same function is executed, each invocation gets:

- Its own memory
- Its own parameters
- Its own local variables

---

## Example 5 — Nested Function Calls

### Example

```javascript
function first() {
    console.log("First");

    second();
}

function second() {
    console.log("Second");
}

first();
```

### Output

```text
First
Second
```

### Explanation

Execution order:

```text
Global Context

↓

first()

↓

second()

↓

second() finishes

↓

first() finishes

↓

Global finishes
```

The Call Stack grows and shrinks as functions are invoked and completed.

---

## Example 6 — Local Variables

### Example

```javascript
function showMessage() {
    const message = "Hello";
    console.log(message);
}

showMessage();
```

### Output

```text
Hello
```

### Explanation

`message` exists only inside the Function Execution Context.

After the function finishes, `message` is no longer accessible.

---

## Example 7 — Variable Lookup

### Example

```javascript
const country = "Bangladesh";

function printCountry() {
    console.log(country);
}

printCountry();
```

### Output

```text
Bangladesh
```

### Explanation

JavaScript first searches for `country` inside the function.

It doesn't find it.

Then it follows the outer environment reference to the Global Execution Context, where `country` exists.

---

## Example 8 — Independent Execution Contexts

### Example

```javascript
function counter() {
    let count = 0;

    count++;

    console.log(count);
}

counter();
counter();
counter();
```

### Output

```text
1
1
1
```

### Explanation

Each call creates a brand-new execution context.

The local variable `count` is initialized to `0` every time the function is invoked.

Its value is **not** preserved between calls.

---

## Example 9 — Nested Execution Contexts

### Example

```javascript
function outer() {
    const name = "Alice";

    function inner() {
        console.log(name);
    }

    inner();
}

outer();
```

### Output

```text
Alice
```

### Explanation

Execution order:

```text
Global

↓

outer()

↓

inner()

↓

inner() finishes

↓

outer() finishes
```

When `inner()` looks for `name`, it doesn't find it locally.

It follows the outer environment reference to `outer()` and successfully retrieves the value.

---

## Example 10 — Recursive Function Calls

### Example

```javascript
function countdown(n) {
    if (n === 0) {
        console.log("Done");
        return;
    }

    console.log(n);

    countdown(n - 1);
}

countdown(3);
```

### Output

```text
3
2
1
Done
```

### Explanation

Each recursive call creates a **new Function Execution Context**.

The Call Stack grows like this:

```text
Global

↓

countdown(3)

↓

countdown(2)

↓

countdown(1)

↓

countdown(0)
```

Once the base case is reached, execution contexts are removed one by one until only the Global Execution Context remains.

This is why deep recursion can eventually lead to a **Stack Overflow** if the recursion never terminates.

# Common Mistakes

Execution Context is often misunderstood because most of its behavior happens behind the scenes. Beginners usually focus only on the visible JavaScript code and forget that the JavaScript engine first creates an execution context before executing anything.

Understanding these common mistakes will help you avoid bugs and perform better in interviews.

---

## Mistake 1 — Assuming JavaScript Executes Everything Immediately

Many beginners believe JavaScript executes code exactly from top to bottom without any preparation.

### ❌ Incorrect Assumption

```javascript
console.log(message);

const message = "Hello";
```

They expect JavaScript to simply read the first line and print `"Hello"`.

### Actual Output

```text
ReferenceError: Cannot access 'message' before initialization
```

### Why?

Before execution begins, JavaScript creates the Global Execution Context.

During the **Memory Creation Phase**, `message` is created, but because it is declared with `const`, it remains uninitialized until its declaration is executed.

This period is called the **Temporal Dead Zone (TDZ)**.

### ✅ Correct Version

```javascript
const message = "Hello";

console.log(message);
```

---

## Mistake 2 — Thinking Function Declarations Behave Like Variables

Many developers assume variables and functions are initialized the same way.

### Example

```javascript
sayHello();

function sayHello() {
    console.log("Hello");
}
```

### Output

```text
Hello
```

Now compare it with:

```javascript
greet();

const greet = function () {
    console.log("Hello");
};
```

### Output

```text
ReferenceError
```

### Why?

During the creation phase:

- Function declarations are stored with their complete implementation.
- Function expressions follow normal variable rules.

This difference exists because JavaScript treats declarations and expressions differently when creating the execution context.

---

## Mistake 3 — Forgetting That Every Function Call Creates a New Execution Context

### Example

```javascript
function counter() {
    let count = 0;

    count++;

    console.log(count);
}

counter();
counter();
```

### Wrong Expectation

```text
1
2
```

### Actual Output

```text
1
1
```

### Why?

Each function call gets:

- A new memory space
- A new lexical environment
- A new execution context

The previous local variables no longer exist after the function returns.

---

## Mistake 4 — Confusing Global Variables with Local Variables

### Example

```javascript
const city = "Dhaka";

function printCity() {
    const city = "Tokyo";

    console.log(city);
}

printCity();

console.log(city);
```

### Output

```text
Tokyo
Dhaka
```

### Why?

The function creates its own execution context.

Its local variable shadows the global variable.

The global variable remains unchanged.

---

## Mistake 5 — Believing Local Variables Survive After a Function Finishes

### Example

```javascript
function test() {
    const value = 100;
}

test();

console.log(value);
```

### Output

```text
ReferenceError
```

### Why?

After `test()` finishes:

- The Function Execution Context is removed.
- Local variables become inaccessible.
- Their memory becomes eligible for garbage collection (unless referenced elsewhere, such as by a closure).

---

## Mistake 6 — Ignoring the Call Stack

Developers sometimes forget that execution contexts are managed using the Call Stack.

Example:

```javascript
function first() {
    second();
}

function second() {
    third();
}

function third() {
    console.log("Done");
}

first();
```

Many people imagine all functions executing simultaneously.

Internally, JavaScript actually does this:

```text
Global

↓

first()

↓

second()

↓

third()

↓

third() returns

↓

second() returns

↓

first() returns
```

Only one execution context runs at a time.

---

## Mistake 7 — Assuming Recursive Calls Reuse the Same Execution Context

### Example

```javascript
function countdown(n) {
    if (n === 0) return;

    countdown(n - 1);
}

countdown(5);
```

Some developers believe recursion keeps reusing one execution context.

It doesn't.

Each recursive call creates a completely new Function Execution Context.

Too many recursive calls can eventually cause:

```text
RangeError: Maximum call stack size exceeded
```

---

## Mistake 8 — Confusing Execution Context with Scope

These terms are related but not identical.

| Execution Context | Scope |
|-------------------|-------|
| Runtime concept | Lexical (code structure) concept |
| Created when code executes | Determined when code is written |
| Stores variables and execution state | Determines where variables are accessible |
| Temporary | Based on lexical structure |

Think of it this way:

- **Scope** answers: *Where can I access this variable?*
- **Execution Context** answers: *What environment is JavaScript currently executing?*

---

# Interview Questions

> **Note:** The following are practice questions only. Answers are intentionally omitted so you can test your understanding.

---

## Easy

1. What is an Execution Context?
2. Why does JavaScript create an Execution Context?
3. What are the different types of Execution Context?
4. What is the Global Execution Context?
5. What is a Function Execution Context?
6. When is a Function Execution Context created?
7. How many Global Execution Contexts exist in a JavaScript program?
8. What are the two phases of an Execution Context?
9. What happens during the Memory Creation Phase?
10. What happens during the Code Execution Phase?

---

## Medium

1. Why can function declarations be called before they appear in the code?
2. Why are `let` and `const` different from `var` during memory creation?
3. What is stored inside an Execution Context?
4. What is a Lexical Environment?
5. What is the Outer Environment Reference?
6. How does JavaScript resolve variables?
7. How does the Call Stack manage Execution Contexts?
8. What happens when a function returns?
9. Why does each function call get its own memory?
10. How does recursion affect the Call Stack?

---

## Hard

1. Explain the lifecycle of an Execution Context in detail.
2. How does V8 internally manage execution contexts?
3. Explain the relationship between Execution Context, Scope Chain, and Closures.
4. How does JavaScript determine the value of `this` inside an Execution Context?
5. Why is Execution Context essential for lexical scoping?
6. Explain how nested function calls are represented in the Call Stack.
7. How does the JavaScript engine prepare memory before execution?
8. Why can excessive recursion cause a stack overflow?
9. Explain the difference between Execution Context and Lexical Environment.
10. How do modules affect execution contexts in modern JavaScript?

---

# Interview Scenarios

These questions simulate the style commonly used in JavaScript interviews.

---

## Scenario 1

Predict the output.

```javascript
console.log(a);

var a = 10;
```

Questions:

- What is the output?
- Why?
- What happened during the Memory Creation Phase?
- What value was assigned initially?

---

## Scenario 2

```javascript
console.log(a);

let a = 20;
```

Questions:

- What happens?
- Why is this different from `var`?
- What role does the Temporal Dead Zone play?

---

## Scenario 3

```javascript
sayHello();

function sayHello() {
    console.log("Hello");
}
```

Questions:

- Why does this work?
- What happened before execution started?
- Where was the function stored?

---

## Scenario 4

```javascript
const greet = function () {
    console.log("Hello");
};

greet();
```

Questions:

- Which type of function is this?
- Is it hoisted like a function declaration?
- Why or why not?

---

## Scenario 5

```javascript
function outer() {
    function inner() {
        console.log("Hello");
    }

    inner();
}

outer();
```

Questions:

- How many Execution Contexts are created?
- What does the Call Stack look like?
- Which execution context finishes first?

---

## Scenario 6

```javascript
function one() {
    two();
}

function two() {
    three();
}

function three() {
    console.log("Done");
}

one();
```

Questions:

- Draw the Call Stack.
- Which execution context is removed first?
- Why?

---

## Scenario 7

```javascript
function test() {
    let x = 5;

    console.log(x);
}

test();

console.log(x);
```

Questions:

- Why does the second `console.log()` fail?
- What happened to `x`?
- When was its execution context removed?

---

## Scenario 8

```javascript
function recursive(n) {
    if (n === 0) return;

    recursive(n - 1);
}

recursive(3);
```

Questions:

- How many Function Execution Contexts are created?
- What happens internally?
- Why doesn't JavaScript reuse the same execution context?

---

# Best Practices

Following these practices will make your JavaScript code easier to understand, debug, and maintain.

---

## 1. Keep Functions Small

Small functions create clear execution contexts.

Instead of:

```javascript
function processEverything() {
    // hundreds of lines
}
```

Prefer:

```javascript
function validateUser() {}

function fetchData() {}

function renderUI() {}
```

Smaller execution contexts are easier to debug.

---

## 2. Prefer `let` and `const`

Avoid unnecessary use of `var`.

```javascript
const API_URL = "...";

let count = 0;
```

Benefits include:

- Block scope
- Reduced accidental global variables
- Safer code
- More predictable behavior

---

## 3. Minimize Global Variables

Global variables live for the lifetime of the Global Execution Context.

Too many globals can:

- Increase coupling
- Cause naming conflicts
- Make debugging difficult

Prefer local variables whenever possible.

---

## 4. Avoid Deeply Nested Functions

Deep nesting creates complex execution contexts and scope chains.

Instead of:

```javascript
function a() {
    function b() {
        function c() {
            function d() {}
        }
    }
}
```

Break logic into reusable modules or separate functions.

---

## 5. Understand Before Optimizing

Creating Function Execution Contexts is a normal part of JavaScript.

Don't avoid functions simply because they create execution contexts.

Readable code is usually more important than premature micro-optimizations.

---

## 6. Avoid Unnecessary Recursion

Use recursion only when it naturally fits the problem.

Very deep recursion may overflow the Call Stack.

Consider iteration for large datasets.

---

## 7. Write Predictable Functions

Functions should ideally depend only on their inputs.

Example:

```javascript
function square(number) {
    return number * number;
}
```

Pure, predictable functions are easier to test and reason about because each execution context is self-contained.

---

# Performance Considerations

Execution Context creation is lightweight, but understanding its cost helps you write scalable applications.

---

## Function Calls Have a Cost

Each function call requires JavaScript to:

- Create an execution context
- Allocate memory
- Push it onto the Call Stack
- Execute the function
- Remove it afterward

For normal applications, this overhead is negligible.

---

## Excessive Recursion

Every recursive call creates another execution context.

```javascript
function recurse() {
    recurse();
}

recurse();
```

Eventually:

```text
RangeError: Maximum call stack size exceeded
```

Always ensure recursive functions have a valid base case.

---

## Avoid Unnecessary Work Inside Functions

Instead of recalculating expensive values repeatedly, compute them once when appropriate.

This reduces repeated work during each execution context.

---

## Garbage Collection

When a Function Execution Context finishes and nothing references its local data, the JavaScript engine can reclaim that memory through garbage collection.

This automatic cleanup helps prevent memory leaks in most cases.

---

## Modern Engines Are Highly Optimized

Modern JavaScript engines (such as V8, SpiderMonkey, and JavaScriptCore) optimize execution contexts aggressively.

As developers, focus on writing clear, maintainable code rather than trying to outsmart the engine.

---

# Real World Use Cases

Execution Context isn't just an interview topic—it influences nearly every JavaScript application.

---

## 1. Running Entire Applications

Every JavaScript application starts by creating a Global Execution Context.

Examples include:

- Browser applications
- React applications
- Vue applications
- Node.js servers
- Express APIs

Without the Global Execution Context, no JavaScript code could execute.

---

## 2. Function Calls

Every function invocation creates its own execution context.

Example:

```javascript
function calculateTax(price) {
    return price * 0.15;
}

calculateTax(100);
calculateTax(250);
```

Each call has independent parameters and local variables.

---

## 3. Event Handlers

When a user interacts with a webpage, JavaScript creates a new execution context for the event handler.

```javascript
button.addEventListener("click", () => {
    console.log("Clicked");
});
```

Each click triggers a fresh Function Execution Context.

---

## 4. API Requests

Functions used to fetch data execute within their own execution contexts.

```javascript
async function loadUsers() {
    const response = await fetch("/users");
    return response.json();
}
```

Whenever `loadUsers()` is called, JavaScript creates a new Function Execution Context to manage its local variables and execution state.

---

## 5. React Components

React function components are simply JavaScript functions.

```javascript
function App() {
    return <h1>Hello</h1>;
}
```

Each render invokes the component again, creating a new Function Execution Context for that render.

---

## 6. Recursive Algorithms

Algorithms such as:

- Tree traversal
- Binary search on recursive structures
- Depth-First Search (DFS)
- Backtracking

all rely on multiple execution contexts being created as recursion progresses.

---

## 7. Closures

Closures depend on execution contexts and lexical environments.

When an inner function continues to reference variables from an outer function, the JavaScript engine preserves the necessary environment even after the outer function has returned.

Understanding Execution Context is the first step toward understanding closures.

---

## 8. Module Systems

Modern JavaScript modules execute within their own module execution context.

This prevents variables declared in one module from leaking into the global scope, improving encapsulation and maintainability.

---

## 9. Error Handling

When an exception occurs inside a function, the current execution context helps determine where the error originated.

Stack traces shown in browser developer tools or Node.js are built from the Call Stack of execution contexts, making debugging much easier.

---

## 10. Debugging with Developer Tools

When you pause execution using browser DevTools, you're effectively inspecting the currently active execution context.

You can view:

- Local variables
- Function parameters
- Scope chain
- Call Stack
- Current execution point

Understanding execution contexts makes these debugging tools far more meaningful and easier to use.

# Interview Questions

> **How to Use This Section**
>
> Don't immediately run the code.
>
> For every question:
>
> 1. Read the code carefully.
> 2. Predict the output.
> 3. Write your prediction on paper or in your head.
> 4. Run the code.
> 5. Compare your prediction with the actual output.
> 6. Read the explanation.
>
> This process trains your JavaScript reasoning skills instead of memorizing answers.

---

## Question 1 — Global Execution Context

### Question

```javascript
console.log("JavaScript");

const language = "JS";

console.log(language);
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
JavaScript
JS
```

### Explanation

The program starts by creating the **Global Execution Context**.

During the Memory Creation Phase:

- `language` is created.
- Memory is reserved for it.

During the Execution Phase:

- `"JavaScript"` is printed.
- `"JS"` is assigned to `language`.
- `language` is printed.

No Function Execution Context is created because no function is called.

---

## Question 2 — Function Execution Context

### Question

```javascript
function greet() {
    console.log("Hello");
}

greet();

console.log("Done");
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
Hello
Done
```

### Explanation

Execution order:

```text
Global Context

↓

greet()

↓

Global Context
```

Calling `greet()` creates a new Function Execution Context.

After the function completes, that execution context is removed from the Call Stack.

---

## Question 3 — Multiple Function Calls

### Question

```javascript
function show() {
    console.log("Hi");
}

show();
show();
show();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
Hi
Hi
Hi
```

### Explanation

Although the same function is called three times, JavaScript creates **three separate Function Execution Contexts**.

Each call has its own lifecycle:

```text
Create

↓

Execute

↓

Destroy
```

---

## Question 4 — Local Variables

### Question

```javascript
function test() {
    const number = 50;

    console.log(number);
}

test();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
50
```

### Explanation

`number` exists only inside the Function Execution Context.

Once the function finishes, the execution context is destroyed, and `number` is no longer accessible.

---

## Question 5 — Global Variable Lookup

### Question

```javascript
const country = "Bangladesh";

function printCountry() {
    console.log(country);
}

printCountry();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
Bangladesh
```

### Explanation

The function doesn't have a local variable named `country`.

JavaScript follows the **Outer Environment Reference** to the Global Execution Context and finds the variable there.

---

## Question 6 — Local Variable Shadowing

### Question

```javascript
const city = "Dhaka";

function showCity() {
    const city = "Tokyo";

    console.log(city);
}

showCity();

console.log(city);
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
Tokyo
Dhaka
```

### Explanation

The local variable shadows the global variable.

Inside the function:

```text
city → "Tokyo"
```

Outside the function:

```text
city → "Dhaka"
```

Each execution context has its own variable environment.

---

## Question 7 — Nested Function Calls

### Question

```javascript
function first() {
    console.log("First");

    second();
}

function second() {
    console.log("Second");
}

first();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
First
Second
```

### Explanation

Execution order:

```text
Global

↓

first()

↓

second()

↓

Return

↓

Return
```

The Call Stack grows as functions are called and shrinks as they return.

---

## Question 8 — Execution Context Order

### Question

```javascript
function one() {
    console.log("One");
}

function two() {
    one();

    console.log("Two");
}

two();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
One
Two
```

### Explanation

Execution flow:

```text
Global

↓

two()

↓

one()

↓

one() returns

↓

Continue two()

↓

two() returns
```

`one()` finishes before `two()` can continue.

---

## Question 9 — Function Parameters

### Question

```javascript
function multiply(a, b) {
    console.log(a * b);
}

multiply(3, 4);
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
12
```

### Explanation

When `multiply()` is called:

- A new Function Execution Context is created.
- Parameters `a` and `b` are stored in the local environment.
- The multiplication is evaluated.
- The execution context is destroyed after execution.

---

## Question 10 — Independent Function Calls

### Question

```javascript
function counter() {
    let count = 0;

    count++;

    console.log(count);
}

counter();
counter();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
1
1
```

### Explanation

Every function call creates a completely new execution context.

The variable `count` is recreated each time, so its value does not persist between calls.

---

## Question 11 — Nested Functions

### Question

```javascript
function outer() {
    const language = "JavaScript";

    function inner() {
        console.log(language);
    }

    inner();
}

outer();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
JavaScript
```

### Explanation

`inner()` first searches its own execution context.

It doesn't find `language`.

It follows the Outer Environment Reference to `outer()` and finds the variable there.

---

## Question 12 — Recursive Execution Contexts

### Question

```javascript
function countdown(n) {
    if (n === 0) {
        console.log("Done");
        return;
    }

    console.log(n);

    countdown(n - 1);
}

countdown(3);
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
3
2
1
Done
```

### Explanation

Each recursive call creates another Function Execution Context.

The Call Stack grows like this:

```text
Global

↓

countdown(3)

↓

countdown(2)

↓

countdown(1)

↓

countdown(0)
```

After reaching the base case, execution contexts are removed one by one until only the Global Execution Context remains.

---

## Question 13 — Function Declaration

### Question

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
Hello
```

### Explanation

During the Memory Creation Phase, JavaScript stores the entire function declaration in memory.

Therefore, the function can be called before its position in the source code.

---

## Question 14 — Function Expression

### Question

```javascript
greet();

const greet = function () {
    console.log("Hello");
};
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
ReferenceError: Cannot access 'greet' before initialization
```

### Explanation

`greet` is declared using `const`.

During the Memory Creation Phase, the variable exists but remains uninitialized in the Temporal Dead Zone until its declaration is executed.

Unlike function declarations, function expressions are **not** fully initialized during memory creation.

---

## Question 15 — Call Stack Challenge

### Question

```javascript
function a() {
    console.log("A");

    b();
}

function b() {
    console.log("B");

    c();
}

function c() {
    console.log("C");
}

a();
```

### Prediction

```text
Write your prediction here...
```

### Actual Output

```text
A
B
C
```

### Explanation

Call Stack progression:

```text
Global

↓

a()

↓

b()

↓

c()

↓

Return

↓

Return

↓

Return
```

Each function creates its own execution context, and because the Call Stack follows the **Last In, First Out (LIFO)** principle, the most recently created execution context (`c()`) is removed first, followed by `b()`, then `a()`.


# Summary

Execution Context is the environment in which JavaScript executes code. Before JavaScript runs any line of your program, it first prepares this environment by allocating memory, registering variables and functions, and setting up everything required for execution.

Every JavaScript program begins with a **Global Execution Context**, and every function invocation creates a **new Function Execution Context**. These execution contexts are managed by the **Call Stack**, allowing JavaScript to execute one task at a time in a predictable order.

The key idea is simple:

> **JavaScript prepares first, then executes.**

Once you understand how Execution Context works, topics such as hoisting, scope, closures, recursion, and the call stack become much easier to understand because they all build on the same foundation.

---

## Key Takeaways

- JavaScript creates an Execution Context before executing code.
- Every program has one **Global Execution Context (GEC)**.
- Every function call creates a new **Function Execution Context (FEC)**.
- Each execution context goes through two phases:
  - Memory Creation Phase
  - Code Execution Phase
- During memory creation:
  - `var` variables are initialized with `undefined`.
  - `let` and `const` are created but remain in the **Temporal Dead Zone (TDZ)** until initialized.
  - Function declarations are stored with their complete implementation.
- Execution contexts are managed using the **Call Stack**.
- The Call Stack follows the **Last In, First Out (LIFO)** principle.
- Every function execution context has its own:
  - Variables
  - Parameters
  - Lexical Environment
  - `this` binding
- When JavaScript cannot find a variable locally, it searches through the **Scope Chain**.
- Recursive function calls create multiple execution contexts.
- When a function finishes, its execution context is removed from the Call Stack.
- Understanding Execution Context is essential for mastering:
  - Hoisting
  - Scope
  - Closures
  - Call Stack
  - `this`
  - Asynchronous JavaScript

---

# Quick Revision

Use this table as a last-minute revision before interviews.

| Concept | Remember |
|----------|----------|
| Execution Context | Environment where JavaScript executes code |
| Global Execution Context | Created once when the program starts |
| Function Execution Context | Created every time a function is invoked |
| Eval Execution Context | Created by `eval()` (rarely used) |
| Memory Creation Phase | Allocates memory and registers variables/functions |
| Code Execution Phase | Executes statements line by line |
| `var` | Hoisted and initialized with `undefined` |
| `let` / `const` | Hoisted but remain in the TDZ until initialized |
| Function Declaration | Fully available during memory creation |
| Function Expression | Behaves like a normal variable |
| Lexical Environment | Stores variables, functions, and scope information |
| Outer Environment Reference | Links to the parent lexical environment |
| Scope Chain | Used to resolve variables across nested scopes |
| Call Stack | Manages execution contexts |
| LIFO | Last In, First Out |
| Recursive Calls | Create a new execution context for every call |
| Function Completion | Removes its execution context from the Call Stack |

---

# Related Topics

After understanding Execution Context, continue with these topics to build a deeper understanding of how JavaScript works internally.

- `Call-Stack.md`
- `Hoisting.md`
- `Scope.md`
- `Lexical-Environment.md`
- `Scope-Chain.md`
- `This.md`
- `Closures.md`
- `Event-Loop.md`
- `Memory-Management.md`
- `Primitive-vs-Reference.md`

> **Recommended Learning Order**
>
> ```text
> Execution Context
>        │
>        ▼
> Call Stack
>        │
>        ▼
> Hoisting
>        │
>        ▼
> Scope
>        │
>        ▼
> Lexical Environment
>        │
>        ▼
> Scope Chain
>        │
>        ▼
> Closures
>        │
>        ▼
> this
>        │
>        ▼
> Event Loop
> ```

---

# Practice Tasks

Try these exercises without looking at the answers. Draw the execution contexts and the Call Stack on paper before running the code.

---

## Task 1 — Draw the Execution Context

Predict:

```javascript
const language = "JavaScript";

function greet() {
    console.log(language);
}

greet();
```

**Your Tasks**

- Draw the Global Execution Context.
- Draw the Function Execution Context.
- Explain how JavaScript finds `language`.

---

## Task 2 — Call Stack

Predict:

```javascript
function one() {
    two();
}

function two() {
    three();
}

function three() {
    console.log("Done");
}

one();
```

**Your Tasks**

- Draw the Call Stack after each function call.
- Identify which execution context is removed first.
- Explain why.

---

## Task 3 — Local Variables

Predict:

```javascript
function test() {
    const score = 100;

    console.log(score);
}

test();

console.log(score);
```

**Your Tasks**

- Predict the output.
- Explain why the second `console.log()` succeeds or fails.
- Identify when `score` is removed from memory.

---

## Task 4 — Nested Functions

Predict:

```javascript
function outer() {
    const name = "Alice";

    function inner() {
        console.log(name);
    }

    inner();
}

outer();
```

**Your Tasks**

- Count the number of execution contexts created.
- Explain how `inner()` accesses `name`.
- Draw the Scope Chain.

---

## Task 5 — Recursive Calls

Predict:

```javascript
function countdown(n) {
    if (n === 0) {
        return;
    }

    countdown(n - 1);
}

countdown(4);
```

**Your Tasks**

- Draw the Call Stack.
- Count the Function Execution Contexts.
- Explain when they are destroyed.

---

## Task 6 — Memory Creation

Predict:

```javascript
console.log(a);

var a = 10;

console.log(a);
```

**Your Tasks**

- Explain the Memory Creation Phase.
- Explain the Execution Phase.
- Describe why the first output differs from the second.

---

## Task 7 — Function Declaration vs Function Expression

Predict:

```javascript
sayHello();

function sayHello() {
    console.log("Hello");
}

sayHi();

const sayHi = function () {
    console.log("Hi");
};
```

**Your Tasks**

- Predict the complete output.
- Explain why the two functions behave differently.
- Describe what JavaScript stores during the Memory Creation Phase.

---

## Challenge Task

Without running the code, draw every Execution Context and the Call Stack for the following program.

```javascript
function first() {
    console.log("First");

    second();
}

function second() {
    console.log("Second");

    third();
}

function third() {
    console.log("Third");
}

console.log("Start");

first();

console.log("End");
```

---

# Mini Quiz

> **No answers. Test yourself first.**

1. What is an Execution Context?
2. Why does JavaScript create an Execution Context before executing code?
3. How many Global Execution Contexts exist in a JavaScript program?
4. When is a Function Execution Context created?
5. What are the two phases of an Execution Context?
6. What happens during the Memory Creation Phase?
7. Why are function declarations available before their declaration in the source code?
8. Why are `let` and `const` variables inaccessible before initialization?
9. What is stored inside a Lexical Environment?
10. What is the purpose of the Outer Environment Reference?
11. How does JavaScript search for a variable that isn't found locally?
12. What data structure manages execution contexts?
13. Why does the Call Stack follow the LIFO principle?
14. Why does every recursive call create a new execution context?
15. What happens to a Function Execution Context after the function returns?
16. How is Execution Context different from Scope?
17. Why can infinite recursion cause a stack overflow?
18. How does understanding Execution Context help explain closures?
19. Why is the Global Execution Context never recreated during the lifetime of a program?
20. Which JavaScript concepts become easier to understand after mastering Execution Context?

---

# Interview Checklist

Before moving on to the next topic, make sure you can confidently answer **"Yes"** to each statement.

## Core Understanding

- [ ] I can explain what an Execution Context is without memorizing a definition.
- [ ] I understand why JavaScript creates an Execution Context before execution.
- [ ] I know the difference between the Global and Function Execution Context.
- [ ] I understand the lifecycle of an Execution Context.

---

## Memory Creation & Execution

- [ ] I can explain the Memory Creation Phase.
- [ ] I can explain the Code Execution Phase.
- [ ] I know how `var`, `let`, and `const` behave during memory creation.
- [ ] I understand why function declarations are available before execution begins.

---

## Internal Working

- [ ] I know what a Lexical Environment is.
- [ ] I understand the purpose of the Outer Environment Reference.
- [ ] I know how JavaScript resolves variables using the Scope Chain.
- [ ] I understand how the Call Stack manages execution contexts.

---

## Debugging & Reasoning

- [ ] I can draw the Call Stack for nested function calls.
- [ ] I can explain why recursive functions create multiple execution contexts.
- [ ] I can predict when an execution context is created and destroyed.
- [ ] I can explain why local variables disappear after a function returns.

---

## Interview Readiness

- [ ] I can predict the output of code involving execution contexts.
- [ ] I can explain **why** the output occurs instead of memorizing it.
- [ ] I can distinguish between Execution Context, Scope, and the Call Stack.
- [ ] I feel confident explaining Execution Context in a technical interview using simple language.

---

> **Next Recommended Topic:** **`Call-Stack.md`**
>
> Once you understand how Execution Contexts are created, the next step is learning **how JavaScript manages them using the Call Stack**, which is the execution model behind every synchronous JavaScript program.