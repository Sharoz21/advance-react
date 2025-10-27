# Chapter 2: Components, Elements, and React's Reconciliation

## Table of Contents
- [What is a Component?](#what-is-a-component)
- [What is a React Element?](#what-is-a-react-element)
- [JSX vs React.createElement](#jsx-vs-reactcreateelement)
- [How Rendering Works](#how-rendering-works)
  - [Initial Render (Mounting)](#initial-render-mounting)
  - [Re-rendering and Reconciliation](#re-rendering-and-reconciliation)
- [The Diffing Algorithm](#the-diffing-algorithm)
- [Understanding Children as Props](#understanding-children-as-props)
- [When Elements Are Created vs When Components Render](#when-elements-are-created-vs-when-components-render)
- [Advanced Patterns and Pitfalls](#advanced-patterns-and-pitfalls)
- [Key Takeaways](#key-takeaways)

---

## What is a Component?

At its core, **a component is just a function**. That's it. Nothing magical about it.

A component is a function that **returns an element** (or elements).

```jsx
// This is a component - just a function
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// This is also a component - an arrow function
const Greeting = ({ name }) => {
  return <div>Welcome, {name}!</div>;
};

// Even this is a component
function App() {
  return (
    <div>
      <Welcome name="Sarah" />
      <Greeting name="John" />
    </div>
  );
}
```

When React encounters a component, it **calls that function** and uses what it returns to build the UI.

---

## What is a React Element?

An **element is just an object** that describes what should be rendered. It's not the actual DOM element or component instance - it's a description, a blueprint.

```jsx
// When you write this JSX:
const element = <Welcome name="Sarah" />;

// You're actually creating an object like this:
const element = {
  type: Welcome,           // The component function itself
  props: {
    name: "Sarah"
  },
  key: null,
  ref: null,
  // ... other internal properties
};
```

The most important property is **`type`**:
- **If `type` is a function**: React assumes it's a component and will call that function (trigger rendering)
- **If `type` is a string** (like `'div'`, `'span'`): React converts it into a DOM element right away

```jsx
// Element with function type - React will call the Component function
const componentElement = <Component />; // type: Component (function)

// Element with string type - React creates DOM element immediately
const domElement = <div>Hello</div>;    // type: "div" (string)
```

**Important:** Elements are **immutable objects**. Once created, they cannot be changed. To update the UI, you create new elements.

---

## JSX vs React.createElement

JSX is just syntactic sugar. Under the hood, every JSX expression is transformed into a `React.createElement()` call.

```jsx
// Writing JSX
const element = <h1 className="greeting">Hello, world!</h1>;

// Is exactly the same as:
const element = React.createElement(
  'h1',                      // type
  { className: 'greeting' }, // props
  'Hello, world!'            // children
);
```

### More Complex Examples

```jsx
// JSX with nested elements
const app = (
  <div className="container">
    <Welcome name="Sarah" />
    <p>How are you?</p>
  </div>
);

// Equivalent React.createElement calls
const app = React.createElement(
  'div',
  { className: 'container' },
  React.createElement(Welcome, { name: 'Sarah' }),
  React.createElement('p', null, 'How are you?')
);
```

### Element Structure

```jsx
const element = <Welcome name="Sarah" />;

console.log(element);
// Output (simplified):
// {
//   type: Welcome,        // The function or string
//   props: {
//     name: "Sarah",
//     children: undefined
//   },
//   key: null,
//   ref: null,
//   $$typeof: Symbol(react.element)
// }
```

---

## How Rendering Works

### Initial Render (Mounting)

**Rendering** is React taking the root component, calling its function, and converting the returned elements into DOM elements.

```jsx
function App() {
  return (
    <div>
      <Header />
      <MainContent />
      <Footer />
    </div>
  );
}

// React calls: ReactDOM.render(<App />, document.getElementById('root'))
```

**What happens:**

1. React calls `App()` function
2. Gets back an element describing a `<div>` with three child components
3. Sees `Header` is a component (type is a function), so calls `Header()`
4. Repeats for all components in the tree
5. Builds a complete tree of elements
6. Converts this tree into actual DOM elements
7. Sends to the browser and we see the UI

```jsx
function Header() {
  return <h1>My App</h1>;
}

function MainContent() {
  return (
    <main>
      <Article />
      <Sidebar />
    </main>
  );
}

// React walks this entire tree, calling each function,
// until it reaches only DOM elements (strings like 'div', 'h1', etc.)
```

### Re-rendering and Reconciliation

When a user interacts with the UI (clicks a button, types in input, etc.), state updates trigger re-renders.

This is where the **diffing and reconciliation algorithm** kicks in.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

**What happens on state update:**

1. Starting from the component that triggered the state update (`Counter`)
2. React calls the component function again with the **new state value**
3. Builds another tree of element objects
4. **Compares** the new tree with the previous tree
5. Determines what needs to change in the DOM
6. Updates only what changed

---

## The Diffing Algorithm

React's reconciliation uses **shallow comparison by reference**, not by value.

### How Elements Are Compared

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // On every render, this creates a NEW element object
  const childElement = <Child />;

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>
      {childElement}
    </div>
  );
}
```

**React's comparison process:**

1. **Compare by reference first**: `oldElement === newElement`
   - If `true`: Element hasn't changed, **skip re-render**
   - If `false`: Continue to next check

2. **Compare the `type` property**: `oldElement.type === newElement.type`
   - If types are **the same**: Update the existing component (**re-render**)
   - If types are **different**: Unmount old component, mount new one

```jsx
// Example 1: Same reference - NO re-render
function Parent() {
  const [state, setState] = useState(false);
  
  // Created once, same reference every render
  const memoizedChild = useMemo(() => <Child />, []);
  
  return <div>{memoizedChild}</div>;
}

// Example 2: Different reference, same type - RE-RENDER
function Parent() {
  const [state, setState] = useState(false);
  
  // New object on every render, but same type
  const child = <Child />;
  
  return <div>{child}</div>;
  // Child will re-render because element object is new
}

// Example 3: Different type - UNMOUNT and REMOUNT
function Parent() {
  const [showA, setShowA] = useState(true);
  
  return (
    <div>
      {showA ? <ComponentA /> : <ComponentB />}
    </div>
  );
  // Switching between A and B causes full unmount/mount
}
```

### Reconciliation in Action

```jsx
function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <Header />              {/* Same type, same position */}
      <p>Count: {count}</p>   {/* Same type, different props */}
      <button onClick={() => setCount(count + 1)}>
        Click
      </button>
    </div>
  );
}
```

When `count` changes:
- `<div>`: Same type → Update
- `<Header />`: Element recreated but same type → Re-render `Header` component
- `<p>`: Same type, new text content → Update DOM text
- `<button>`: Same type → Update

---

## Understanding Children as Props

One of the most important concepts to understand: **children are just props**.

```jsx
// These are identical:
<Parent>
  <Child />
</Parent>

// vs

<Parent children={<Child />} />
```

### Children as Elements

```jsx
function Parent({ children }) {
  const [state, setState] = useState(0);
  
  return (
    <div>
      <button onClick={() => setState(state + 1)}>
        State: {state}
      </button>
      {children}
    </div>
  );
}

// Usage
function App() {
  return (
    <Parent>
      <Child /> {/* This element is created in App, not Parent */}
    </Parent>
  );
}
```

**Key insight:** When `Parent` re-renders due to state change, `<Child />` element comes from props (created in `App`), so it's **not recreated**. Therefore, `Child` does **not re-render**!

### Children as Render Functions

```jsx
function Parent({ children }) {
  const [state, setState] = useState(0);
  
  return (
    <div>
      <button onClick={() => setState(state + 1)}>State: {state}</button>
      {children({ data: 'some data' })}
    </div>
  );
}

// Usage
function App() {
  return (
    <Parent>
      {(props) => <Child data={props.data} />}
    </Parent>
  );
}
```

**Important difference:** Now `children` is a **function**. When `Parent` re-renders, it **calls** `children()`, which creates a **new element object** `<Child />`, triggering `Child` to re-render.

[Source: The mystery of React Element, children, parents and re-renders](https://www.developerway.com/posts/react-elements-children-parents)

---

## When Elements Are Created vs When Components Render

This is crucial to understand for performance optimization.

### Creating Elements (Cheap)

```jsx
function Parent() {
  // Creating elements - just creating objects, very cheap
  const element1 = <Child />;
  const element2 = <div>Hello</div>;
  const element3 = <ExpensiveComponent />;
  
  console.log(element1); 
  // Just an object: { type: Child, props: {}, ... }
  
  return null; // Nothing renders!
}
```

Creating elements (calling JSX or `React.createElement`) is **cheap** - you're just creating JavaScript objects.

### Rendering Components (Can Be Expensive)

```jsx
function Parent() {
  const element = <ExpensiveComponent />;
  
  // Component only renders when element is in the return tree
  return <div>{element}</div>;
}
```

The component **actually renders** (function is called) when:
1. The element appears in the **return tree**
2. React processes that element during reconciliation
3. The element's `type` is a function, so React calls it

### Practical Implications

```jsx
function Parent() {
  const [state, setState] = useState(0);
  
  // This element is recreated on every render
  const child = <ExpensiveChild />;
  
  return <div>{child}</div>;
  // ExpensiveChild re-renders every time!
}

// Solution 1: Memoize the element
function Parent() {
  const [state, setState] = useState(0);
  
  const child = useMemo(() => <ExpensiveChild />, []);
  
  return <div>{child}</div>;
  // Element object is the same, no re-render!
}

// Solution 2: Memoize the component
const ExpensiveChildMemo = React.memo(ExpensiveChild);

function Parent() {
  const [state, setState] = useState(0);
  
  const child = <ExpensiveChildMemo />;
  
  return <div>{child}</div>;
  // Element is new, but React.memo prevents re-render
}
```

---

## Advanced Patterns and Pitfalls

### Pattern 1: Memoizing Parent vs Child

```jsx
// ❌ DOESN'T WORK: Memoizing parent when child comes from props
const ParentMemo = React.memo(Parent);

function App() {
  const [state, setState] = useState(0);
  
  return (
    <ParentMemo>
      <Child /> {/* Still re-renders! */}
    </ParentMemo>
  );
}
```

Why? Because it's equivalent to:

```jsx
<ParentMemo children={<Child />} />
// Children prop is a NEW object every render
// ParentMemo sees props changed, so it re-renders
// Child re-renders too
```

```jsx
// ✅ WORKS: Memoize the child instead
const ChildMemo = React.memo(Child);

function App() {
  const [state, setState] = useState(0);
  
  return (
    <Parent>
      <ChildMemo /> {/* Won't re-render! */}
    </Parent>
  );
}
```

[Source: The mystery of React Element, children, parents and re-renders](https://www.developerway.com/posts/react-elements-children-parents)

### Pattern 2: Render Functions and useCallback

```jsx
// ❌ DOESN'T WORK: Memoizing the function alone
function App() {
  const [state, setState] = useState(0);
  
  const renderChild = useCallback(() => <Child />, []);
  
  return <Parent>{renderChild}</Parent>;
  // Child still re-renders when Parent calls renderChild()
}
```

Why? The **function** is memoized, but its **return value** is not. Each call creates a new element.

```jsx
// ✅ Solution 1: Memoize parent AND the function
const ParentMemo = React.memo(Parent);

function App() {
  const [state, setState] = useState(0);
  
  const renderChild = useCallback(() => <Child />, []);
  
  return <ParentMemo>{renderChild}</ParentMemo>;
  // ParentMemo doesn't re-render, so renderChild never called
}

// ✅ Solution 2: Memoize the child component
const ChildMemo = React.memo(Child);

function App() {
  const [state, setState] = useState(0);
  
  const renderChild = () => <ChildMemo />;
  
  return <Parent>{renderChild}</Parent>;
  // Parent calls function, but ChildMemo prevents re-render
}
```

[Source: The mystery of React Element, children, parents and re-renders](https://www.developerway.com/posts/react-elements-children-parents)

### Pattern 3: Component vs Element as Prop

```jsx
// Passing as Element (recommended)
<Parent child={<Child />} />

function Parent({ child }) {
  return <div>{child}</div>;
}

// Passing as Component (unusual, but possible)
<Parent Child={Child} />

function Parent({ Child }) {
  return <div><Child /></div>;
}
```

The difference is **when the element is created**:
- **Element as prop**: Created in parent scope, doesn't recreate on `Parent` re-render
- **Component as prop**: Created inside `Parent`, recreates on every `Parent` re-render

---

## Key Takeaways

1. **Components are functions** that return elements
2. **Elements are objects** that describe what should render (created by JSX or `React.createElement`)
3. **Creating elements is cheap** (just creating objects); **rendering components can be expensive** (function execution, effects, etc.)
4. **Elements are immutable** - to update UI, create new elements
5. **The `type` property** determines if React renders a component (function) or DOM element (string)
6. **Reconciliation uses shallow comparison**:
   - First by reference: `oldElement === newElement`
   - Then by type: `oldElement.type === newElement.type`
7. **Children are just props** - they're elements created in the parent's scope
8. **Render functions recreate elements** on every call, causing re-renders
9. **Memoization strategies**:
   - Use `useMemo` to prevent element recreation
   - Use `React.memo` to prevent component re-render even with new elements
   - Memoize children, not parents (when children come from props)
10. **Performance tip**: Move state down and use composition to avoid unnecessary re-renders

---

## Visual Summary

```jsx
// Component (Function)
function MyComponent(props) {
  return <div>Hello</div>;
}
     ↓ When called
// Element (Object)
{
  type: 'div',
  props: { children: 'Hello' },
  // ...
}
     ↓ During Rendering
// DOM Element
<div>Hello</div>
```

---

## Additional Resources

- [React Documentation: Rendering Elements](https://react.dev/learn/render-and-commit)
- [React Documentation: React Without JSX](https://react.dev/reference/react/createElement)
- [The mystery of React Element, children, parents and re-renders](https://www.developerway.com/posts/react-elements-children-parents)
- [React Components, Elements, and Instances](https://legacy.reactjs.org/blog/2015/12/18/react-components-elements-and-instances.html)


