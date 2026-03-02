# 1. What is difference between dom and virtual dom?
>> `DOM is a programmatic representation of the HTML structure of a webpage. It allows JavaScript to read, modify, and manipulate HTML elements and styles dynamically.`
>>`Virtual DOM is a lightweight copy of the real DOM. It is a JavaScript object that represents the actual DOM.`
>> `The main difference between DOM and Virtual DOM is that DOM updates are slow and can cause performance issues, while Virtual DOM updates are fast and efficient.`
[   `When a change is made to the state of a React component, a new Virtual DOM tree is created. React then compares the new Virtual DOM tree with the previous one using a process called reconciliation.`
[   `After identifying the differences, React updates only the parts of the actual DOM that have changed, rather than re-rendering the entire DOM. This selective updating improves performance and provides a smoother user experience.`

# 2. Explain the lifecycle of a React component.
>> `The lifecycle of a React component can be divided into three main phases: Mounting, Updating, and Unmounting.`
[`Mounting -> component is created and inserted into the DOM.`    (componentDidMount())
[`Updating -> component is updated and re-rendered in the DOM.`   (componentDidUpdate())
[`Unmounting -> component is removed from the DOM.`               (componentWillUnmount())

# 3. State Management
>> `React automatically re-renders components when their state changes.`

# 4. What is JSX and how is it converted into JavaScript?
>>  `JSX (JavaScript XML) is a syntax extension for JavaScript used in React. It allows you to write HTML-like code inside JavaScript.`
[ `JSX cannot run directly in browsers. Tools like Babel convert it into React createElement calls.`

# 5. what is differece between stateless and stateful component?
>> `Stateless components (functional components) do not manage their own state and are typically used for rendering UI based on props.`
>> `Stateful components (class components or functional components with hooks) manage their own state and can handle user interactions and lifecycle events.`

# 6. Difference between props and state
>> `Props are read-only inputs passed from a parent component to a child component.`
>> `State is a mutable data structure that represents the internal state of a component. It can be changed by the component itself, typically in response to user actions or events.`

# 7. What are fragments in React?
>> `Allow you to group multiple elements without adding extra nodes to the DOM.`

# 8. What is difference between controlled and uncontrolled components?
>> `A controlled component is a form element (like <input>, <textarea>, <select>) whose value is controlled by React state.`

>> `An uncontrolled component is a form element that maintains its own internal state in the DOM.You access the value using a ref (React.createRef or useRef).`

# 9. What are Hooks in React?
>> `Hooks are special functions that let you "hook into" React features like state and lifecycle methods.`
>> `They allow you to use state and other React features without writing a class.` // previously only possible in class components.
>> `Common hooks include useState, useEffect, useContext, useReducer, and useRef.` //Note : useRef does NOT cause re-render when its value changes.

# 10. What is the useContext hook and when should you use it?
>> `The useContext hook allows you to access the value of a context directly in a functional component, without passing props through every level of the component tree (avoiding “prop drilling”).`

# 11. What is the useReducer hook and when is it preferred over useState?
>> `The useReducer hook in React is used to manage complex state logic in a component.`
`It works similarly to useState, but instead of directly setting state, it uses a reducer function that determines how the state should change based on an action.`

```js
function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    default: return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
    </div>
  );
}
```

# 12.  Explain the difference between useMemo and useCallback?
>> `useMemo is a React hook that memoizes the result of a function. Prevents re-computation on every render.`
>> `useCallback is a React hook that memoizes a function itself, returning the same function instance unless dependencies change.`

[   `useMemo is used to optimize expensive calculations, while useCallback is used to prevent unnecessary re-creations of functions, especially when passing them as props to child components.`
[   `useCallback to memoize callback functions, which is useful to prevent unnecessary re-renders when passing callbacks from parent to children.`
(When we pass a callback fun from parent to child , the child component may re-render unnecessarily if parent re-renders and creates a new function instance. useCallback helps avoid this by memoizing the function.)

```js
[//------------------- useMemo Example ------------------
import { useState, useMemo } from 'react';

function MemoExample() {
  const [number, setNumber] = useState(10);
  const [count, setCount] = useState(0);

  // This value is memoized.
  const doubleNumber = useMemo(() => {
    console.log('Calculating doubleNumber...');
    return number * 2;
  }, [number]); // Dependency: only re-run if 'number' changes

  return (
    <div>
      <h2>useMemo</h2>
      {/* Clicking this re-renders, but does NOT re-calculate doubleNumber function */}
      <button onClick={() => setCount(count + 1)}>
        Increment Count
      </button>
      <p>Count: {count}</p>
      
      <input
        type="number"
        value={number} 
        onChange={(e) => setNumber(parseInt(e.target.value))} // On change doubleNumber function will get called
      />
      <p>Double Number: {doubleNumber}</p>
    </div>
  );
}
```
<!-- ----------------------------------------------------------------------------------------- -->
```js
[ //------------------- useCallback Example ------------------
import React, { useState, useCallback } from 'react';

// Child Component
function Child({ onButtonClick }) {
  console.log('Child rendered');
  return (
    <button onClick={() => onButtonClick('Hello from Child!')}>
      Click Me
    </button>
  );
}

// Parent Component
function Parent() {
  const [message, setMessage] = useState(''); // message from child
  const [inputValue, setInputValue] = useState(''); // input state

  // useCallback prevents function from being recreated on every render
  const handleChildClick = useCallback((msg) => {
    setMessage(msg);
  }, []);

  // Handle input change
  const handleInputChange = (e) => {
    setInputValue(e.target.value);
  };

  return (
    <div>
      <h1>Message from Child: {message}</h1>

      {/* Input field */}
      <input
        type="text"
        placeholder="Type something..."
        value={inputValue}
        onChange={handleInputChange}
      />
      <p>You typed: {inputValue}</p>

      {/* Child component with callback */}
      <Child onButtonClick={handleChildClick} />
    </div>
  );
}

export default Parent;
```
`when inputValue changes, Child does NOT re-render , because handleChildClick function is memoized using useCallback, otherwise Child would re-render on every Parent render.`


# 13. What are Custom Hooks?
>> `Custom Hooks are reusable functions in React that let you share logic between components.`

```js
import { useState } from "react";

// Custom Hook
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount(c => c + 1);
  const decrement = () => setCount(c => c - 1);
  const reset = () => setCount(initialValue);

  return { count, increment, decrement, reset };
}
export default useCounter;

------------- CounterComponent.jsx ---------------


import React from "react";
import useCounter from "./useCounter";

function CounterComponent() {
  const { count, increment, decrement, reset } = useCounter(5);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

export default CounterComponent;

```

# 14. What is State Management in React and what is the difference between Local and Global State?
>> `State management refers to how an application handles and shares data across components. It ensures that the UI is updated correctly whenever the underlying data (state) changes. In React, state can be managed locally (inside components) or globally (shared across multiple components using context, Redux, Zustand, etc.).`

# 15. What is the role of useReducer in state management?
>>`The useReducer hook in React plays an important role in state management when the logic for updating state is complex or involves multiple actions.`

# 16. What is Derived state and Computed State in React?
>> `Derived state is directly derived from props or other state and is stored in a component’s state.`
>> `Computed state is not stored. Instead, it is calculated on-the-fly from existing state or props.` 

# 17. What is diffing and reconciliation ?
>> `Diffing is the process of comparing two versions of the Virtual DOM to identify changes.`
>> `Reconciliation is the process of updating the actual DOM to reflect those changes identified during diffing.`

# 18. To optimize a slow React application, what techniques would you use?
>> 
1. **Code Splitting**
`Code splitting is a technique to load parts of your application on-demand rather than loading the entire app at once.` 
`Code splitting is a technique to split your JavaScript bundle into smaller chunks.`
2. **Memoization** (useMemo, useCallback, React.memo)
`Memoization is an optimization technique to cache the results of expensive function calls and return the cached result when the same inputs occur again.`
3. **Lazy Loading** (React.lazy, Suspense)
`Dynamically import a component only when it is rendered. Suspense is a wrapper that displays a fallback UI while a lazy component is loading.`
4. **Virtualization** (react-window, react-virtualized)
`Virtualization is a technique to render only the visible portion of a large list or table instead of rendering the entire dataset in the DOM.`
5. **Data Fetching Libraries** (React Query, SWR)
`use libraries like React Query or SWR with caching to reduce unnecessary refetching.`
`React Query prevents unnecessary re-renders when fetching the same data across multiple components.`


# 19. What is the difference between React.PureComponent and React.Component?
>> `React.Component: Always re-renders when setState is called, regardless of whether the state or props have changed.`
>> `React.PureComponent implements a shallow comparison of props and state, preventing re-renders if there are no changes.`
[Bascally, if we change a state and its same as the previous state, PureComponent will NOT re-render, but Component will re-render anyway.
```js
[Example:

Clicking the button sets count to 0 (same as current state).
Component still re-renders → console.log appears every time

Clicking the button sets count to 0 (same as current state).
Component does NOT re-render → console.log does not appear
```


# 20. What are Error Boundaries in React?
>>`Error Boundaries in React are special components that catch JavaScript errors anywhere in their child component tree, log those errors, and display a fallback UI instead of the broken component tree.`
`Error Boundaries are React components that catch errors in child components and show a fallback UI instead of crashing the app.`

# 22. What is Hydration?
>>`Hydration is the process of attaching event listeners and making a server-rendered HTML page interactive on the client side.`
# Hydration Process:
[The server sends pre-rendered HTML to the browser.
>[React on the client attaches event listeners and state to this HTML, making it fully interactive`

# Hydration Error
>>`Hydration error occurs when the HTML rendered on the client does not match the server HTML.`
```js
function Greeting() {
  return <p>Hello, {Math.random()}</p>; // random value differs on server vs client
}
```
Server might render: <p>Hello, 0.123</p>
Client might render: <p>Hello, 0.987</p> → hydration error
[To avoid hydration errors: Ensure consistent rendering between server and client. So we use useEffect for client-only code.


# 23. What is React query?
>>`React Query prevents unnecessary re-renders and cached data and provide that same data when fetching the same data across multiple components.`
```js
------------------------------main.jsx------------------------------
import React from "react";
import ReactDOM from "react-dom/client";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import App from "./App";

const queryClient = new QueryClient();

ReactDOM.createRoot(document.getElementById("root")).render(
  <QueryClientProvider client={queryClient}>
    <App />
  </QueryClientProvider>
);
------------------------------App.jsx------------------------------
import React from "react";
import UserList from "./UserList";
import UserCount from "./UserCount";

const App = () => {
  return (
    <div>
      <h1>React Query Example</h1>
      <UserCount />
      <UserList />
    </div>
  );
};

export default App;

------------------------------UserList.jsx------------------------------
import { useQuery } from "@tanstack/react-query";

const fetchUsers = async () => {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");
  return res.json();
};

export default function UserList() {
  const { data, isLoading, error } = useQuery(["users"], fetchUsers);

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error loading users</p>;

  return (
    <ul>
      {data.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

------------------------------UserCount.jsx------------------------------

import { useQuery } from "@tanstack/react-query";

const fetchUsers = async () => {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");
  return res.json();
};

export default function UserCount() {
  const { data, isLoading } = useQuery(["users"], fetchUsers);

  if (isLoading) return <p>Loading count...</p>;

  return <p>Total Users: {data.length}</p>;
}



```

# 24. what is bundling in react?
>>``Bundling is the process of combining multiple JavaScript files and their dependencies into a single file (or a few files) for efficient loading in the browser.``

# 25. What is load balancing in react?
>>`Distribute incoming requests evenly across multiple servers to ensure no single server becomes overwhelmed`
(Nginx, AWS Elastic Load Balancer (ELB))

# 26. what is axios interceptor?
>>`Axios interceptors are functions that Axios calls for every request or response. You can use interceptors to modify requests or responses before they are handled by then/catch.`

# 27. When we run npm run build in a React project, how does the build process work internally?
>> `When you run npm run build in a React project, it triggers the build script defined in the package.json file.`
```js
"scripts": {
  "build": "react-scripts build"
}
```
`This script typically uses a tool like Webpack to bundle and optimize your React application for production.`

`The build process involves several steps:`
1. **Transpilation**: Convert modern JavaScript (JSX, ES6+) into plain JavaScript using Babel.
2. **Bundling**: Bundles all JS, CSS, and images together using Webpack.
3. **Minification**: Minifies the code (removes spaces, comments, unused code).
4. **Asset Optimization**: Images, CSS, and other assets are optimized for faster loading.
5. **Tree Shaking**: `Tree shaking is a technique to eliminate dead code (unused exports) from your final bundle, reducing its size and improving load times.`

**Output Creation:**
* The final optimized files are placed in a folder named build/.
* Inside that folder, you’ll find: 
[ index.html, 
[ Minified JS bundles (like main.[hash].js), 
[ CSS files, and 
[ Static assets (images, fonts, etc.)


# 28. Why are image assets kept in the public folder in a React project?
>>`So they can be served directly by the web server without going through the build process.`


# 29. What is the difference between Event Bubbling and Event Capturing in React?
>>`Event Bubbling is a propagation method where the event starts from the target element and bubbles up to the root. In contrast, Event Capturing starts from the root and goes down to the target element.`

# 30. Difference between <a> and <Link> in React Router?
>> `State is preserved in React when navigating with <Link> because it performs client-side routing without reloading the page, unlike <a> which reloads and resets state.`

# 31. How you can improve your frontend site’s security?
>>
`1. Use Security-Related HTML Attributes (rel="noopener noreferrer") `
`2. Implement Content Security Policy (CSP) (block Cross-Site Scripting (XSS) attacks.)`
`3. Sanitize and Validate User Input (npm install dompurify)`
`4. Use HTTPS (Encrypts user data,Prevents Man-in-the-Middle attacks)`
`5. Use Environment Variables for Sensitive Data (API keys, secrets)`
`6. Implement Proper Authentication and Authorization`
`7. Use Security Headers (like X-Frame-Options, X-XSS-Protection, etc.)`
`8. Avoid dangerouslySetInnerHTML in React (In React, this prop can inject raw HTML into the DOM)`
`9. Implement Rate Limiting to prevent brute-force attacks (Debouncing & Throttling)`

# 32. What is Data Lineage & Data Loss Prevention (DLP)?
>>`Data Lineage refers to the tracking and visualization of the flow of data from its origin to its final destination. It provides insights into how data is transformed, processed, and utilized throughout its lifecycle within a system or application.`
>>`Data Loss Prevention (DLP) involves strategies and tools to prevent sensitive data from being lost, misused, or accessed by unauthorized users.`
# 33. What is RabbitMQ?
>>`RabbitMQ is an open-source message broker.`
`It allows applications or services to communicate asynchronously by sending messages to a queue instead of making direct requests.`

# 34. What is Redux Thunk?
>>`Redux Thunk is a middleware for Redux that allows you to write action creators that return functions instead of plain action objects.`
`These functions can perform asynchronous operations (like API calls) and dispatch actions based on the results.`


# 35. Debouncing?
>> `Debouncing ensures a function runs only after the user has stopped performing an action for a specified time.`
```js
import { useState, useEffect } from "react";

export default function Search() {
  const [text, setText] = useState("");

  useEffect(() => {
    const handler = setTimeout(() => {
      console.log("API called with:", text);
    }, 500);

    return () => clearTimeout(handler);
  }, [text]);

  return (
    <input
      type="text"
      onChange={(e) => setText(e.target.value)}
      placeholder="Search"
    />
  );
}
```