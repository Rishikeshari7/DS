### 📚 JavaScript Interview Questions

# 1. Is JavaScript compiled or interpreted?
>> `JavaScript is primarily an interpreted language, but modern JavaScript engines use Just-In-Time (JIT) compilation to improve performance`.

# 2. How many ways an HTML element can be accessed in JavaScript code? 
>> `getElementById, getElementsByClassName, getElementsByTagName, querySelector, querySelectorAll`.

# 3. What’s the difference between var, let, and const
>>
`var: global scope and allows re-declaration and updates within the same scope.`
`let: block scope, allowing updates but not re-declaration within the same block.`
`const: block-scoped variables that cannot be re-declaration and reassigned after their initial assignment.`

# 4. Hoisting in JavaScript
>> `Hoisting is a JavaScript mechanism where variable and function declarations are moved to the top of code before run, so it can be used before they are declared in the code, but their is a catch with let and const, this is called Temporal Dead Zone(TDZ)`

# 5. Temporal Dead Zone (TDZ)
>> `The Temporal Dead Zone (TDZ) is a behavior in JavaScript where variables declared with let and const cannot be accessed before their declaration, leading to a ReferenceError if attempted.`

<!--  TDZ example -->
```js   
console.log(x);            // ReferenceError (x in TDZ)
let x = 10;

console.log(y);            // undefined (var is initialized at hoist time)
var y = 10;
```

# 6. What the difference between Lexical and Dynamic Scoping?
>> `The inner function looks up variables in the outer function where it was defined.`
>> `Dynamic scoping, looks up the call stack to find the variable's value.`
[ `In other words, when a function needs a variable, it checks the function that called it, then the function that called that one, and so on — until it finds a matching variable.`

```js
Global: x = 10

function foo() {
    print(x)  // x is not defined inside foo
}

function bar() {
    x = 20
    foo()      // foo is called here
}

bar()
```
* Lexical scoping (JS): foo() sees x = 10 because it looks where foo was defined (global scope).
* Dynamic scoping: foo() sees x = 20 because foo was called by bar, and bar has x.


# 7. What is Coercion?
>> `Coercion is the process of converting a value from one type to another,when an operation expects a different type`

```js
console.log(5 + "5");    // "55" (number to string)
console.log(5 * "5");    // 25 (string to number)
```

# 8. Nullish Coalescing (??)
>> `Returns a if it is not null nor undefined, otherwise returns b.`
```js
let result = a ?? b;
```

# 9. Write a JavaScript code for adding new elements dynamically.

```js
<button onclick="create()">
        Click Here!
</button>

function create() {
let newDiv = document.createElement("div");
newDiv.innerHTML = "<span>Hello, World!</span>";
document.body.appendChild(newDiv);
}
```


# 10. What is the difference between null and undefined in JavaScript?
>> `undefined: a variable that has been declared but not assigned a value.`
[   `A primitive value automatically assigned`
\\Note: 
“JavaScript has 7 primitive data types: String, Number, Boolean, Null, Undefined, Symbol, and BigInt.”
>> `null: an assignment value that represents no value or no object.`
[   `A primitive value that you assign intentionally to represent: "no value", "empty", or "non-existent"`


# 11. What are closures in JavaScript?
>> `A closure is a function that retains access to its lexical scope, even when the function is executed outside that scope.`
[ `A closure retains the values of variabe declared in outer function even after the outer function has finished executing.`
[ Basically A closure happens when an inner function remembers the variables of its outer function even after the outer function has finished execution.
```js
function outer() {
    let count = 0; // variable in outer function

    function inner() {
        count++;
        console.log(count);
    }

    return inner;
}

const counter = outer();
counter(); // 1
counter(); // 2
counter(); // 3
```
* HERE :
* The outer function runs
* Inside outer(), let count = 0 is created in memory.
* The inner() function is defined, but not called yet.
* The outer() function returns the inner function itself.
* So counter now holds the inner function.
* counter(); // actually calls inner()

\\ Real Life Use: We can design a wallet system, 
```js
function createBankAccount() {
  let balance = 1000; // private

  return {
    deposit(amount) {
      balance += amount;
    },
    getBalance() {
      return balance;
    }
  };
}

const acc = createBankAccount();
console.log(acc.getBalance()); // 1000
acc.deposit(500);
console.log(acc.getBalance()); // 1500

```

# 12. Is   JavaScript statically typed or dynamically typed?
>> `JavaScript is a dynamically typed language, meaning variable types are determined at runtime and can change, we don’t have to tell JavaScript what kind of data (number, text, true/false, etc.) a variable will hold when you create it`.

# 13. What is this keyword in JavaScript?
>> `Refers to the object that is currently executing the code. And access properties and methods of that object.`

```js
const obj = {
    name: "Rishi",
    greet() {
        console.log(this.name);
    }
};
obj.greet(); // "Rishi"
```

# 14. What is the difference between ViewState and SessionState?
>> `ViewState: Used to preserve page-specific data. Data is stored in a hidden field (<input type="hidden">) on the page itself.`
>> `SessionState: Stores user-specific data for the entire session, across multiple pages. Data is stored on the server and is unique to each user session.`


# 15. What is Event Loop in JavaScript?
>> `Event loop is a mechanism in JavaScript that allows non-blocking, asynchronous behavior — even though JavaScript is single-threaded.`
Main Components:
1. [Call Stack -> Where JavaScript executes functions one by one.
2. [Web APIs   -> Handles asynchronous operations (e.g., setTimeout, fetch).
3. [Callback Queue -> Queue for functions that are ready to run after async operations.( Holds callbacks ready to be executed )
4. [Microtask Queue –> Queue for higher priority tasks like Promise .then() callbacks.
5. [Event Loop -> Checks if the call stack is empty, then pushes tasks from the queue.


# 16. What are Promises in JavaScript?
>> `A Promise is an object representing the completion or failure of an asynchronous operation.`
>> `A Promise has 3 states: pending, fulfilled, or rejected.`
>> `Promises solve this problem of callback hell.`
[ Note: Good for simple async chains.
```js
let promise = new Promise((resolve, reject) => {

    let success = true; 
    if (success) {
        resolve("Operation successful");
    } else {
        reject("Operation failed");
    }
});
promise.then((message) => {
    console.log(message); // "Operation successful"
}).catch((error) => {
    console.error(error); // "Operation failed"
});
```


# 17. What is Callback and Callback Hell?
>> `A callback is a function passed into another function as an argument and is executed after some operation is completed.`
>> `Callback Hell refers to a situation where multiple nested callbacks make the code hard to read and maintain.`
* To Avoid Callback Hell: 1.Use Promises , 2.Use Async/Await
```js
function greet(name) {
  console.log("Hello " + name);
}

function processUserInput(callback) {
  let name = "Rishi";
  callback(name); // executes the passed function
}

processUserInput(greet); // Hello Rishi
```


# 18. What is Currying in JavaScript?
>>`Currying is a technique in JavaScript where a function takes multiple arguments one at a time, instead of all at once.`
`Each call returns a new function that accepts the next argument.`

>>`Currying is a technique in JavaScript (and functional programming) where a function that takes multiple arguments is transformed into a series of nested functions, each taking one argument at a time.`

```js
function add(a) {
    return function(b) {
        return a + b;
    }
}

const addTwo = add(2); // preset first argument
console.log(addTwo(3)); // 5
console.log(addTwo(5)); // 7
// or
console.log(add(2)(3)); // 5
```
# 19. What are Higher-Order Functions in JavaScript?
>> 
```diff
- A Higher-Order Function is a function that either:`
+ 1. Takes one or more functions as arguments, or
+ 2. Returns a function as its result.
```
* For example, map() and filter()


# 20. What is called Variable typing in JavaScript?
>>`variable used to store a number and using that same variable to assign a “string”. `
Geeks = 42;
Geeks = "GeeksforGeeks";

# 21. What is Memoization in JavaScript?
>>`Memoization is an optimization technique used to cache the results of expensive function calls so that the next time the function is called with the same arguments, it returns the cached result instead of recomputing.`

# 22. What is Event Delegation in JavaScript?
>> `Event delegation is a technique of attaching a single event listener to a parent element instead of attaching listeners to multiple child elements.`
[Note: Even if new buttons are added dynamically later, the listener still works:

# 23. Stop Propagation in JavaScript?
>> `To prevent parent element's event handlers from executing when a child element is clicked.`

```js
<div id="parent" style="padding: 20px; background: lightblue;">
  Parent
  <button id="child">Child</button>
</div>

<script>
const parent = document.getElementById("parent");
const child = document.getElementById("child");

parent.addEventListener("click", () => {
  console.log("Parent clicked!");
});

child.addEventListener("click", (e) => {
  console.log("Child clicked!");
  e.stopPropagation(); // Stop the event from reaching parent (It stops event bubbling)
});
</script>

```

# 24. What is Debouncing in JavaScript?
>> `Debouncing is a programming technique used to limit the rate at which a function is call/executed.`
`Debounce: waits for pause → executes once.` (Function runs once after the event stops firing.)

# 25. What is Throttling in JavaScript?
>> `Throttling is a programming technique used to ensure that a function is not called more than once in a specified period of time.`
[ `It limits the number of times a function can be executed over time, regardless of how many times it is triggered.`

# 26. What is Event Bubbling in JavaScript?
>>`Event bubbling is the process where an event starts from the innermost element (target) and propagates up to its ancestors in the DOM tree.`

# 27. What is difference between shallow copy and deep copy?
>> `A shallow copy creates a new object, but copies only the top-level properties.`
`If the original object contains nested objects or arrays, their references are copied, not the actual values — so both objects share the same nested data., means if we change the value of nested objects in copied object it will also reflect in original object.`
[ we use spred operator or Object.assign() for shallow copy.

>> `Deep copy creates a new object that is a copy of the original object, along with all nested objects, ensuring that changes to the nested objects do not affect the original object.`
[ we use JSON.parse(JSON.stringify(obj)) or structuredClone() for deep copy.


[Eg: `https://www.youtube.com/shorts/t4a7XHqk6Gw`


# 28. What is Middleware in JavaScript?
>> `Middleware is a function that sits between the request and response cycle in web applications, processing requests before they reach the final handler and responses before they are sent to the client.`
>> `Middleware are functions that run before your route handlers and help in processing the request.`

# 29. What is Prototype in JavaScript?
>> `A prototype is an object from which other objects inherit properties and methods in JavaScript.`
```js
function Person(name) {
    this.name = name;
}
Person.prototype.greet = function() {
    console.log("Hello, " + this.name);
};
const alice = new Person("Alice");
alice.greet(); // "Hello, Alice"    
```

# 30. What is difference between Object.freeze() and Object.seal() and Const in js ?
>> Object.freeze(): `Object.freeze() makes the object fully immutable. You cannot add, delete, or modify properties.`
```js
const person = { name: "Rishi" };
person.name = "Vishal";      // ✔ Allowed
person.age = 21;             // ✔ Allowed
console.log(person);         // { name: "Vishal", age: 21 }
```

>>Object.seal(): `Object.seal() stops adding or deleting properties. But it still allows modifying existing properties.`
```js
const user = { name: "Rishi" };
Object.seal(user);

user.name = "Vishal";    // ✔ Allowed
user.age = 21;           // ❌ Not allowed
delete user.name;        // ❌ Not allowed

console.log(user);       // { name: "Vishal" }
```

>>Const : `const only prevents reassignment of the variable. But the object inside it is still mutable. You can still add, modify, or delete properties.`
```js
const car = Object.freeze({
  brand: "Tesla",
  model: "Model S"
});

car.brand = "BMW";        // ❌ No effect
car.color = "Red";        // ❌ Cannot add
console.log(car);        // { brand: "Tesla", model: "Model S" }
```


# 31. What is IIFE ?
>>`An IIFE(Immediately Invoked Function Expression) is a function that runs immediately as soon as it is created, without needing to be called separately.`

# 32. Difference Between .forEach() and .map()?
>> `1. Used to loop through an array.   2. It does not return anything`
>> `1. Used to create a new array.      2. It must return a value for each item.`

# 33. what is attribute and entity?
>> `An Entity is a real-world object or thing about which we store data.(Entity becomes a table in a database, like (Student,Employee,Vehicle,Course))`

>>`An Attribute is a property or characteristic of an entity.( It becomes a column of the table.)`

# 34. What is String Interpolation?
>> `inserting variables or expressions directly inside a string instead of concatenating manually. This is done using template literals (backticks ``) .`
```js
let name = "Rishi";
let age = 22;

let info = `My name is ${name} and I am ${age} years old.`;
console.log(info);
```

# 34. Difference Between Rest and Spread Operator
>> `Rest operator (...) is used to collect multiple elements into an array.`
```js
function sum(...numbers) {
    return numbers.reduce((acc, curr) => acc + curr, 0);
}
console.log(sum(1, 2, 3, 4)); // 10

```
>> `Spread operator (...) is used to expand an array or object into individual elements.`
```js
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]
console.log(arr2); // [1, 2, 3, 4, 5]
```

```diff
+ Added line
- Removed line
! Warning
```


```js
const obj = {
  name:"Rishi",
  age:15,
  greet() {
        console.log("HI");
  },
  fn() {
        console.log("HIi");
  },
};

class animal {
  animal(){
    console.log("HI");
  }
}

```