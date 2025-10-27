# Chapter 1: React Lifecycle and Rendering Fundamentals

## Table of Contents
- [React Lifecycle Basics](#react-lifecycle-basics)
  - [Mounting](#mounting)
  - [Unmounting](#unmounting)
  - [Re-rendering](#re-rendering)
- [Common Re-rendering Pitfalls](#common-re-rendering-pitfalls)
  - [Custom Hooks and Hidden State](#custom-hooks-and-hidden-state)
  - [The Props Myth](#the-props-myth)
- [Optimization Strategies](#optimization-strategies)
  - [Moving State Down](#moving-state-down)
  - [React.memo](#reactmemo)
  - [Composition Pattern](#composition-pattern)
- [Key Takeaways](#key-takeaways)

---

## React Lifecycle Basics

### Mounting

**Mounting** is when a component comes to life for the first time. During this phase, React:
1. Creates the component instance
2. Initializes its state
3. Runs its hooks (like `useEffect` with empty dependency array)
4. Appends DOM elements to the page

```jsx
import { useState, useEffect } from 'react';

function UserProfile() {
  const [user, setUser] = useState(null);

  // This runs only once when component mounts
  useEffect(() => {
    console.log('Component mounted!');
    
    // Fetch user data
    fetch('/api/user')
      .then(res => res.json())
      .then(data => setUser(data));

    // Cleanup function (runs on unmount)
    return () => {
      console.log('Component will unmount!');
    };
  }, []); // Empty dependency array = run only on mount

  return <div>{user ? `Hello, ${user.name}` : 'Loading...'}</div>;
}
```

### Unmounting

**Unmounting** happens when React detects that a component is no longer needed. During this phase:
1. React destroys the component instance
2. Clears its state from memory
3. Removes all associated DOM elements
4. Runs cleanup functions from `useEffect`

```jsx
function ParentComponent() {
  const [showChild, setShowChild] = useState(true);

  return (
    <div>
      <button onClick={() => setShowChild(!showChild)}>
        Toggle Child
      </button>
      
      {/* Child mounts when showChild is true, unmounts when false */}
      {showChild && <ChildComponent />}
    </div>
  );
}

function ChildComponent() {
  useEffect(() => {
    // Setup: Subscribe to events, timers, etc.
    const interval = setInterval(() => {
      console.log('Tick');
    }, 1000);

    // Cleanup: This runs when component unmounts
    return () => {
      clearInterval(interval);
      console.log('Cleaned up!');
    };
  }, []);

  return <div>Child Component</div>;
}
```

### Re-rendering

**Re-rendering** occurs when React updates an already existing component with new data. Key points:
- Re-rendering is **much faster** than mounting (no DOM insertion needed)
- Every re-render starts with a **state change**
- The component that holds the state will re-render itself
- **All child components down the tree will also re-render by default**

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  console.log('Counter re-rendered'); // Logs on every state change

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      
      {/* These children will ALSO re-render when count changes */}
      <ExpensiveComponent />
      <AnotherComponent />
    </div>
  );
}
```

---

## Common Re-rendering Pitfalls

### Custom Hooks and Hidden State

Custom hooks are excellent for abstracting state-related logic, but they can **hide state** from view. Even if state is internal to a hook, it will still cause the component using it to re-render.

```jsx
// Custom hook with internal state
function useModal() {
  const [isOpen, setIsOpen] = useState(false);

  const open = () => setIsOpen(true);
  const close = () => setIsOpen(false);

  return { isOpen, open, close };
}

// ❌ PROBLEM: This entire component re-renders when modal opens/closes
function Dashboard() {
  const { isOpen, open, close } = useModal();

  return (
    <div>
      <Header />  {/* Re-renders unnecessarily */}
      <Sidebar /> {/* Re-renders unnecessarily */}
      <Content /> {/* Re-renders unnecessarily */}
      
      <button onClick={open}>Open Modal</button>
      {isOpen && <Modal onClose={close} />}
    </div>
  );
}
```

**Important:** Moving state to a custom hook makes it less visible, but the component will **still re-render** when that state changes.

### The Props Myth

> **MYTH:** Props changing causes a component to re-render.  
> **REALITY:** A state change in the parent causes children to re-render, **regardless of whether their props changed**.

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Increment: {count}
      </button>
      
      {/* ❌ This re-renders even though it receives no props! */}
      <Child />
    </div>
  );
}

function Child() {
  console.log('Child rendered!'); // Logs every time parent's count changes
  return <div>I have no props!</div>;
}
```

**The only time props matter** for preventing re-renders is when using `React.memo`.

---

## Optimization Strategies

### Moving State Down

**Problem:** State at a high level causes unnecessary re-renders of unrelated components.

**Solution:** Move state closer to where it's actually used.

```jsx
// ❌ BAD: Modal state causes entire Dashboard to re-render
function Dashboard() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <div>
      <Header />           {/* Re-renders unnecessarily */}
      <ComplexChart />     {/* Re-renders unnecessarily */}
      <DataTable />        {/* Re-renders unnecessarily */}
      
      <button onClick={() => setIsModalOpen(true)}>
        Open Settings
      </button>
      
      {isModalOpen && (
        <Modal onClose={() => setIsModalOpen(false)}>
          <SettingsForm />
        </Modal>
      )}
    </div>
  );
}

// ✅ GOOD: Extract modal state to separate component
function Dashboard() {
  return (
    <div>
      <Header />
      <ComplexChart />
      <DataTable />
      <SettingsButton /> {/* Only this component re-renders */}
    </div>
  );
}

function SettingsButton() {
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsModalOpen(true)}>
        Open Settings
      </button>
      
      {isModalOpen && (
        <Modal onClose={() => setIsModalOpen(false)}>
          <SettingsForm />
        </Modal>
      )}
    </>
  );
}
```

### React.memo

`React.memo` is a Higher Order Component that prevents re-renders when props haven't changed.

```jsx
// Without React.memo
function ExpensiveChild({ data }) {
  console.log('ExpensiveChild rendered');
  // ... expensive calculations
  return <div>{data}</div>;
}

// With React.memo
const MemoizedChild = React.memo(function ExpensiveChild({ data }) {
  console.log('MemoizedChild rendered');
  return <div>{data}</div>;
});

function Parent() {
  const [count, setCount] = useState(0);
  const [data] = useState('static data');

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      
      {/* ❌ Re-renders every time, even though data didn't change */}
      <ExpensiveChild data={data} />
      
      {/* ✅ Only re-renders if data prop changes */}
      <MemoizedChild data={data} />
    </div>
  );
}
```

**Note:** Be careful with object/array/function props - they create new references on each render!

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // ❌ New object on every render - memo won't work!
  const config = { theme: 'dark' };

  return <MemoizedChild config={config} />;
}

function Parent() {
  const [count, setCount] = useState(0);

  // ✅ Stable reference - memo works correctly
  const config = useMemo(() => ({ theme: 'dark' }), []);

  return <MemoizedChild config={config} />;
}
```

### Composition Pattern

Pass children as props - they won't re-render when parent state changes!

```jsx
// ✅ BEST: Use composition with children prop
function Dashboard({ children }) {
  // This state only affects the Dashboard component itself
  const [isModalOpen, setIsModalOpen] = useState(false);

  return (
    <div>
      {/* Children are created in parent scope, so they don't re-render */}
      {children}
      
      <button onClick={() => setIsModalOpen(true)}>
        Open Modal
      </button>
      
      {isModalOpen && <Modal onClose={() => setIsModalOpen(false)} />}
    </div>
  );
}

// Usage
function App() {
  return (
    <Dashboard>
      <Header />
      <ComplexChart />
      <DataTable />
    </Dashboard>
  );
}
```

---

## Key Takeaways

1. **Re-renders cascade down:** When a component re-renders, all its children re-render by default
2. **Props don't cause re-renders:** Parent state changes cause re-renders, not prop changes
3. **Custom hooks can hide state:** But the component still re-renders when that state changes
4. **Optimization strategies:**
   - Move state as close as possible to where it's used
   - Use `React.memo` to prevent re-renders when props haven't changed
   - Use composition (children prop) to avoid re-rendering static content
   - Use `useMemo` and `useCallback` to maintain stable references

5. **Don't optimize prematurely:** Re-renders are usually fast enough. Only optimize when you have performance issues!

---

## Additional Resources

- [React Lifecycle Diagram](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)
- [React Rendering Behavior](https://blog.isquaredsoftware.com/2020/05/blogged-answers-a-mostly-complete-guide-to-react-rendering-behavior/)
- [React.dev: Render and Commit](https://react.dev/learn/render-and-commit)


