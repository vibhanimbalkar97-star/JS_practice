Aajkal interviews mein jab interviewer bolta hai **"Your core JavaScript concepts and basics should be clear"**, iska meaning hai:

Interviewer sirf ye check nahi kar raha ki tumhe JavaScript syntax yaad hai ya tum code likh sakti ho. Woh check kar raha hai ki:

1. Tumhe JavaScript internally kaise work karti hai, ye samajh hai ya nahi.
2. Tum kisi concept ko apne words mein explain kar sakti ho ya nahi.
3. Tumhe pata hai ki particular concept kab aur kyun use karna hai.
4. Tum practical coding problems solve kar sakti ho ya nahi.
5. Agar code ka output poocha jaye, toh tum logically predict kar sakti ho ya nahi.

**Simple example:**

Agar interviewer poochta hai:

"What is a closure in JavaScript?"

Sirf definition bolna enough nahi hai. Woh expect karta hai ki tum explain karo:

- Closure kya hai?
- Closure kaise work karta hai?
- Kab use hota hai?
- Real-world example kya hai?
- Ek chhota code example likh sakti ho?

Yahi hota hai core concept understanding.

# **1. JavaScript mein core concepts kaunse hain?**

Main tumhe examples ke saath explain karti hoon ki interviewer kya check karta hai.

## **A. Variables and Data Types**

Basic foundation

Interviewer questions:

- What is the difference between `var`, `let`, and `const`?
- What are primitive and non-primitive data types?
- What is the difference between `null` and `undefined`?
- What is dynamic typing?
- What is type coercion?

**Example:**

```
let a = 10;
let b = "10";

console.log(a == b);  // true
console.log(a === b); // false
```

Interviewer may ask:

1. Why is the first result true?
2. Why is the second result false?
3. What is the difference between `==` and `===`?
4. Which one should you prefer and why?

They are checking whether you understand JavaScript's type conversion and comparison.

## **B. Scope and Hoisting**

Very important

Questions:

- What is global scope?
- What is function scope?
- What is block scope?
- What is hoisting?
- What is the Temporal Dead Zone (TDZ)?
- Difference between `var`, `let`, and `const` in hoisting?

**Example:**

```
console.log(a);
var a = 10;
```

Output:

```
undefined
```

Why?

Because the `var` declaration is hoisted and initialized with `undefined`.

Now:

```
console.log(a);
let a = 10;
```

Output: ReferenceError.

Why?

Because `let` is hoisted but cannot be accessed before initialization. This period is called TDZ.

Interviewer checks whether you understand what happens behind the scenes.

## **C. Functions**

Very important

Questions:

- What is a function?
- Function declaration vs function expression?
- What is an arrow function?
- What is a callback function?
- What is a higher-order function?
- What is a closure?
- What is the difference between `call()`, `apply()`, and `bind()`?
- What is `this` in JavaScript?

**Example: Callback function**

```
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

function sayBye() {
    console.log("Goodbye");
}

greet("Vibha", sayBye);
```

Output:

```
Hello Vibha
Goodbye
```

Interviewer may ask:

- Why are we passing `sayBye` without parentheses?
- What is a callback?
- Where do you use callbacks in real projects?

This is important because callbacks are used in event handling, asynchronous operations and array methods.

## **D. Arrays and Objects**

Practical coding

Questions:

- Difference between array and object?
- Difference between `map()`, `filter()`, and `reduce()`?
- Difference between `forEach()` and `map()`?
- What is destructuring?
- What is the spread operator?
- What is the rest operator?
- What is shallow copy vs deep copy?
- How do you remove duplicates from an array?

**Example:**

```
const numbers = [1, 2, 3, 4, 5];

const result = numbers.filter(num => num > 2);

console.log(result);
```

Output:

```
[3, 4, 5]
```

Interviewer may ask:

- Why did you use `filter()`?
- What does it return?
- Does it modify the original array?
- Can you achieve the same result using `forEach()`?

They are checking whether you understand when and why to use a method, not just its syntax.

## **E. Asynchronous JavaScript**

Extremely important for interviews

This is one of the most important areas, especially for React and MERN developers.

Questions:

- What is synchronous and asynchronous JavaScript?
- What is a Promise?
- What are Promise states?
- What is async/await?
- What is the difference between `.then()` and `async/await`?
- What is Promise chaining?
- What is `Promise.all()`?
- How do you handle API errors?
- What is the Event Loop?

**Example:**

```
console.log("Start");

setTimeout(() => {
    console.log("Middle");
}, 0);

console.log("End");
```

Output:

```
Start
End
Middle
```

Interviewer may ask:

1. Why does Middle print last even though timeout is 0?
2. What is the Call Stack?
3. What is the Callback Queue?
4. What is the Event Loop?
5. What is the difference between Microtask Queue and Macrotask Queue?

You should understand how JavaScript handles asynchronous operations.

## **F. DOM and Event Handling**

Questions:

- What is DOM?
- How do you select an HTML element using JavaScript?
- What is event bubbling?
- What is event capturing?
- What is event delegation?
- What is `preventDefault()`?
- What is `stopPropagation()`?
- What is the difference between `addEventListener()` and inline events?

**Example:**

```
document
    .getElementById("btn")
    .addEventListener("click", function () {
        console.log("Button clicked");
    });
```

Interviewer may ask:

Why do we use `addEventListener()` instead of directly writing `onclick`?

They want to know whether you understand browser events.

## **G. Objects and Prototypes**

Questions:

- What is an object in JavaScript?
- What is a prototype?
- What is prototypal inheritance?
- What is the `this` keyword?
- What is the difference between `Object.freeze()` and `Object.seal()`?
- What is the difference between class and constructor function?

**Example:**

```
const user = {
    name: "Vibha",
    greet() {
        console.log(this.name);
    }
};

user.greet();
```

Output:

```
Vibha
```

Why?

Because here `this` refers to the object that calls the method.

# **2. What practical coding questions do interviewers ask?**

Core concepts are not limited to theoretical questions. They also give small coding problems.

These are examples you should practise:

| Topic                  | Interview coding question       |
| ---------------------- | ------------------------------- |
| Strings                | Reverse a string                |
| Strings                | Check palindrome                |
| Arrays                 | Find duplicate elements         |
| Arrays                 | Remove duplicates               |
| Arrays                 | Find second-largest number      |
| Arrays                 | Find maximum and minimum        |
| Objects                | Count character frequency       |
| Functions              | Implement a closure counter     |
| Higher-order functions | Implement map/filter logic      |
| Async JS               | Handle multiple promises        |
| Logic                  | Find missing number in an array |

**Example: Remove duplicates**

```
const arr = [1, 2, 2, 3, 4, 4, 5];

const unique = [...new Set(arr)];

console.log(unique);
```

Output:

```
[1, 2, 3, 4, 5]
```

Possible follow-up questions:

- What is `Set`?
- Why does Set remove duplicates?
- What does the spread operator do?
- Can you solve this without using Set?

This is how one basic question becomes multiple interview questions.

# **3. What do interviewers expect from a 3.8-year experienced developer?**

For your experience level, interviewers generally expect more than basic definitions.

They may connect JavaScript concepts with your React/MERN project experience.

For example:

| Interview question                         | What they are checking           |
| ------------------------------------------ | -------------------------------- |
| How does React handle state updates?       | JavaScript + React understanding |
| How do you handle API calls?               | Promises, async/await            |
| How do you prevent unnecessary re-renders? | React optimization               |
| How does closure work in React hooks?      | Closures                         |
| How do you manage shared data?             | Objects, state, Context/Redux    |
| How do you handle errors in API calls?     | try/catch, error handling        |
| How do you copy nested objects?            | Shallow vs deep copy             |
| How does JavaScript execute code?          | Execution context, Event Loop    |

They may also ask you to explain how you used these concepts in your own projects.

For example:

**Question:** How do you handle an API call in your React application?

A good answer should cover:

1. I use Axios to make API requests.
2. I use async/await to handle asynchronous operations.
3. I use try/catch for error handling.
4. I update the component state based on the response.
5. I handle loading and error states.

This demonstrates practical understanding.

# **4. Your JavaScript interview preparation roadmap**

I would recommend preparing in this order:

## **JavaScript Core Concepts Checklist**

Follow this order for interview preparation.

**Your progress**

# **0/42**

**1. Foundation**

var, let, const

Data types and type coercion

\== vs ===

Scope and hoisting

TDZ

**2. Functions**

Function declaration and expression

Arrow functions

Callback functions

Higher-order functions

Closures

this, call, apply, bind

**3. Arrays and Objects**

map, filter, reduce, forEach

find, some, every

Spread and rest operators

Destructuring

Shallow copy and deep copy

Object and array methods

**4. JavaScript Internals**

Execution context

Call stack

Hoisting

Event loop

Microtask and macrotask queue

Prototypes and inheritance

**5. Asynchronous JavaScript**

Synchronous vs asynchronous

Promises and their states

Promise chaining

async/await

Promise.all, race, allSettled

Error handling

**6. Browser and ES6+**

DOM manipulation

Event bubbling and capturing

Event delegation

LocalStorage and SessionStorage

ES6 features

Modules: import and export

**7. Coding Practice**

Reverse string and palindrome

Array duplicates

Second-largest number

Character frequency

Flatten an array

Missing number

Sorting and searching

# **5. How should you prepare each topic?**

Follow this simple five-step approach:

1. **What:** What is this concept?
2. **Why:** Why do we need it?
3. **How:** How does it work internally?
4. **Example:** Write a practical code example and predict its output.
5. **Real-world use:** Where have you used it in your React/MERN projects?

For example, when studying `Promise`, don't just memorize its definition. Write code using `.then()`, `.catch()`, `async/await`, and `Promise.all()`.

## **One important thing: Let's test your actual core JavaScript understanding.**

I'll suggest that we prepare JavaScript in an interview-style manner, one topic at a time.

**Your first interview question:**

```
console.log(a);

var a = 10;

console.log(a);
```

What will be the output?

**Choose your answer:**

A. 10, 10

B. undefined, 10

C. ReferenceError, 10

D. undefined, undefined

Check answer



We can use this approach for your complete JavaScript preparation: **concept explanation → code example → output-based questions → tricky follow-ups → practical interview questions.** This will help you build actual understanding instead of memorizing answers.