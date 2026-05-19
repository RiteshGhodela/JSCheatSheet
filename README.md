# JSCheatSheet

# JavaScript & React.js — Complete Reference Cheatsheet
> Beginner → Advanced · Interview-Ready · Code-First

---

## TABLE OF CONTENTS

### JAVASCRIPT
1. [Variables & Scoping](#1-variables--scoping)
2. [Data Types & Type Coercion](#2-data-types--type-coercion)
3. [Operators](#3-operators)
4. [Control Flow](#4-control-flow)
5. [Functions](#5-functions)
6. [Arrays](#6-arrays)
7. [Objects](#7-objects)
8. [Destructuring & Spread/Rest](#8-destructuring--spreadrest)
9. [Closures & Scope Chain](#9-closures--scope-chain)
10. [Prototypes & Inheritance](#10-prototypes--inheritance)
11. [Classes (ES6+)](#11-classes-es6)
12. [Error Handling](#12-error-handling)
13. [Promises](#13-promises)
14. [Async / Await](#14-async--await)
15. [ES6+ Features](#15-es6-features)
16. [Modules (ESM & CJS)](#16-modules-esm--cjs)
17. [The Event Loop](#17-the-event-loop)
18. [DOM & Browser APIs](#18-dom--browser-apis)
19. [Advanced Patterns](#19-advanced-patterns)

### REACT.JS
20. [JSX Fundamentals](#20-jsx-fundamentals)
21. [Components (Function & Class)](#21-components-function--class)
22. [Props](#22-props)
23. [State & useState](#23-state--usestate)
24. [Lifecycle Methods](#24-lifecycle-methods)
25. [useEffect](#25-useeffect)
26. [Event Handling](#26-event-handling)
27. [Lists & Keys](#27-lists--keys)
28. [Conditional Rendering](#28-conditional-rendering)
29. [Forms & Controlled Inputs](#29-forms--controlled-inputs)
30. [useRef & useCallback & useMemo](#30-useref--usecallback--usememo)
31. [Context API](#31-context-api)
32. [Custom Hooks](#32-custom-hooks)
33. [useReducer](#33-usereducer)
34. [React Router (v6)](#34-react-router-v6)
35. [Redux Toolkit](#35-redux-toolkit)
36. [Performance Optimization](#36-performance-optimization)
37. [Error Boundaries](#37-error-boundaries)
38. [Portals & Fragments](#38-portals--fragments)
39. [TypeScript with React](#39-typescript-with-react)
40. [Testing Patterns](#40-testing-patterns)

---

# ═══════════════════════════════════════
# JAVASCRIPT
# ═══════════════════════════════════════

---

## 1. Variables & Scoping

```js
// var — function-scoped, hoisted, can be re-declared (avoid in modern JS)
var x = 10;

// let — block-scoped, NOT hoisted to usable state, can be reassigned
let count = 0;
count = 1; // ✅

// const — block-scoped, must be initialised, cannot be reassigned
// (objects/arrays are still mutable — the binding is constant, not the value)
const PI = 3.14;
const user = { name: "Ritesh" };
user.name = "Updated"; // ✅ — mutating the object is fine
// user = {};          // ❌ — re-assigning the binding throws TypeError

// Temporal Dead Zone (TDZ) — let/const exist in scope but cannot be read before declaration
// console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 5;

// Hoisting illustration
console.log(a); // undefined  (var is hoisted + initialised to undefined)
var a = "hello";

// Block scope in practice
{
  let inner = "only here";
  var outer = "everywhere in function";
}
// console.log(inner); // ReferenceError
console.log(outer);    // "everywhere in function"
```

---

## 2. Data Types & Type Coercion

```js
// ── Primitives (immutable, stored by value) ──────────────────────────────
typeof 42           // "number"
typeof "hello"      // "string"
typeof true         // "boolean"
typeof undefined    // "undefined"
typeof null         // "object"  ← famous JS quirk
typeof Symbol("s")  // "symbol"
typeof 9007199254740991n // "bigint"

// ── Reference types (mutable, stored by reference) ───────────────────────
typeof {}    // "object"
typeof []    // "object"  (use Array.isArray() to distinguish)
typeof null  // "object"  (historical bug)

// Checking more precisely
Array.isArray([]);      // true
null === null;          // true

// ── Type Coercion ─────────────────────────────────────────────────────────
// Implicit (JS converts automatically — source of many bugs)
"5" + 3      // "53"  (+ triggers string concat)
"5" - 3      // 2     (- converts to number)
true + 1     // 2
null + 1     // 1
undefined + 1 // NaN

// == (loose equality) vs === (strict equality)
0 == false   // true  (coerces)
0 === false  // false (no coercion) ← always prefer ===

// Explicit conversion
Number("42")     // 42
Number(true)     // 1
Number(null)     // 0
Number(undefined)// NaN
String(42)       // "42"
Boolean(0)       // false  — falsy values: 0, "", null, undefined, NaN, false
Boolean("0")     // true   — non-empty string is truthy
parseInt("3.7")  // 3
parseFloat("3.7")// 3.7

// NaN — "Not a Number", only value not equal to itself
isNaN("abc")    // true
Number.isNaN("abc") // false  ← safer, only true for actual NaN
```

---

## 3. Operators

```js
// ── Arithmetic ────────────────────────────────────────────────────────────
5 % 2    // 1  (modulo / remainder)
2 ** 3   // 8  (exponentiation, ES2016)

// ── Comparison ────────────────────────────────────────────────────────────
"5" == 5   // true  (loose)
"5" === 5  // false (strict)

// ── Logical ───────────────────────────────────────────────────────────────
// && — returns first falsy value, or last value if all truthy
null && "hello"   // null
"hi" && "world"   // "world"

// || — returns first truthy value, or last value if all falsy
null || "default" // "default"
"val" || "default"// "val"

// ?? (Nullish Coalescing, ES2020) — only falls back for null/undefined, not 0 or ""
null ?? "fallback"    // "fallback"
0    ?? "fallback"    // 0  ← keeps 0 (unlike ||)
""   ?? "fallback"    // ""

// Optional Chaining — short-circuits to undefined instead of throwing
const user = { address: { city: "Udaipur" } };
user?.address?.city       // "Udaipur"
user?.phone?.number       // undefined (no error)
user?.greet?.()           // undefined (safe function call)
user?.scores?.[0]         // undefined (safe index access)

// Ternary
const label = score >= 50 ? "Pass" : "Fail";

// Assignment operators
let n = 5;
n += 3;  // 8
n &&= 10; // assigns 10 only if n is truthy (ES2021)
n ||= 20; // assigns 20 only if n is falsy
n ??= 30; // assigns 30 only if n is null/undefined

// Bitwise (common in interview questions)
5 & 3   // 1  (AND)
5 | 3   // 7  (OR)
5 ^ 3   // 6  (XOR)
~5      // -6 (NOT)
2 << 1  // 4  (left shift)
8 >> 2  // 2  (right shift)
```

---

## 4. Control Flow

```js
// ── if / else if / else ───────────────────────────────────────────────────
if (score >= 90) {
  grade = "A";
} else if (score >= 70) {
  grade = "B";
} else {
  grade = "F";
}

// ── switch ────────────────────────────────────────────────────────────────
// Uses strict equality (===) for matching
switch (day) {
  case "Mon":
  case "Tue":             // fall-through: Mon and Tue share this block
    console.log("Weekday");
    break;
  case "Sat":
    console.log("Saturday");
    break;
  default:
    console.log("Other");
}

// ── for ───────────────────────────────────────────────────────────────────
for (let i = 0; i < 5; i++) {
  if (i === 3) continue; // skip iteration
  if (i === 4) break;    // exit loop
}

// ── for...of — iterates values (arrays, strings, Maps, Sets) ─────────────
for (const item of ["a", "b", "c"]) {
  console.log(item); // "a", "b", "c"
}

// ── for...in — iterates enumerable KEYS of an object ─────────────────────
const obj = { x: 1, y: 2 };
for (const key in obj) {
  console.log(key, obj[key]); // "x" 1, "y" 2
}

// ── while / do...while ────────────────────────────────────────────────────
let i = 0;
while (i < 3) { i++; }

let j = 0;
do { j++; } while (j < 3); // runs at least once
```

---

## 5. Functions

```js
// ── Function Declaration — hoisted fully, callable before definition ──────
function greet(name) {
  return `Hello, ${name}!`;
}

// ── Function Expression — not hoisted ─────────────────────────────────────
const greet = function(name) {
  return `Hello, ${name}!`;
};

// ── Arrow Function — concise, no own `this`, no `arguments` ──────────────
const add = (a, b) => a + b;           // implicit return (single expression)
const square = n => n * n;             // single param: parens optional
const getObj = () => ({ key: "val" }); // returning object literal: wrap in ()

// ── Default Parameters (ES6) ──────────────────────────────────────────────
function greet(name = "World") {
  return `Hello, ${name}!`;
}
greet(); // "Hello, World!"

// ── Rest Parameters — collects remaining args into an array ───────────────
function sum(...nums) {
  return nums.reduce((acc, n) => acc + n, 0);
}
sum(1, 2, 3, 4); // 10

// ── Arguments object (only in regular functions, not arrow) ───────────────
function legacy() {
  console.log(arguments); // array-like object of all passed args
}

// ── IIFE — Immediately Invoked Function Expression ────────────────────────
// Creates a private scope; used before ES6 modules
(function() {
  const secret = "private";
})();

// ── Higher-Order Functions — take or return functions ─────────────────────
function multiplyBy(factor) {
  return (num) => num * factor; // returns a function
}
const double = multiplyBy(2);
double(5); // 10

// ── Pure Function — same input → same output, no side effects ─────────────
const pureAdd = (a, b) => a + b; // ✅ pure

// ── `this` in different contexts ──────────────────────────────────────────
const obj = {
  name: "Ritesh",
  greet() {
    console.log(this.name); // "Ritesh" — `this` = obj
  },
  greetArrow: () => {
    console.log(this.name); // undefined — arrow captures `this` from outer scope
  }
};

// call / apply / bind — explicitly set `this`
function introduce(greeting, punctuation) {
  return `${greeting}, I am ${this.name}${punctuation}`;
}
const person = { name: "Ritesh" };

introduce.call(person, "Hi", "!");   // immediate call, args spread
introduce.apply(person, ["Hi", "!"]); // immediate call, args as array
const bound = introduce.bind(person, "Hi"); // returns new function, deferred call
bound("!");
```

---

## 6. Arrays

```js
const fruits = ["apple", "banana", "cherry"];

// ── Access & Mutation ─────────────────────────────────────────────────────
fruits[0];            // "apple"
fruits.length;        // 3
fruits.push("date");  // add to end → returns new length
fruits.pop();         // remove from end → returns removed item
fruits.unshift("fig");// add to start → returns new length
fruits.shift();       // remove from start → returns removed item
fruits.splice(1, 1, "blueberry"); // (start, deleteCount, ...items to insert)

// ── Non-mutating methods (return NEW array) ────────────────────────────────
const nums = [3, 1, 4, 1, 5, 9];

// map — transform each element
nums.map(n => n * 2);          // [6, 2, 8, 2, 10, 18]

// filter — keep elements where callback returns true
nums.filter(n => n > 3);       // [4, 5, 9]

// reduce — accumulate to single value
nums.reduce((acc, n) => acc + n, 0); // 23 (initial value = 0)

// find — first element matching condition (or undefined)
nums.find(n => n > 3);         // 4

// findIndex — index of first match (or -1)
nums.findIndex(n => n > 3);    // 2

// some — true if at least one element passes
nums.some(n => n > 8);         // true

// every — true if ALL elements pass
nums.every(n => n > 0);        // true

// includes — checks for value presence
nums.includes(5);              // true

// flat — flattens nested arrays (depth default = 1)
[1, [2, [3]]].flat();          // [1, 2, [3]]
[1, [2, [3]]].flat(Infinity);  // [1, 2, 3]

// flatMap — map + flat(1) in one pass
[[1,2],[3,4]].flatMap(a => a); // [1, 2, 3, 4]

// slice — extract sub-array (non-mutating)
nums.slice(1, 3);              // [1, 4]  (start inclusive, end exclusive)

// concat — merge arrays
[1, 2].concat([3, 4], [5]);    // [1, 2, 3, 4, 5]

// sort — MUTATES original, default is lexicographic (string sort)
[10, 9, 2].sort();             // [10, 2, 9] ← wrong for numbers!
[10, 9, 2].sort((a, b) => a - b); // [2, 9, 10] ← correct numeric sort

// ── Spread for non-mutating copy ──────────────────────────────────────────
const copy = [...nums];

// ── Useful Array statics ───────────────────────────────────────────────────
Array.from("abc");             // ["a", "b", "c"]
Array.from({ length: 3 }, (_, i) => i); // [0, 1, 2]
Array.isArray([]);             // true
Array.of(1, 2, 3);            // [1, 2, 3]

// ── forEach — side effects only, returns undefined ─────────────────────────
nums.forEach((n, idx) => console.log(idx, n));
```

---

## 7. Objects

```js
// ── Creation ───────────────────────────────────────────────────────────────
const user = {
  name: "Ritesh",
  age: 25,
  "full-name": "Ritesh Ghodela", // quoted key for special characters
  greet() {                      // method shorthand (ES6)
    return `Hi, I'm ${this.name}`;
  }
};

// ── Access ─────────────────────────────────────────────────────────────────
user.name;          // "Ritesh" (dot notation)
user["full-name"];  // "Ritesh Ghodela" (bracket notation — required for special chars)
const key = "age";
user[key];          // 25 (dynamic key lookup)

// ── Computed property names (ES6) ─────────────────────────────────────────
const field = "city";
const loc = { [field]: "Udaipur" }; // { city: "Udaipur" }

// ── Shorthand property (ES6) ───────────────────────────────────────────────
const x = 1, y = 2;
const point = { x, y }; // { x: 1, y: 2 }

// ── Object methods ─────────────────────────────────────────────────────────
Object.keys(user);    // ["name", "age", "full-name", "greet"]
Object.values(user);  // ["Ritesh", 25, ...]
Object.entries(user); // [["name","Ritesh"], ["age",25], ...]

// Merge objects (later keys win)
const defaults = { theme: "light", lang: "en" };
const prefs    = { theme: "dark" };
const config   = Object.assign({}, defaults, prefs); // { theme:"dark", lang:"en" }
const config2  = { ...defaults, ...prefs };           // same with spread

// Freeze — makes object immutable (shallow)
const frozen = Object.freeze({ x: 1 });
frozen.x = 99; // silently fails (throws in strict mode)

// ── Property descriptors ───────────────────────────────────────────────────
Object.defineProperty(user, "id", {
  value: 42,
  writable: false,    // cannot reassign
  enumerable: false,  // won't show in loops/Object.keys
  configurable: false // cannot delete or redefine
});

// ── Checking properties ────────────────────────────────────────────────────
"name" in user;              // true (checks own + prototype)
user.hasOwnProperty("name"); // true (own property only)

// ── Getters & Setters ──────────────────────────────────────────────────────
const circle = {
  radius: 5,
  get area() {
    return Math.PI * this.radius ** 2; // accessed as circle.area (no parens)
  },
  set diameter(d) {
    this.radius = d / 2; // set via circle.diameter = 10
  }
};

// ── Optional chaining on objects ──────────────────────────────────────────
const city = user?.address?.city ?? "Unknown";
```

---

## 8. Destructuring & Spread/Rest

```js
// ── Array Destructuring ────────────────────────────────────────────────────
const [a, b, c] = [1, 2, 3];
const [first, , third] = [10, 20, 30]; // skip element with ","
const [head, ...tail] = [1, 2, 3, 4]; // rest: tail = [2, 3, 4]
const [x = 0, y = 0] = [5];           // default: y = 0

// Swap without temp variable
let p = 1, q = 2;
[p, q] = [q, p]; // p=2, q=1

// ── Object Destructuring ───────────────────────────────────────────────────
const { name, age } = user;
const { name: userName, age: userAge = 18 } = user; // rename + default
const { address: { city } } = { address: { city: "Udaipur" } }; // nested

// In function parameters
function display({ name, age = 0 }) {
  console.log(name, age);
}

// ── Spread Operator (…) ────────────────────────────────────────────────────
// Arrays — clone or merge
const arr1 = [1, 2];
const arr2 = [3, 4];
const merged = [...arr1, ...arr2]; // [1, 2, 3, 4]

// Objects — clone or merge (last wins on key conflict)
const updated = { ...user, age: 26 }; // user unchanged; updated has new age

// Function call — spread iterable as arguments
Math.max(...[1, 5, 3]); // 5

// ── Rest in destructuring ──────────────────────────────────────────────────
const { name: n, ...rest } = { name: "Ritesh", age: 25, city: "Udaipur" };
// rest = { age: 25, city: "Udaipur" }
```

---

## 9. Closures & Scope Chain

```js
// Closure — a function that REMEMBERS variables from its outer lexical scope
// even after the outer function has returned.

function makeCounter() {
  let count = 0; // closed-over variable (private state)
  return {
    increment() { count++; },
    decrement() { count--; },
    value()     { return count; }
  };
}
const counter = makeCounter();
counter.increment();
counter.increment();
counter.value(); // 2 — count is private, only accessible via closures

// Practical use: partial application (pre-fill arguments)
function multiply(x) {
  return (y) => x * y; // inner fn closes over x
}
const triple = multiply(3);
triple(5); // 15

// Classic closure bug in loops (var)
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // prints 3, 3, 3 (all share same i)
}

// Fix 1: use let (block-scoped, new binding per iteration)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // 0, 1, 2 ✅
}

// Fix 2: IIFE (creates a new scope per iteration)
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(() => console.log(j), 100); // 0, 1, 2 ✅
  })(i);
}

// Scope Chain — JS looks up the chain of lexical scopes to resolve identifiers
const globalVar = "global";
function outer() {
  const outerVar = "outer";
  function inner() {
    const innerVar = "inner";
    console.log(innerVar, outerVar, globalVar); // all accessible
  }
  inner();
}
```

---

## 10. Prototypes & Inheritance

```js
// Every object has an internal [[Prototype]] link (__proto__)
// Property lookup walks the prototype CHAIN until found or null reached

// ── Constructor Function (pre-ES6 way) ────────────────────────────────────
function Animal(name) {
  this.name = name; // own property
}
// Shared method — on prototype (not copied to each instance → memory efficient)
Animal.prototype.speak = function() {
  return `${this.name} makes a sound.`;
};

const dog = new Animal("Rex");
dog.speak();                         // "Rex makes a sound."
Object.getPrototypeOf(dog) === Animal.prototype; // true

// ── Prototypal Inheritance ─────────────────────────────────────────────────
function Dog(name, breed) {
  Animal.call(this, name); // call parent constructor
  this.breed = breed;
}
Dog.prototype = Object.create(Animal.prototype); // inherit
Dog.prototype.constructor = Dog;                 // fix constructor ref
Dog.prototype.bark = function() {
  return `${this.name} barks!`;
};

const rex = new Dog("Rex", "Labrador");
rex.speak(); // inherited from Animal.prototype
rex.bark();  // own

// ── Object.create — create object with specific prototype ─────────────────
const protoObj = { greet() { return `Hi, ${this.name}`; } };
const instance = Object.create(protoObj);
instance.name = "Ritesh";
instance.greet(); // "Hi, Ritesh"

// ── instanceof — checks prototype chain ───────────────────────────────────
rex instanceof Dog;    // true
rex instanceof Animal; // true (chain)
rex instanceof Array;  // false
```

---

## 11. Classes (ES6+)

```js
// Classes are syntactic sugar over prototype-based inheritance
class Animal {
  // Class field (ES2022) — own property without constructor
  #sound = "..."; // private field (# prefix)

  constructor(name) {
    this.name = name;
  }

  // Instance method — lives on prototype
  speak() {
    return `${this.name} says ${this.#sound}`;
  }

  // Static method — called on the class itself, not instances
  static create(name) {
    return new Animal(name);
  }

  // Getter / Setter
  get info() {
    return `Animal: ${this.name}`;
  }
  set info(val) {
    this.name = val;
  }
}

// Inheritance with extends + super
class Dog extends Animal {
  #breed;

  constructor(name, breed) {
    super(name);       // MUST call super() before using `this`
    this.#breed = breed;
  }

  speak() {
    return `${super.speak()} (woof!)`;  // call parent method
  }

  get profile() {
    return `${this.name} — ${this.#breed}`;
  }
}

const rex = new Dog("Rex", "Lab");
rex.speak();   // "Rex says ... (woof!)"
rex.profile;   // "Rex — Lab"

rex instanceof Dog;    // true
rex instanceof Animal; // true

// ── Mixins — compose behaviour without deep hierarchies ───────────────────
const Serialisable = (Base) => class extends Base {
  toJSON() { return JSON.stringify(this); }
};

class User extends Serialisable(Animal) {}
const u = new User("Ritesh");
u.toJSON(); // works
```

---

## 12. Error Handling

```js
// ── try / catch / finally ─────────────────────────────────────────────────
try {
  JSON.parse("{invalid"); // throws SyntaxError
} catch (err) {
  console.error(err.name);    // "SyntaxError"
  console.error(err.message); // "Unexpected token i..."
} finally {
  // Runs ALWAYS — cleanup, closing connections, etc.
  console.log("done");
}

// ── Custom Error classes ───────────────────────────────────────────────────
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

function validateAge(age) {
  if (typeof age !== "number") throw new ValidationError("Age must be a number", "age");
  if (age < 0) throw new ValidationError("Age cannot be negative", "age");
  return true;
}

try {
  validateAge("abc");
} catch (err) {
  if (err instanceof ValidationError) {
    console.log(`${err.name} on field "${err.field}": ${err.message}`);
  } else {
    throw err; // re-throw unexpected errors
  }
}

// ── Error types ────────────────────────────────────────────────────────────
// Error         — generic base
// SyntaxError   — invalid JS syntax (often from JSON.parse)
// TypeError     — wrong type (e.g., calling non-function)
// ReferenceError— accessing undeclared variable
// RangeError    — value out of allowed range (e.g., new Array(-1))
```

---

## 13. Promises

```js
// A Promise represents a value that may be available now, later, or never.
// States: pending → fulfilled | rejected (irreversible)

// ── Creating a Promise ─────────────────────────────────────────────────────
const fetchUser = (id) =>
  new Promise((resolve, reject) => {
    if (id > 0) {
      resolve({ id, name: "Ritesh" }); // success
    } else {
      reject(new Error("Invalid ID"));  // failure
    }
  });

// ── Consuming ─────────────────────────────────────────────────────────────
fetchUser(1)
  .then(user => {
    console.log(user);      // { id: 1, name: "Ritesh" }
    return user.name;       // pass value to next .then
  })
  .then(name => console.log(name)) // "Ritesh"
  .catch(err => console.error(err.message))
  .finally(() => console.log("always runs"));

// ── Promise combinators ────────────────────────────────────────────────────
// all — resolves when ALL resolve; rejects if ANY rejects
Promise.all([fetchUser(1), fetchUser(2)])
  .then(([u1, u2]) => console.log(u1, u2));

// allSettled — waits for ALL, regardless of success/failure
Promise.allSettled([fetchUser(1), fetchUser(-1)])
  .then(results => {
    results.forEach(r => {
      if (r.status === "fulfilled") console.log(r.value);
      else console.error(r.reason);
    });
  });

// race — settles as soon as the FIRST promise settles
Promise.race([fetchUser(1), fetchUser(2)])
  .then(first => console.log(first));

// any — resolves with FIRST fulfilled; rejects only if ALL reject (ES2021)
Promise.any([fetchUser(-1), fetchUser(2)])
  .then(result => console.log(result));

// ── Promise.resolve / Promise.reject — wrap in promise ─────────────────────
Promise.resolve(42).then(v => console.log(v)); // 42
Promise.reject(new Error("fail")).catch(e => console.error(e));
```

---

## 14. Async / Await

```js
// async/await — syntactic sugar over Promises; makes async code look synchronous

// ── async function always returns a Promise ────────────────────────────────
async function getUser(id) {
  return { id, name: "Ritesh" }; // auto-wrapped in Promise.resolve(...)
}

// ── await pauses execution until the Promise settles ──────────────────────
async function loadProfile(userId) {
  try {
    const user    = await fetchUser(userId);       // unwrap resolved value
    const posts   = await fetchPosts(user.id);
    return { user, posts };
  } catch (err) {
    console.error("Failed:", err.message);         // catches any rejection in the block
    throw err;                                     // re-throw so caller knows
  } finally {
    console.log("cleanup");
  }
}

// ── Parallel execution (don't await one-by-one when independent) ───────────
async function parallel() {
  // ❌ Sequential — 2s total (100ms each but run one after another)
  const a = await delay(1000);
  const b = await delay(1000);

  // ✅ Parallel — 1s total
  const [c, d] = await Promise.all([delay(1000), delay(1000)]);
}

// ── Async IIFE (run async at top level before ES2022 top-level await) ──────
(async () => {
  const data = await loadProfile(1);
  console.log(data);
})();

// ── Top-level await (ES2022, only in ES modules) ───────────────────────────
// const config = await fetch("/config.json").then(r => r.json());

// ── Async iteration (ES2018) ───────────────────────────────────────────────
async function* generateIds() {
  yield 1;
  yield 2;
  yield 3;
}
async function run() {
  for await (const id of generateIds()) {
    console.log(id); // 1, 2, 3
  }
}
```

---

## 15. ES6+ Features

```js
// ── Template Literals ─────────────────────────────────────────────────────
const name = "Ritesh";
const msg = `Hello, ${name}! 2+2=${2+2}`; // expressions allowed
const multiline = `
  Line 1
  Line 2
`;

// Tagged templates — process template with a function
function highlight(strings, ...values) {
  return strings.map((s, i) => s + (values[i] ? `<b>${values[i]}</b>` : "")).join("");
}
highlight`Hello ${name}, you are ${25} years old.`;

// ── Symbol — unique, immutable primitive; often used as object keys ────────
const id = Symbol("id");       // description is optional, for debugging only
const id2 = Symbol("id");
id === id2;                    // false — every Symbol is unique
const obj = { [id]: 123 };    // use as property key

// Well-known Symbols (customise language behaviour)
class MyArray {
  [Symbol.iterator]() {       // makes object iterable with for...of
    let i = 0;
    return {
      next: () => ({ value: i++, done: i > 3 })
    };
  }
}

// ── Generators ────────────────────────────────────────────────────────────
// Functions that can pause (yield) and resume
function* range(start, end) {
  for (let i = start; i <= end; i++) {
    yield i; // pauses here, caller gets i
  }
}
const gen = range(1, 3);
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: false }
gen.next(); // { value: undefined, done: true }

for (const n of range(1, 5)) console.log(n); // 1 2 3 4 5

// ── Map — key-value store where keys can be ANY type ──────────────────────
const map = new Map();
map.set("name", "Ritesh");
map.set(42, "the answer");
map.set({}, "obj key");
map.get("name");   // "Ritesh"
map.has(42);       // true
map.size;          // 3
map.delete(42);
for (const [k, v] of map) console.log(k, v);

// ── Set — collection of UNIQUE values ─────────────────────────────────────
const set = new Set([1, 2, 2, 3, 3]);
set.size;        // 3
set.add(4);
set.has(2);      // true
set.delete(1);
// Remove duplicates from array
const unique = [...new Set([1, 2, 2, 3])]; // [1, 2, 3]

// ── WeakMap / WeakSet — keys (WeakMap) / values (WeakSet) must be objects;
// entries are weakly held (GC can collect them); no size/iteration
const wm = new WeakMap();
let obj2 = {};
wm.set(obj2, "metadata");
obj2 = null; // obj2 entry is eligible for GC

// ── String methods (ES6+) ─────────────────────────────────────────────────
"hello".includes("ell");     // true
"hello".startsWith("he");    // true
"hello".endsWith("lo");      // true
"ha".repeat(3);              // "hahaha"
"  hi  ".trim();             // "hi"
"  hi  ".trimStart();        // "hi  "
"5".padStart(3, "0");        // "005"
"5".padEnd(3, "0");          // "500"
"a,b,c".split(",");          // ["a","b","c"]

// Object.fromEntries (ES2019) — inverse of Object.entries
const entries = [["a", 1], ["b", 2]];
Object.fromEntries(entries); // { a:1, b:2 }

// ── Logical assignment shorthand (ES2021) ─────────────────────────────────
let a = null;
a ??= "default"; // a = "default"

let b = 0;
b ||= 42;        // b = 42 (0 is falsy)

let c = 1;
c &&= 99;        // c = 99 (1 is truthy)
```

---

## 16. Modules (ESM & CJS)

```js
// ── ESM (ES Modules) — the modern standard ────────────────────────────────
// math.js
export const PI = 3.14;
export function add(a, b) { return a + b; }
export default function multiply(a, b) { return a * b; } // one default per file

// main.js
import multiply, { PI, add } from "./math.js";    // named + default
import * as Math from "./math.js";                 // namespace import
import { add as sum } from "./math.js";            // alias

// Dynamic import — lazy loading, returns Promise
const { add } = await import("./math.js");
// Or in non-async context:
import("./math.js").then(({ add }) => console.log(add(1, 2)));

// ── CJS (CommonJS) — Node.js legacy ───────────────────────────────────────
// math.js (CJS)
const PI = 3.14;
function add(a, b) { return a + b; }
module.exports = { PI, add };          // export
module.exports = add;                  // export single value

// main.js (CJS)
const { PI, add } = require("./math"); // import (sync)
const add = require("./math");

// ── Key differences ────────────────────────────────────────────────────────
// ESM: static imports (analysed at parse time), tree-shakable, async
// CJS: dynamic requires, sync, Node.js default
// Use .mjs extension or "type":"module" in package.json for ESM in Node
```

---

## 17. The Event Loop

```js
/*
JavaScript is single-threaded. The Event Loop enables non-blocking async.

ARCHITECTURE:
┌─────────────────────────────────────────────┐
│  Call Stack  (LIFO — executes synchronously) │
│   currently running code                     │
├─────────────────────────────────────────────┤
│  Web APIs / Node APIs                        │
│   setTimeout, fetch, DOM events, fs.readFile │
│   (run in background; push callbacks to queue)│
├─────────────────────────────────────────────┤
│  Microtask Queue  (Promises, queueMicrotask) │
│   DRAINED COMPLETELY before next macrotask   │
├─────────────────────────────────────────────┤
│  Macrotask Queue  (setTimeout, setInterval)  │
│   one task per event loop tick               │
└─────────────────────────────────────────────┘

ORDER per tick:
1. Run all synchronous code (empty the call stack)
2. Drain the ENTIRE microtask queue (Promises, queueMicrotask)
3. Pick ONE macrotask (setTimeout callback, etc.)
4. Drain microtask queue again
5. Repeat
*/

console.log("1 — sync");

setTimeout(() => console.log("4 — macrotask"), 0);

Promise.resolve()
  .then(() => console.log("2 — microtask 1"))
  .then(() => console.log("3 — microtask 2"));

console.log("1b — still sync");

// Output order: 1 → 1b → 2 → 3 → 4

// queueMicrotask — adds to microtask queue directly
queueMicrotask(() => console.log("also microtask"));

// Stacking microtasks can block macrotasks (and UI repaints)
// Use scheduler.postTask or chunking to avoid jank in long operations
```

---

## 18. DOM & Browser APIs

```js
// ── Selecting Elements ────────────────────────────────────────────────────
const el     = document.getElementById("app");
const first  = document.querySelector(".card");         // first match
const all    = document.querySelectorAll(".card");      // NodeList

// ── Manipulating DOM ──────────────────────────────────────────────────────
el.textContent = "Hello";                     // safe (no HTML parsing)
el.innerHTML   = "<strong>Bold</strong>";     // parses HTML (XSS risk with user data)
el.setAttribute("aria-label", "main");
el.classList.add("active");
el.classList.remove("hidden");
el.classList.toggle("visible");
el.classList.contains("active");              // true/false
el.style.backgroundColor = "red";

// Creating and inserting
const div = document.createElement("div");
div.textContent = "New";
document.body.appendChild(div);
el.insertAdjacentHTML("beforeend", "<p>New para</p>"); // faster for strings

// ── Events ────────────────────────────────────────────────────────────────
function handleClick(e) {
  e.preventDefault();   // stop default browser action (e.g., form submit, link)
  e.stopPropagation();  // stop bubbling up the DOM tree
  console.log(e.target, e.currentTarget);
}
el.addEventListener("click", handleClick);
el.removeEventListener("click", handleClick); // must be same reference

// Event Delegation — one listener on parent handles children
document.querySelector("#list").addEventListener("click", (e) => {
  if (e.target.matches("li")) {
    console.log("Clicked:", e.target.textContent);
  }
});

// ── Storage ───────────────────────────────────────────────────────────────
localStorage.setItem("key", JSON.stringify({ a: 1 })); // persists across sessions
localStorage.getItem("key");       // '{"a":1}'
localStorage.removeItem("key");
sessionStorage.setItem("s", "x"); // cleared when tab closes

// ── Fetch API ─────────────────────────────────────────────────────────────
async function getData(url) {
  const res = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ query: "hello" })
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

// ── Timers ────────────────────────────────────────────────────────────────
const timerId   = setTimeout(() => {}, 1000);    // run once after 1s
const intervalId = setInterval(() => {}, 500);   // repeat every 500ms
clearTimeout(timerId);
clearInterval(intervalId);

// requestAnimationFrame — sync with browser repaint (~60fps)
function animate(timestamp) {
  // update animation
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

---

## 19. Advanced Patterns

```js
// ── Memoization — cache results of expensive function calls ───────────────
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
const expensiveFn = memoize((n) => n * n);

// ── Currying — transform f(a,b) into f(a)(b) ──────────────────────────────
const curry = (fn) => {
  const arity = fn.length;
  return function curried(...args) {
    if (args.length >= arity) return fn(...args);
    return (...more) => curried(...args, ...more);
  };
};
const curriedAdd = curry((a, b, c) => a + b + c);
curriedAdd(1)(2)(3); // 6
curriedAdd(1, 2)(3); // 6

// ── Compose / Pipe ────────────────────────────────────────────────────────
const compose = (...fns) => (x) => fns.reduceRight((v, f) => f(v), x);
const pipe    = (...fns) => (x) => fns.reduce((v, f) => f(v), x);

const double = x => x * 2;
const inc    = x => x + 1;
pipe(double, inc)(5);    // 11  (double first, then inc)
compose(inc, double)(5); // 11  (same result, different reading order)

// ── Observer / Pub-Sub ────────────────────────────────────────────────────
class EventEmitter {
  #events = {};
  on(event, fn) {
    (this.#events[event] ??= []).push(fn);
  }
  off(event, fn) {
    this.#events[event] = (this.#events[event] ?? []).filter(f => f !== fn);
  }
  emit(event, ...args) {
    (this.#events[event] ?? []).forEach(fn => fn(...args));
  }
}

// ── Proxy — intercept object operations ───────────────────────────────────
const handler = {
  get(target, key) {
    console.log(`Get: ${key}`);
    return key in target ? target[key] : `Key "${key}" not found`;
  },
  set(target, key, value) {
    if (typeof value !== "number") throw new TypeError("Only numbers allowed");
    target[key] = value;
    return true;
  }
};
const safeObj = new Proxy({}, handler);
safeObj.x = 5;    // ✅
safeObj.x;        // "Get: x" → 5
safeObj.y = "hi"; // TypeError

// ── Debounce — delay execution; reset timer on each call ──────────────────
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
const onSearch = debounce((q) => console.log("search:", q), 300);

// ── Throttle — execute at most once per interval ──────────────────────────
function throttle(fn, limit) {
  let lastRun = 0;
  return (...args) => {
    const now = Date.now();
    if (now - lastRun >= limit) {
      lastRun = now;
      fn(...args);
    }
  };
}
const onScroll = throttle(() => console.log("scroll"), 100);
```

---

# ═══════════════════════════════════════
# REACT.JS
# ═══════════════════════════════════════

---

## 20. JSX Fundamentals

```jsx
// JSX — XML-like syntax that compiles to React.createElement() calls
// Rules:
//  • Must return a SINGLE root element (use Fragment <> </> if needed)
//  • Use className instead of class
//  • Use htmlFor instead of for (label)
//  • Self-close tags: <br /> <img /> <MyComp />
//  • Expressions inside {}, statements (if/for) are not allowed directly

const element = (
  <div className="card" style={{ color: "red", fontSize: 16 }}>
    <h1>Hello, {"Ritesh"}</h1>
    {/* JSX comment */}
    <p>{2 + 2}</p>
    <input type="text" readOnly />
  </div>
);

// JSX compiles to:
React.createElement("div", { className: "card" },
  React.createElement("h1", null, "Hello, ", "Ritesh"),
  React.createElement("p", null, 4)
);

// Passing children
function Wrapper({ children }) {
  return <div className="wrapper">{children}</div>;
}
<Wrapper>
  <p>Child content</p>
</Wrapper>
```

---

## 21. Components (Function & Class)

```jsx
// ── Function Component — preferred modern approach ─────────────────────────
function Greeting({ name }) {          // receives props as argument
  return <h1>Hello, {name}!</h1>;
}

// Arrow function syntax
const Greeting = ({ name }) => <h1>Hello, {name}!</h1>;

// ── Class Component — legacy; still encountered in codebases ──────────────
class Greeting extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}

// Usage — both look the same in JSX
<Greeting name="Ritesh" />

// Component naming: must start with Capital letter
// (lowercase = built-in HTML element; uppercase = component)

// ── Fragments — avoid unnecessary wrapper divs ────────────────────────────
function TwoRows() {
  return (
    <>
      <tr><td>Row 1</td></tr>
      <tr><td>Row 2</td></tr>
    </>
  );
}

// Long-form Fragment (needed when key prop is required)
import { Fragment } from "react";
items.map(item => (
  <Fragment key={item.id}>
    <dt>{item.term}</dt>
    <dd>{item.desc}</dd>
  </Fragment>
));
```

---

## 22. Props

```jsx
// Props are READ-ONLY — never mutate them
// Pass any JS value: string, number, bool, array, object, function, component

function UserCard({ name, age, isAdmin = false, onDelete, children }) {
  return (
    <div>
      <h2>{name} {isAdmin && <span>⭐ Admin</span>}</h2>
      <p>Age: {age}</p>
      {children}  {/* render nested JSX passed between tags */}
      <button onClick={() => onDelete(name)}>Delete</button>
    </div>
  );
}

// Passing props
<UserCard
  name="Ritesh"
  age={25}
  isAdmin
  onDelete={(n) => console.log("Delete", n)}
>
  <p>Extra content as children</p>
</UserCard>

// Spreading props object
const config = { name: "Ritesh", age: 25 };
<UserCard {...config} onDelete={handleDelete} />

// ── PropTypes — runtime type-checking (consider TypeScript for static) ─────
import PropTypes from "prop-types";
UserCard.propTypes = {
  name:     PropTypes.string.isRequired,
  age:      PropTypes.number,
  isAdmin:  PropTypes.bool,
  onDelete: PropTypes.func,
  children: PropTypes.node
};
UserCard.defaultProps = { isAdmin: false };

// ── Forwarding Refs ────────────────────────────────────────────────────────
const Input = React.forwardRef((props, ref) => (
  <input ref={ref} {...props} />
));
const inputRef = useRef();
<Input ref={inputRef} />
inputRef.current.focus(); // works because ref forwarded
```

---

## 23. State & useState

```jsx
import { useState } from "react";

// useState(initialValue) returns [currentValue, setterFunction]
function Counter() {
  const [count, setCount] = useState(0);

  // Functional updater — safe when new state depends on previous state
  const increment = () => setCount(prev => prev + 1);
  const decrement = () => setCount(prev => prev - 1);
  const reset     = () => setCount(0);

  return (
    <div>
      <p>{count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

// ── Object state — spread to preserve other fields ────────────────────────
function Form() {
  const [form, setForm] = useState({ name: "", email: "" });

  const handleChange = (e) => {
    setForm(prev => ({ ...prev, [e.target.name]: e.target.value }));
  };

  return (
    <input name="name"  value={form.name}  onChange={handleChange} />
  );
}

// ── Lazy initial state — function runs only on first render ────────────────
const [data, setData] = useState(() => {
  const saved = localStorage.getItem("data");
  return saved ? JSON.parse(saved) : [];
});

// ── Rules of Hooks ─────────────────────────────────────────────────────────
// 1. Only call Hooks at the TOP LEVEL (not inside if/loops/nested functions)
// 2. Only call Hooks inside React FUNCTION COMPONENTS or custom hooks
// 3. Hook calls must be in the same ORDER every render
```

---

## 24. Lifecycle Methods

```jsx
// Class component lifecycle (know for legacy code & interviews)

class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = { data: null };
  }

  // ── Mounting ──────────────────────────────────────────────────────────
  componentDidMount() {
    // Runs ONCE after first render
    // Safe to: fetch data, subscribe to events, initialise third-party libs
    fetch("/api/data")
      .then(r => r.json())
      .then(data => this.setState({ data }));
  }

  // ── Updating ──────────────────────────────────────────────────────────
  shouldComponentUpdate(nextProps, nextState) {
    // Return false to prevent re-render (optimisation)
    return this.props.id !== nextProps.id;
  }

  componentDidUpdate(prevProps, prevState) {
    // Runs after every update (except first render)
    // Compare prev vs current to avoid infinite loops
    if (prevProps.userId !== this.props.userId) {
      this.fetchUser(this.props.userId);
    }
  }

  // ── Unmounting ────────────────────────────────────────────────────────
  componentWillUnmount() {
    // Cleanup: clear timers, unsubscribe, cancel requests
    clearInterval(this.timerId);
  }

  // ── Error Handling ────────────────────────────────────────────────────
  componentDidCatch(error, info) {
    logError(error, info.componentStack);
  }
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) return <h1>Something went wrong.</h1>;
    return <div>{this.state.data}</div>;
  }
}
```

---

## 25. useEffect

```jsx
import { useEffect, useState } from "react";

// useEffect(callback, dependencyArray)

function Profile({ userId }) {
  const [user, setUser] = useState(null);

  // ── Runs after EVERY render (no dep array — rarely desired) ───────────
  useEffect(() => { console.log("rendered"); });

  // ── Runs ONCE on mount (empty dep array) ──────────────────────────────
  useEffect(() => {
    console.log("mounted");
    return () => console.log("unmounted"); // cleanup on unmount
  }, []);

  // ── Runs when userId changes ───────────────────────────────────────────
  useEffect(() => {
    let cancelled = false; // prevent state update on unmounted component

    async function load() {
      const res  = await fetch(`/api/users/${userId}`);
      const data = await res.json();
      if (!cancelled) setUser(data);
    }
    load();

    return () => { cancelled = true; }; // cleanup cancels stale request
  }, [userId]); // re-runs whenever userId changes

  // ── Common patterns ───────────────────────────────────────────────────
  // Subscriptions
  useEffect(() => {
    const handler = (e) => console.log(e.key);
    window.addEventListener("keydown", handler);
    return () => window.removeEventListener("keydown", handler); // always clean up
  }, []);

  // Timers
  useEffect(() => {
    const id = setInterval(() => setUser(u => ({ ...u })), 1000);
    return () => clearInterval(id);
  }, []);

  return <div>{user?.name}</div>;
}

// ── useLayoutEffect — runs synchronously BEFORE browser paint ─────────────
// Use for DOM measurements that must happen before user sees the paint
import { useLayoutEffect } from "react";
useLayoutEffect(() => {
  const { height } = ref.current.getBoundingClientRect();
  setHeight(height);
}, []);
```

---

## 26. Event Handling

```jsx
// Synthetic Events — React wraps native events; same interface across browsers

function Form() {
  const handleSubmit = (e) => {
    e.preventDefault();            // stop page reload
    console.log("submitted");
  };

  const handleChange = (e) => {
    console.log(e.target.value);   // current input value
    console.log(e.target.name);    // input's name attribute
    console.log(e.target.checked); // for checkboxes
  };

  const handleKeyDown = (e) => {
    if (e.key === "Enter") console.log("Enter pressed");
    if (e.ctrlKey && e.key === "s") console.log("Ctrl+S");
  };

  // Passing extra data to handler — use arrow function wrapper
  const handleDelete = (id) => (e) => {
    e.stopPropagation();
    console.log("delete", id);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} onKeyDown={handleKeyDown} />
      <button onClick={handleDelete(42)}>Delete</button>
      <button onMouseEnter={() => console.log("hover")} type="button">
        Hover me
      </button>
    </form>
  );
}
```

---

## 27. Lists & Keys

```jsx
// Keys help React identify which items changed, added, or removed.
// Keys must be UNIQUE among siblings and STABLE (not index if list reorders).

function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>       {/* ✅ stable id as key */}
          {todo.text}
        </li>
      ))}
    </ul>
  );
}

// ❌ Avoid index as key when list can reorder or have items deleted
todos.map((todo, index) => <li key={index}>{todo.text}</li>);
// (causes bugs with input focus, animations, and reconciliation)

// Rendering nested lists
function NestedList({ categories }) {
  return (
    <ul>
      {categories.map(cat => (
        <li key={cat.id}>
          {cat.name}
          <ul>
            {cat.items.map(item => (
              <li key={item.id}>{item.label}</li>
            ))}
          </ul>
        </li>
      ))}
    </ul>
  );
}
```

---

## 28. Conditional Rendering

```jsx
function Alert({ type, message, isVisible }) {
  // 1. Early return — simplest pattern
  if (!isVisible) return null;

  // 2. Ternary — inline, for two branches
  return (
    <div>
      {type === "success"
        ? <p className="green">{message}</p>
        : <p className="red">{message}</p>
      }

      {/* 3. Logical && — render right side if left is truthy */}
      {message && <span>{message}</span>}
      {/* ⚠️ Avoid: {count && <p>{count}</p>} — renders "0" when count=0
          Fix:   {count > 0 && <p>{count}</p>}  or  {Boolean(count) && ...} */}

      {/* 4. ||  — fallback */}
      {message || "No message"}

      {/* 5. ?? — fallback only for null/undefined */}
      {message ?? "No message"}
    </div>
  );
}

// 6. Object / Map pattern — for many branches (avoids nested ternaries)
const ICONS = {
  success: <CheckIcon />,
  error:   <XIcon />,
  warning: <WarnIcon />,
};
const icon = ICONS[type] ?? <InfoIcon />;
```

---

## 29. Forms & Controlled Inputs

```jsx
import { useState } from "react";

// ── Controlled Component — React state is the single source of truth ───────
function LoginForm() {
  const [values, setValues] = useState({ email: "", password: "" });
  const [errors, setErrors] = useState({});

  const handleChange = ({ target: { name, value } }) => {
    setValues(prev => ({ ...prev, [name]: value }));
    setErrors(prev => ({ ...prev, [name]: "" })); // clear error on change
  };

  const validate = () => {
    const errs = {};
    if (!values.email) errs.email = "Email required";
    if (values.password.length < 6) errs.password = "Min 6 characters";
    return errs;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const errs = validate();
    if (Object.keys(errs).length) { setErrors(errs); return; }
    console.log("Submit:", values);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        type="email"
        value={values.email}
        onChange={handleChange}
        placeholder="Email"
      />
      {errors.email && <span>{errors.email}</span>}

      <input
        name="password"
        type="password"
        value={values.password}
        onChange={handleChange}
      />
      {errors.password && <span>{errors.password}</span>}

      <button type="submit">Login</button>
    </form>
  );
}

// ── Checkbox & Radio ───────────────────────────────────────────────────────
const [checked, setChecked] = useState(false);
<input type="checkbox" checked={checked} onChange={e => setChecked(e.target.checked)} />

// ── Select ────────────────────────────────────────────────────────────────
const [lang, setLang] = useState("js");
<select value={lang} onChange={e => setLang(e.target.value)}>
  <option value="js">JavaScript</option>
  <option value="ts">TypeScript</option>
</select>

// ── Uncontrolled — use ref when you don't need real-time value ─────────────
const inputRef = useRef(null);
<input ref={inputRef} defaultValue="initial" />
// Read on demand:
const value = inputRef.current.value;
```

---

## 30. useRef & useCallback & useMemo

```jsx
import { useRef, useCallback, useMemo, useState } from "react";

// ── useRef — mutable box; persists across renders; NO re-render on change ──
function Timer() {
  const intervalRef = useRef(null);    // store timer ID without causing re-renders
  const inputRef    = useRef(null);    // direct DOM access

  const start = () => {
    intervalRef.current = setInterval(() => console.log("tick"), 1000);
  };
  const stop  = () => clearInterval(intervalRef.current);
  const focus = () => inputRef.current.focus();

  return (
    <>
      <input ref={inputRef} />
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
      <button onClick={focus}>Focus Input</button>
    </>
  );
}

// ── useCallback — memoise a function reference ────────────────────────────
// Without useCallback, a new function reference is created every render,
// causing children wrapped in React.memo to unnecessarily re-render.
function Parent({ items }) {
  const [filter, setFilter] = useState("");

  const handleDelete = useCallback((id) => {
    // Only recreated when `filter` changes
    console.log("delete", id, filter);
  }, [filter]); // dependency array — list values function uses from outer scope

  return <List items={items} onDelete={handleDelete} />;
}

// ── useMemo — memoize an expensive computed VALUE ─────────────────────────
function Dashboard({ orders }) {
  const total = useMemo(() => {
    // Recomputed only when `orders` array changes
    return orders.reduce((sum, o) => sum + o.amount, 0);
  }, [orders]);

  return <p>Total: ₹{total}</p>;
}

// Rule of thumb:
// • useMemo  — expensive calculations, derived data
// • useCallback — stable function refs passed to memoized children
// • Don't overuse — profiling first; premature optimisation has a cost
```

---

## 31. Context API

```jsx
import { createContext, useContext, useState, useMemo } from "react";

// ── 1. Create context ─────────────────────────────────────────────────────
const ThemeContext = createContext({
  theme: "light",
  toggleTheme: () => {}
});

// ── 2. Create Provider component ──────────────────────────────────────────
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  // Memoize value to prevent unnecessary re-renders of consumers
  const value = useMemo(() => ({
    theme,
    toggleTheme: () => setTheme(t => t === "light" ? "dark" : "light")
  }), [theme]);

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

// ── 3. Custom hook for clean consumption ──────────────────────────────────
export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within ThemeProvider");
  return ctx;
}

// ── 4. Consume anywhere in the tree ───────────────────────────────────────
function Header() {
  const { theme, toggleTheme } = useTheme();
  return (
    <header className={theme}>
      <button onClick={toggleTheme}>Toggle Theme</button>
    </header>
  );
}

// ── App setup ─────────────────────────────────────────────────────────────
function App() {
  return (
    <ThemeProvider>
      <Header />
      {/* All descendants can access theme */}
    </ThemeProvider>
  );
}

// When to use Context vs state lifting vs Redux:
// Context: shared global UI state (theme, auth, locale) — low-frequency updates
// Redux: complex state, many interactions, dev tools, middleware needed
// Lifting: simple, few components
```

---

## 32. Custom Hooks

```jsx
// Custom Hook — extract reusable stateful logic
// Rules: must start with "use"; can call other hooks

// ── useLocalStorage ────────────────────────────────────────────────────────
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch { return initialValue; }
  });

  const set = (val) => {
    const toStore = val instanceof Function ? val(value) : val;
    setValue(toStore);
    localStorage.setItem(key, JSON.stringify(toStore));
  };

  return [value, set];
}
// Usage: const [token, setToken] = useLocalStorage("auth_token", null);

// ── useFetch — data fetching with loading/error state ─────────────────────
function useFetch(url) {
  const [state, setState] = useState({ data: null, loading: true, error: null });

  useEffect(() => {
    let cancelled = false;
    setState({ data: null, loading: true, error: null });

    fetch(url)
      .then(r => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json(); })
      .then(data => { if (!cancelled) setState({ data, loading: false, error: null }); })
      .catch(err => { if (!cancelled) setState({ data: null, loading: false, error: err }); });

    return () => { cancelled = true; };
  }, [url]);

  return state;
}
// Usage: const { data, loading, error } = useFetch("/api/users");

// ── useDebounce ────────────────────────────────────────────────────────────
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}
// Usage: const debouncedSearch = useDebounce(searchTerm, 500);

// ── useWindowSize ─────────────────────────────────────────────────────────
function useWindowSize() {
  const [size, setSize] = useState({ width: window.innerWidth, height: window.innerHeight });
  useEffect(() => {
    const onResize = () => setSize({ width: window.innerWidth, height: window.innerHeight });
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);
  return size;
}

// ── usePrevious ────────────────────────────────────────────────────────────
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => { ref.current = value; });
  return ref.current; // returns value from PREVIOUS render
}
```

---

## 33. useReducer

```jsx
import { useReducer } from "react";

// useReducer — alternative to useState for complex state logic
// Pattern: (state, action) => newState  (same as Redux)

// ── Defining the reducer ───────────────────────────────────────────────────
const initialState = { count: 0, step: 1 };

function counterReducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return { ...state, count: state.count + state.step };
    case "DECREMENT":
      return { ...state, count: state.count - state.step };
    case "RESET":
      return initialState;
    case "SET_STEP":
      return { ...state, step: action.payload };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// ── Using in component ────────────────────────────────────────────────────
function Counter() {
  const [state, dispatch] = useReducer(counterReducer, initialState);

  return (
    <div>
      <p>Count: {state.count} | Step: {state.step}</p>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
      <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
      <input
        type="number"
        value={state.step}
        onChange={e => dispatch({ type: "SET_STEP", payload: Number(e.target.value) })}
      />
    </div>
  );
}

// useReducer vs useState:
// useState:   simple values, independent pieces of state
// useReducer: many sub-values, next state depends on previous, complex transitions
```

---

## 34. React Router (v6)

```jsx
import {
  BrowserRouter, Routes, Route, Link, NavLink,
  useNavigate, useParams, useSearchParams,
  useLocation, Outlet, Navigate
} from "react-router-dom";

// ── Setup ──────────────────────────────────────────────────────────────────
function App() {
  return (
    <BrowserRouter>
      <Nav />
      <Routes>
        <Route path="/"          element={<Home />} />
        <Route path="/about"     element={<About />} />
        <Route path="/users"     element={<Layout />}>            {/* nested */}
          <Route index           element={<UserList />} />        {/* /users */}
          <Route path=":id"      element={<UserDetail />} />      {/* /users/42 */}
          <Route path="new"      element={<NewUser />} />         {/* /users/new */}
        </Route>
        <Route path="/dashboard" element={<ProtectedRoute><Dashboard /></ProtectedRoute>} />
        <Route path="*"          element={<NotFound />} />        {/* catch-all */}
      </Routes>
    </BrowserRouter>
  );
}

// ── Layout with Outlet ────────────────────────────────────────────────────
function Layout() {
  return (
    <div>
      <h1>Users Section</h1>
      <Outlet /> {/* renders matched child route */}
    </div>
  );
}

// ── Navigation ────────────────────────────────────────────────────────────
function Nav() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <NavLink to="/about" className={({ isActive }) => isActive ? "active" : ""}>
        About
      </NavLink>
    </nav>
  );
}

// ── Route params ──────────────────────────────────────────────────────────
function UserDetail() {
  const { id } = useParams();             // /users/42 → id = "42"
  return <p>User ID: {id}</p>;
}

// ── Query params ──────────────────────────────────────────────────────────
function Search() {
  const [params, setParams] = useSearchParams();
  const query = params.get("q") ?? "";    // /search?q=react
  return <input value={query} onChange={e => setParams({ q: e.target.value })} />;
}

// ── Programmatic navigation ───────────────────────────────────────────────
function LoginForm() {
  const navigate = useNavigate();
  const handleLogin = async () => {
    await login();
    navigate("/dashboard", { replace: true }); // replace: no back to login
    navigate(-1);                               // go back
  };
}

// ── Protected route ───────────────────────────────────────────────────────
function ProtectedRoute({ children }) {
  const { isAuthenticated } = useAuth();
  return isAuthenticated
    ? children
    : <Navigate to="/login" replace />;
}

// ── Location state ────────────────────────────────────────────────────────
const location = useLocation();
navigate("/login", { state: { from: location.pathname } });
// In login page: const from = location.state?.from ?? "/";
```

---

## 35. Redux Toolkit

```jsx
// Redux Toolkit (RTK) — official, opinionated, batteries-included Redux
// npm install @reduxjs/toolkit react-redux

import { createSlice, configureStore, createAsyncThunk } from "@reduxjs/toolkit";
import { Provider, useSelector, useDispatch } from "react-redux";

// ── 1. Create a Slice (reducer + actions in one place) ────────────────────
const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0, status: "idle" },
  reducers: {
    // Actions auto-created from reducer names
    increment:      state => { state.value += 1; }, // Immer allows "mutation"
    decrement:      state => { state.value -= 1; },
    incrementByAmount: (state, action) => { state.value += action.payload; }
  },
  extraReducers: (builder) => {
    // Handle async thunk lifecycle actions
    builder
      .addCase(fetchCount.pending,   state => { state.status = "loading"; })
      .addCase(fetchCount.fulfilled, (state, action) => {
        state.status = "idle";
        state.value  = action.payload;
      })
      .addCase(fetchCount.rejected,  state => { state.status = "failed"; });
  }
});

// ── 2. Async Thunk ─────────────────────────────────────────────────────────
const fetchCount = createAsyncThunk("counter/fetchCount", async (amount) => {
  const res = await fetch(`/api/count?amount=${amount}`);
  return (await res.json()).data;
});

// ── 3. Export actions and reducer ─────────────────────────────────────────
export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export const counterReducer = counterSlice.reducer;

// ── 4. Configure Store ────────────────────────────────────────────────────
const store = configureStore({
  reducer: {
    counter: counterReducer,
    // auth: authReducer,  (combine multiple slices)
  }
});

// ── 5. Provide store to app ────────────────────────────────────────────────
function App() {
  return (
    <Provider store={store}>
      <Counter />
    </Provider>
  );
}

// ── 6. Use in component ────────────────────────────────────────────────────
function Counter() {
  // useSelector — subscribe to slice of state (re-renders when selected value changes)
  const count  = useSelector(state => state.counter.value);
  const status = useSelector(state => state.counter.status);
  const dispatch = useDispatch();

  return (
    <div>
      <p>{status === "loading" ? "Loading..." : count}</p>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
      <button onClick={() => dispatch(fetchCount(1))}>Fetch</button>
    </div>
  );
}

// ── Selectors — memoized with createSelector ──────────────────────────────
import { createSelector } from "@reduxjs/toolkit";
const selectTotal = createSelector(
  state => state.cart.items,
  (items) => items.reduce((sum, i) => sum + i.price * i.qty, 0)
);
const total = useSelector(selectTotal);
```

---

## 36. Performance Optimization

```jsx
import { memo, useMemo, useCallback, lazy, Suspense, startTransition } from "react";

// ── React.memo — skip re-render if props unchanged ────────────────────────
const ExpensiveChild = memo(function ExpensiveChild({ value, onClick }) {
  console.log("rendered");
  return <div onClick={onClick}>{value}</div>;
});
// Custom comparison (for deep equality)
const MemoChild = memo(Child, (prev, next) => prev.id === next.id);

// ── Code Splitting with lazy + Suspense ────────────────────────────────────
const Dashboard = lazy(() => import("./pages/Dashboard"));
function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Dashboard />
    </Suspense>
  );
}

// ── startTransition — mark updates as non-urgent (keep UI responsive) ──────
import { useState, startTransition } from "react";
function Search() {
  const [input, setInput]   = useState("");
  const [results, setResults] = useState([]);

  const handleChange = (e) => {
    setInput(e.target.value); // urgent: update input immediately
    startTransition(() => {
      setResults(heavyFilter(e.target.value)); // non-urgent: can be interrupted
    });
  };
}

// ── useTransition — with isPending flag ───────────────────────────────────
import { useTransition } from "react";
const [isPending, startTransition] = useTransition();
<button disabled={isPending} onClick={() => startTransition(() => navigate("/heavy"))}>
  {isPending ? "Loading…" : "Go"}
</button>

// ── useDeferredValue — defer fast-changing value ───────────────────────────
import { useDeferredValue } from "react";
const deferred = useDeferredValue(searchQuery);
// Use `deferred` in expensive filter; UI stays responsive to typing

// ── Virtual lists — for large lists (react-window) ────────────────────────
import { FixedSizeList } from "react-window";
<FixedSizeList height={400} itemCount={10000} itemSize={50} width="100%">
  {({ index, style }) => (
    <div style={style}>Row {index}</div>  // only visible rows rendered
  )}
</FixedSizeList>

// ── Keys — ensure stable keys to avoid reconciliation issues ──────────────
// See section 27

// ── Avoid in renders ──────────────────────────────────────────────────────
// ❌ Creating objects/arrays inline (new reference every render → memo breaks)
<Child config={{ size: 10 }} /> // new object every render
// ✅ Memoize or lift out of component
const config = useMemo(() => ({ size: 10 }), []);
<Child config={config} />
```

---

## 37. Error Boundaries

```jsx
// Error Boundaries are CLASS COMPONENTS that catch JS errors in child tree
// They catch: render errors, lifecycle errors, constructor errors
// They do NOT catch: async errors, event handlers, errors in the boundary itself

class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };

  // Called during render phase — update state to show fallback UI
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  // Called after render — log the error
  componentDidCatch(error, info) {
    console.error("Error:", error);
    console.error("Component stack:", info.componentStack);
    // logToSentry(error, info);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? <h2>Something went wrong.</h2>;
    }
    return this.props.children;
  }
}

// Usage — wrap parts of UI that might fail
function App() {
  return (
    <ErrorBoundary fallback={<p>Could not load comments.</p>}>
      <Comments />
    </ErrorBoundary>
  );
}

// React 19 / react-error-boundary library — functional-friendly
import { ErrorBoundary } from "react-error-boundary";
<ErrorBoundary
  FallbackComponent={({ error, resetErrorBoundary }) => (
    <div>
      <p>Error: {error.message}</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  )}
  onError={(e, info) => logError(e, info)}
>
  <App />
</ErrorBoundary>
```

---

## 38. Portals & Fragments

```jsx
import { createPortal, Fragment } from "react";

// ── Portals — render child into a different DOM node ──────────────────────
// Use for: modals, tooltips, dropdowns that must escape overflow:hidden/z-index

function Modal({ isOpen, onClose, children }) {
  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={e => e.stopPropagation()}>
        {children}
        <button onClick={onClose}>Close</button>
      </div>
    </div>,
    document.getElementById("modal-root") // renders here in DOM
    // (add <div id="modal-root"></div> to index.html)
  );
}

// Portals still behave as React children — context, events still work normally

// ── Fragments — group elements without extra DOM nodes ────────────────────
// Short syntax:
function List() {
  return (
    <>
      <dt>Term</dt>
      <dd>Definition</dd>
    </>
  );
}

// Long syntax with key (required in map):
function DescriptionList({ items }) {
  return (
    <dl>
      {items.map(item => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.desc}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

---

## 39. TypeScript with React

```tsx
// ── Typing props ───────────────────────────────────────────────────────────
interface UserCardProps {
  name: string;
  age?: number;                        // optional
  role: "admin" | "user" | "guest";   // union type
  onDelete: (id: number) => void;
  children: React.ReactNode;
}

function UserCard({ name, age = 18, role, onDelete, children }: UserCardProps) {
  return (
    <div>
      <h2>{name} ({role})</h2>
      {children}
      <button onClick={() => onDelete(1)}>Delete</button>
    </div>
  );
}

// ── Typing useState ────────────────────────────────────────────────────────
const [user, setUser]   = useState<User | null>(null);
const [count, setCount] = useState<number>(0);

// ── Typing useRef ──────────────────────────────────────────────────────────
const inputRef = useRef<HTMLInputElement>(null);
inputRef.current?.focus(); // optional chain needed (could be null before mount)

// ── Typing events ─────────────────────────────────────────────────────────
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};
const handleClick  = (e: React.MouseEvent<HTMLButtonElement>) => {};
const handleKey    = (e: React.KeyboardEvent<HTMLInputElement>) => {};

// ── Typing useContext ──────────────────────────────────────────────────────
interface ThemeContextType { theme: "light" | "dark"; toggle: () => void; }
const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

// ── Typing custom hooks ────────────────────────────────────────────────────
function useFetch<T>(url: string): { data: T | null; loading: boolean; error: Error | null } {
  const [state, setState] = useState<{ data: T | null; loading: boolean; error: Error | null }>
    ({ data: null, loading: true, error: null });
  // ...effect
  return state;
}

// ── Typing generic components ──────────────────────────────────────────────
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}
function List<T extends { id: number }>({ items, renderItem }: ListProps<T>) {
  return <ul>{items.map(item => <li key={item.id}>{renderItem(item)}</li>)}</ul>;
}

// ── Common React types ─────────────────────────────────────────────────────
// React.ReactNode     — anything renderable (JSX, string, null, array)
// React.ReactElement  — only JSX element (not string/null)
// React.FC<Props>     — function component type (use sparingly; has implicit children in old versions)
// React.Ref<T>        — ref type
// React.CSSProperties — inline style object type
```

---

## 40. Testing Patterns

```jsx
// Stack: Jest + React Testing Library (RTL)
// npm install -D @testing-library/react @testing-library/user-event @testing-library/jest-dom

import { render, screen, fireEvent, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import "@testing-library/jest-dom";
import { Counter } from "./Counter";

// ── Basic render + query ───────────────────────────────────────────────────
test("renders counter with initial value", () => {
  render(<Counter initialCount={5} />);
  expect(screen.getByText("5")).toBeInTheDocument();
  expect(screen.getByRole("button", { name: /increment/i })).toBeEnabled();
});

// ── User interactions ──────────────────────────────────────────────────────
test("increments count on click", async () => {
  const user = userEvent.setup();
  render(<Counter />);
  await user.click(screen.getByRole("button", { name: /\+/i }));
  expect(screen.getByText("1")).toBeInTheDocument();
});

// ── Async testing ──────────────────────────────────────────────────────────
test("loads and displays user", async () => {
  // Mock fetch
  global.fetch = jest.fn().mockResolvedValue({
    ok: true,
    json: async () => ({ name: "Ritesh" })
  });

  render(<UserProfile userId={1} />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();

  await waitFor(() => {
    expect(screen.getByText("Ritesh")).toBeInTheDocument();
  });
});

// ── Queries cheatsheet ────────────────────────────────────────────────────
// getBy*    — throws if not found (1 match expected)
// queryBy*  — returns null if not found (optional presence check)
// findBy*   — async, returns Promise (waits for element to appear)
// getAllBy* / queryAllBy* / findAllBy* — for multiple elements

// Priority order (RTL guidance — query as user would):
// getByRole > getByLabelText > getByPlaceholderText > getByText > getByTestId

// ── Testing forms ──────────────────────────────────────────────────────────
test("submits form with correct values", async () => {
  const handleSubmit = jest.fn();
  const user = userEvent.setup();

  render(<LoginForm onSubmit={handleSubmit} />);
  await user.type(screen.getByLabelText(/email/i), "test@test.com");
  await user.type(screen.getByLabelText(/password/i), "secret123");
  await user.click(screen.getByRole("button", { name: /login/i }));

  expect(handleSubmit).toHaveBeenCalledWith({
    email: "test@test.com",
    password: "secret123"
  });
});

// ── Custom hook testing with renderHook ────────────────────────────────────
import { renderHook, act } from "@testing-library/react";
import { useCounter } from "./useCounter";

test("useCounter increments", () => {
  const { result } = renderHook(() => useCounter(0));
  act(() => { result.current.increment(); });
  expect(result.current.count).toBe(1);
});

// ── Mock modules ───────────────────────────────────────────────────────────
jest.mock("./api", () => ({
  fetchUser: jest.fn().mockResolvedValue({ id: 1, name: "Ritesh" })
}));
```

---

## Quick Reference: Hook Rules

| Hook | Purpose | Re-renders? |
|------|---------|------------|
| `useState` | Local state | Yes (on setState) |
| `useEffect` | Side effects, lifecycle | No |
| `useRef` | DOM ref / mutable value | No |
| `useCallback` | Memoize function | No |
| `useMemo` | Memoize value | No |
| `useContext` | Read context | Yes (on context change) |
| `useReducer` | Complex state | Yes (on dispatch) |
| `useLayoutEffect` | DOM measurement pre-paint | No |
| `useTransition` | Mark non-urgent updates | No |
| `useDeferredValue` | Defer a value | No |

---

## Quick Reference: Common Interview Patterns

```js
// ── Flatten nested array ───────────────────────────────────────────────────
const flatten = arr => arr.flat(Infinity);

// ── Deep clone ────────────────────────────────────────────────────────────
const clone = obj => JSON.parse(JSON.stringify(obj)); // simple (loses functions/dates)
const deep  = structuredClone(obj);                   // modern (handles more types)

// ── Check if array ────────────────────────────────────────────────────────
Array.isArray([]); // true

// ── Remove duplicates ─────────────────────────────────────────────────────
[...new Set([1,2,2,3])]; // [1,2,3]

// ── Group by ──────────────────────────────────────────────────────────────
const groupBy = (arr, key) =>
  arr.reduce((acc, item) => {
    (acc[item[key]] ??= []).push(item);
    return acc;
  }, {});

// ── Chunk array ───────────────────────────────────────────────────────────
const chunk = (arr, size) =>
  Array.from({ length: Math.ceil(arr.length / size) }, (_, i) =>
    arr.slice(i * size, i * size + size));

// ── Deep equal (simple) ───────────────────────────────────────────────────
const deepEqual = (a, b) => JSON.stringify(a) === JSON.stringify(b);

// ── Flatten object ────────────────────────────────────────────────────────
function flattenObject(obj, prefix = "") {
  return Object.entries(obj).reduce((acc, [k, v]) => {
    const key = prefix ? `${prefix}.${k}` : k;
    return v && typeof v === "object" && !Array.isArray(v)
      ? { ...acc, ...flattenObject(v, key) }
      : { ...acc, [key]: v };
  }, {});
}

// ── Promise.all from scratch ───────────────────────────────────────────────
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let settled = 0;
    if (!promises.length) return resolve([]);
    promises.forEach((p, i) => {
      Promise.resolve(p)
        .then(val => {
          results[i] = val;
          if (++settled === promises.length) resolve(results);
        })
        .catch(reject);
    });
  });
}
```

---

*Last updated: May 2026 | Covers: ES2022, React 18/19, React Router v6, Redux Toolkit 2.x*
