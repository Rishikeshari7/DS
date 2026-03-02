# 1. What is Npm?   
>> `NPM (Node Package Manager) is package manager for Node.js. It helps developers to install, share, and manage libraries or tools in your project.`

# 2. If NodeJS is single-threaded, then how does it handle concurrency?
>> `Node.js uses an event-driven, non-blocking I/O model. It utilizes an event loop and callbacks to handle multiple operations concurrently without blocking the main thread.`

# 3. Event-driven architecture in Node.js?
>>`The flow of the program is controlled by events (like "data received", "file read", "request complete").`
>> `Node.js waits for events and responds when they occur — this is “event-driven”.`

# 4. What is Non-blocking I/O?
>> `Non-blocking I/O means that when a request is made (like reading a file), Node.js can continue executing other code without waiting for that request to complete.`
>>  `The program starts the task, then continues with other work — result handled later via callback or promise`

# 5. Why is NodeJS preferred over other backend technologies like Java and PHP?
>>
1. [ `Uses non-blocking I/O and the event loop, so it can handle many requests on a single thread efficiently.`
2. [ `Very fast for I/O-heavy tasks (like API calls, chat apps) due to the V8 engine and async model.`
3. [ `Easily scales horizontally across multiple servers.`
4. [ `Excellent — event-driven architecture and WebSocket support make it perfect for real-time applications.`
5. [ `Work with both SQL and NoSQL databases`
6. [ `Provides large no. of npm packages`

# 6. What is Vertical and Horizontal Scaling in Node.js?
>> `Vertical Scaling means adding more power (CPU, RAM) to an existing server.`
>> `Horizontal Scaling means adding more servers to handle increased load.`

# 7. What are Modules in Node.js?
>>`Modules are reusable blocks of code that help organize your application into smaller, manageable parts`

# 8. What is the purpose of the 'require' keyword in NodeJS? And how is it different from 'import'?
>> `The 'require' keyword is used to import modules, JSON, and local files in Node.js. It follows the CommonJS module system.`
>> `The 'import' statement is part of the ES6 module system and is used in modern JavaScript. It supports static analysis and tree shaking.` [ Static Analysis means analyzing your code without running it, to find errors, bugs, or performance issues early.
>> `Also require is runtime loading, while import is compile-time loading.`
>> `Export: module.exports = ... (CommonJS) vs export const ... (ES6)`

# 9. what is CommonJS and ES6 also compaire them?
>> `CommonJS is Node.js’s old module system using require() and module.exports, **loaded at runtime**.`
>> `ES6 Modules are modern standard using import and export, **loaded at compile-time** and supported in both browsers and Node.js.`

# 10. What is Control Flow in Node.js?
>> `Control Flow in Node.js refers to the order in which your program executes code, especially when dealing with asynchronous operations.`
>> `Because, Node.js is non-blocking and event-driven, tasks don’t always finish in the order they start. Control flow ensures they are managed correctly.`

# 11. What do you mean by event loop in NodeJS?
>>`The event loop in Node.js is a mechanism that allows Node to handle multiple tasks concurrently using a single thread by managing asynchronous operations efficiently.`
>>` It continuously checks the call stack and the callback queue, executing callbacks when the call stack is empty. This allows Node.js to perform non-blocking I/O operations efficiently.`

# 12. Explain Callbacks, Promises, and Async/Await in Node.js?
>> `Callbacks are functions passed as arguments to other functions, executed after an asynchronous operation completes.`
>> `Promises are objects representing the eventual completion (or failure) of an asynchronous operation, allowing for cleaner chaining of operations.`
>> `Async/Await is syntactic sugar built on top of Promises, allowing for writing asynchronous code that looks synchronous, improving readability.`
[`async makes a function return a Promise, and await waits for that Promise to resolve before moving to the next line.`

# 13. What is disadvantage of Node.js?
>> `1. Single-Threaded Nature (CPU-Heavy Tasks Issue) as it can block the event loop.`
>> `2. Callback Hell (Before Promises and async/await).`
>> `3. Immaturity of libraries (npm has millions of packages, not all are stable or well-maintained, which can lead to bugs or security issues).`

# 14. What is REPL in NodeJS?
>> `REPL is a Node.js environment where you can run JavaScript code directly in the terminal to test logic, debug.`
>> `It stands for Read-Eval-Print Loop:`
`Read`: Takes user input.
`Eval`: Evaluates the input as JavaScript code.
`Print`: Outputs the result to the terminal.
`Loop`: Repeats the process for continuous interaction.

# 15. What is package.json in NodeJS?
>> `package.json is a file that contains metadata about your Node.js project, including its dependencies, scripts, version, and other configurations.`
>> `It is created when you run npm init and is essential for managing project dependencies and scripts.`

# 16. What is event-driven programming in NodeJS?
>>`Used to synchronize the occurrence of multiple events and to make the program as simple as possible.`
>>`When an event is triggered, then a callback function is executed, enabling asynchronous, non-blocking behavior.`

# 17. What is a buffer in NodeJS?
>> `A buffer in Node.js is a temporary storage area for binary data (like images, files, etc.) while it is being transferred or processed.`

```js
const buffer = Buffer.from('Hello NodeJS'); // Create a buffer from a string

// Print buffer contents                    
console.log(buffer);                        // Print buffer contents
// Output: <Buffer 48 65 6c 6c 6f 20 4e 6f 64 65 4a 53>

console.log(buffer.toString());             // Convert buffer back to string 
// Output: Hello NodeJS
```

# 18. What are streams in NodeJS?
>> `Streams in Node.js are objects that allow reading or writing data in chunks, rather than loading everything into memory at once.`
>> `They are useful for handling large files or data transfers efficiently.`

# 19. What is set Immediate in NodeJS?
>>`setImmediate() is a Node.js function that executes a callback immediately after the current event loop cycle, without waiting for timers.`
>>`It is still faster than setTimeout with 0 delay, as it runs right after I/O events are processed.`
```js
console.log('Start');

setImmediate(() => {
  console.log('Executed immediately after current event loop');
});

console.log('End');

Output:
Start
End
Executed immediately after current event loop
```

# 20. What is difference between process.nextTick() and setImmediate() in NodeJS?
>> `Schedules a callback to run immediately after the current operation completes, before the event loop continues.`
>> `Schedules a callback to run on the next iteration of the event loop, after I/O events.`

```js
console.log('Start');

process.nextTick(() => {
  console.log('Next Tick callback');
});

setImmediate(() => {
  console.log('Set Immediate callback');
});

console.log('End');
Output:
Start
End
Next Tick callback
Set Immediate callback
```

# 21. Explain the use of the passport module in NodeJS
>> `Passport.js is an authentication middleware for Node.js used to handle user login and authentication easily and securely. It also supports various strategies like local(id,password), OAuth, JWT, etc.`

# 22. What is a fork in NodeJS?
>> `A fork in Node.js is a use to create a child process that runs concurrently with the parent process. It allows for parallel execution of code, enabling the handling of CPU-intensive tasks without blocking the main event loop.`

# 23. What is a .body-parser in Node.js and why we use it?
>> `body-parser is a middleware used to parse incoming request bodies (like JSON or form data) into JavaScript objects.`
>> `When a request is sent to your server, the request body arrives as raw bytes or a stream — not as a JavaScript object.`
>> `Without parsing, req.body would be undefined for JSON payloads. In modern Express, we use express.json() and express.urlencoded() instead of body-parser.`

# 24. What is the TLS Module in Node.js?
>> `Transport Layer Security is used to provide secure communication between a client and a server over the internet.`
[ Encrypt data before sending it.
[ Authenticate both client and server.
[ Ensure data integrity during transmission.

# 25. What is NODE_ENV in Node.js?
>> `NODE_ENV is a built-in environment variable in Node.js that tells your application in which environment it is running  `
[` • development, • production, or • testing.`
```js
if (process.env.NODE_ENV === 'production') {
  console.log('Running in Production Mode');
} else {
  console.log('Running in Development Mode');
}
```

# 26. What is a test pyramid in NodeJS?
[ 1. Unit Tests (Base): Test individual functions or components in isolation.
[ 2. Integration Tests (Middle): Test interactions between multiple components or services.
[ 3. End-to-End Tests (Top): Test the entire application flow from start to finish, simulating real user scenarios.

# 27. What is piping in NodeJS?
>> `Piping means connecting the output of one stream directly as the input to another stream. It is used to transfer data efficiently.`

# 28. What is a cluster in NodeJS?
>> `A cluster in Node.js lets you run multiple instances of your Node.js application (called worker processes) to use all CPU cores.`
>>  `By default, Node.js runs on a single thread, which means only one CPU core is used — so clustering helps improve performance and scalability.`

# 29. Package for Uploading Files in Node.js 
>>  `• Multer   • Express-FileUpload`

# 30. What is the role of next() in middleware?
>> `next() is a function in Express.js middleware that passes control to the next middleware function or route handler.`
[ `If next() is not called, the request will never move forward.`

# 31.  What is routing in Express.js?
>> `Routing in Express.js defines how the server responds to different client requests (like GET, POST, PUT, DELETE) for specific URLs or endpoints.`

# 32. Difference between app.use() and app.get()?
>> `app.use() is used to apply middleware, use third-party packages (like cors, body-parser), or mount routes in Express app.`
>> `app.get() is used to define a route handler for GET requests for a specific URL.`

# 33. What are Template Engines in Node.js?
>>`Template Engines (like EJS, Pug, and Mustache )are used in Node.js (especially with Express.js) to generate dynamic HTML pages by embedding data into templates on the server side before sending them to the browser`

# 34. What do you understand about ESLint?
>> `ESLint is a static code analysis tool for automatically detecting incorrect patterns in JavaScript code.`
>> `It helps maintain code quality, consistency, and avoid bugs.`

# 35. How to handle errors in Express.js?
>> `In Express.js, errors can be handled using error-handling middleware functions, it has four arguments: (err, req, res, next)`
```js
app.use((err, req, res, next) => {
    console.error(err.stack);
  res.status(500).send('Something broke!');
});
```
>> `Also, In Express.js, errors can be passed to the built-in error-handling middleware using next(err), which the error handler catches to log and respond to clients.`

```js
// Route that may cause an error
app.get("/error", (req, res, next) => {
  try {
    throw new Error("Something went wrong!");
  } catch (err) {
    next(err); // Pass the error to the error-handling middleware
  }
});
👇👇
// Error-handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);        // Logs the error
  res.status(500).send({           // Sends error response to client
    message: err.message
  });
});

```

# 36. What is meant by Scaffolding in ExpressJS?
>> `Scaffolding in ExpressJS refers to the automatic generation of the basic structure and files for a web application, including models, views, and controllers.`

```bash
npm install -g express-generator
```

# 37. What is Logging in Node.js?
>> `Logging is the process of recording information about your application’s behavior while it runs. Helps debug, monitor, and analyze the app.`
>> `Logs can include errors, warnings, info messages, request details, or performance metrics.`
>> `Logging libraries: Morgan, Winston`

# 38. What are Built-in Middlewares in Express.js?
>> `Express.js provides several built-in middleware functions to handle common tasks:`
`1. express.json()`: Parses incoming JSON requests and puts the parsed data in req.body.
`2. express.urlencoded()`: Parses URL-encoded data (from forms) and puts it in req.body.
`3. express.static()`: Serves static files (like images, CSS, JS) from a specified directory.
`4. express.Router()`: Creates modular route handlers for better organization of routes.
`5. express.raw()`: Parses incoming requests with raw buffer data.
`6. express.text()`: Parses incoming requests with text data.

# 39. difference between res.send() and res.json() in Express.js?
>> `*res.send()* can send various types of responses (HTML, JSON, text), while *res.json()* specifically sends a JSON response with the correct Content-Type header.`
```js
app.get('/', (req, res) => {
    const htmlContent = '<html><body><h1>Hello, World!</h1></body></html>';
    res.send(htmlContent);
});
```

# 40. What is Helmet in Node.js?
>> `Helmet is a middleware for Express.js that helps secure your application by setting various HTTP headers.`
>> `It protects against common web vulnerabilities like cross-site scripting (XSS), clickjacking, and MIME-sniffing.`

# 41. Define Middleware ? What are the types of middlewares?
>> Middleware : `A function that runs between the request and response, can process or modify the request/response, and decides whether to pass control to the next function in the pipeline.`

>> `There are four types of middleware in Express.js:`
`1. Application-level middleware`: (app.use() or app.METHOD().) (used for logging, authentication, setting global variables, and more.)
`2. Router-level middleware`: (express.Router().use())
`3. Error-handling middleware`: (err, req, res, next)
`4. Built-in middleware`: (express.json(), express.urlencoded(), express.static())
`5. Third-party middleware`: (like body-parser, cors, helmet)

# 42. Mention some third-party middleware provided by Express.js.
>> `Some popular third-party middleware for Express.js include:`
`1. body-parser`: Parses incoming request bodies.
`2. cors`: Enables Cross-Origin Resource Sharing.
`3. morgan`: HTTP request logger middleware.
`4. helmet`: Secures Express apps by setting various HTTP headers.
`5. express-session`: Manages user sessions.
`6. multer`: Handles file uploads.

# 43. What is the use of app.use() in ExpressJS?
>> `app.use() is used to mount middleware or routers for all paths or specific paths.`

# 44. What are Exit Codes in Node.js?
>>`Exit codes are numeric values that Node.js returns when a program finishes or stops due to an error.`
0 — Success
1 → uncaught fatal exception
8 → uncaught exception

# 45. What is Stub?
>>`A stub is a fake function that replaces real functionality during testing.`
`Suppose fetchUser function normally calls a database. Stub replaces it with a fake function that returns { id:1, name:"Rishi" }. So avoid hitting real database in tests.`

# 46. Ways to Enhance Node.js Performance.
1. Use Asynchronous, Non-Blocking Code: ``
2. Use Cluster Module: `Node.js runs on a single thread, but you can use clusters to utilize multiple CPU cores.`
3. Cache Data : `Cache frequently accessed data (Redis, in-memory cache)`
4. Use Streams for Large Data : `Don’t load big files or responses fully into memory. Use streams to process data in chunks.`

# 47. Define API, REST, RESTful 
>> API(Application Programming Interface) : `An API is a set of rules and protocols that allows one software application to communicate with another. API is a way for applications to talk to each other.`
>> REST (Representational State Transfer) : `REST is an architectural style for designing web APIs.`
>> RESTful : `RESTful means an API that uses HTTP methods (GET, POST, PUT, DELETE) to perform operations on resources in a stateless way.`
\\`(Stateless means:Server doesn’t remember previous requests ,every request is independent)`
