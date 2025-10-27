# Chapter 4: Memoization and Performance Optimization

## Table of Contents
- [Why Memoization Exists](#why-memoization-exists)
- [React's Shallow Comparison](#reacts-shallow-comparison)
- [The Problem: Recreated References](#the-problem-recreated-references)
- [The Solution: useMemo and useCallback](#the-solution-usememo-and-usecallback)
- [Common Anti-Patterns](#common-anti-patterns)
- [When Memoization Actually Helps](#when-memoization-actually-helps)
- [The Hidden Pitfalls](#the-hidden-pitfalls)
  - [Non-Memoized Objects](#non-memoized-objects)
  - [Spread Props](#spread-props)
  - [Custom Hooks](#custom-hooks)
  - [Children as Props](#children-as-props)
- [Rules of Effective Memoization](#rules-of-effective-memoization)
- [Key Takeaways](#key-takeaways)

---

## Why Memoization Exists

Memoization in React serves one primary purpose: **maintaining stable references** between re-renders.

React uses **shallow comparison** (comparing by reference, not by value) in many places:
- Hook dependencies (`useEffect`, `useMemo`, `useCallback`)
- `React.memo` prop comparison
- Context value changes

When references change unnecessarily, it causes unwanted effects or re-renders. Memoization helps us prevent this.

---

## React's Shallow Comparison

**Shallow comparison** means React checks if two values are the **same reference**, not if they have the same content.

```jsx
// Primitive values - compared by value
const a = 5;
const b = 5;
console.log(a === b); // true

// Objects - compared by reference
const obj1 = { id: 1 };
const obj2 = { id: 1 };
console.log(obj1 === obj2); // false - different objects in memory!

const obj3 = obj1;
console.log(obj1 === obj3); // true - same reference
```

This is crucial to understand for React optimization.

---

## The Problem: Recreated References

Every time a component re-renders, **all its functions and objects are recreated**.

```jsx
function Component() {
  const [count, setCount] = useState(0);

  // This function is RECREATED on every render
  const submit = () => {
    console.log('Submitting...');
  };

  // This object is RECREATED on every render
  const data = { id: 1, name: 'John' };

  useEffect(() => {
    // This runs on EVERY render because submit is a new function each time
    console.log('Effect ran!');
  }, [submit]); // ⚠️ Problem: submit is always "new"

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

**What happens:**
1. Component renders, `submit` function is created
2. User clicks button, `count` updates
3. Component re-renders, **new** `submit` function is created
4. React compares old `submit` vs new `submit` → different references!
5. `useEffect` runs again (even though submit logic didn't change)

---

## The Solution: useMemo and useCallback

### useCallback: Memoize Functions

`useCallback` returns a memoized version of a function that only changes if dependencies change.

```jsx
function Component() {
  const [count, setCount] = useState(0);

  // ✅ Function reference stays the same across re-renders
  const submit = useCallback(() => {
    console.log('Submitting...');
  }, []); // Empty deps = function never recreated

  useEffect(() => {
    // Now this only runs on mount!
    console.log('Effect ran!');
  }, [submit]); // submit reference is stable

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

### useMemo: Memoize Values (Objects, Arrays, etc.)

`useMemo` returns a memoized value that only recalculates if dependencies change.

```jsx
function Component() {
  const [count, setCount] = useState(0);

  // ❌ New object on every render
  const data = { id: 1, name: 'John' };

  // ✅ Same object reference across re-renders
  const memoizedData = useMemo(() => {
    return { id: 1, name: 'John' };
  }, []); // Empty deps = object never recreated

  useEffect(() => {
    console.log('Data changed');
  }, [memoizedData]); // Only runs once on mount

  return <div>Count: {count}</div>;
}
```

### Syntax Recap

```jsx
// useCallback - for functions
const memoizedFunction = useCallback(
  () => {
    // function body
  },
  [dependencies]
);

// useMemo - for values
const memoizedValue = useMemo(
  () => {
    // return value
    return someExpensiveComputation();
  },
  [dependencies]
);

// Note: useCallback(fn, deps) === useMemo(() => fn, deps)
```

---

## Common Anti-Patterns

### Anti-Pattern 1: Memoizing Props for Regular DOM Elements

```jsx
// ❌ USELESS: Memoizing callback for a regular button
function Component() {
  const onClick = useCallback(() => {
    console.log('Clicked');
  }, []);

  // Regular DOM elements don't care about prop stability!
  return <button onClick={onClick}>Click me</button>;
}
```

**Why it's useless:**
- DOM elements (`<button>`, `<div>`, etc.) **always re-render** when parent re-renders
- Props changing doesn't cause re-renders anyway - parent state changes do
- Memoizing `onClick` doesn't prevent the button from re-rendering
- You're just adding complexity with no benefit

```jsx
// ✅ BETTER: Just use inline function
function Component() {
  return (
    <button onClick={() => console.log('Clicked')}>
      Click me
    </button>
  );
}
```

### Anti-Pattern 2: Memoizing Everything "Just in Case"

```jsx
// ❌ BAD: Over-optimization
function Component({ id }) {
  // Unnecessary memoization
  const data = useMemo(() => ({ id }), [id]);
  const handler = useCallback(() => {}, []);
  const value = useMemo(() => id * 2, [id]);

  return <SimpleComponent data={data} onClick={handler} value={value} />;
}
```

**Why it's bad:**
- `useMemo` and `useCallback` have overhead (memory, comparison logic)
- If components aren't expensive or aren't memoized, you're wasting resources
- Makes code harder to read
- Premature optimization

**Rule:** Only memoize when you have a proven performance problem or a specific use case.

---

## When Memoization Actually Helps

Memoization is useful in **exactly two scenarios**:

### Scenario 1: Prop Used in Dependency Array in Child Component

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // ❌ Without memoization
  const fetchData = () => {
    return fetch('/api/data');
  };

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <Child onFetch={fetchData} />
    </div>
  );
}

function Child({ onFetch }) {
  useEffect(() => {
    // This runs on EVERY Parent re-render!
    // Because onFetch is a new function every time
    onFetch().then(data => console.log(data));
  }, [onFetch]);

  return <div>Child Component</div>;
}
```

```jsx
// ✅ With memoization
function Parent() {
  const [count, setCount] = useState(0);

  // Function reference is stable
  const fetchData = useCallback(() => {
    return fetch('/api/data');
  }, []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <Child onFetch={fetchData} />
    </div>
  );
}

function Child({ onFetch }) {
  useEffect(() => {
    // Now this only runs when onFetch actually changes!
    onFetch().then(data => console.log(data));
  }, [onFetch]);

  return <div>Child Component</div>;
}
```

### Scenario 2: Component Wrapped with React.memo

```jsx
// ❌ React.memo is USELESS here
const MemoChild = React.memo(Child);

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      {/* Child still re-renders because data prop has new reference! */}
      <MemoChild data={{ id: 1 }} />
    </div>
  );
}

function Child({ data }) {
  console.log('Child rendered');
  return <div>ID: {data.id}</div>;
}
```

**What happens:**
1. Parent re-renders (count changes)
2. `{ id: 1 }` creates a **new object** with a new reference
3. `React.memo` compares old props vs new props
4. `oldProps.data !== newProps.data` (different references!)
5. Child re-renders anyway

```jsx
// ✅ React.memo WORKS with memoized props
const MemoChild = React.memo(Child);

function Parent() {
  const [count, setCount] = useState(0);

  // Memoize the object
  const data = useMemo(() => ({ id: 1 }), []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      {/* Now Child doesn't re-render! */}
      <MemoChild data={data} />
    </div>
  );
}
```

---

## The Hidden Pitfalls

Ensuring all props are memoized is **harder than it sounds**. Non-memoized values can hide in surprising places.

### Pitfall 1: Non-Memoized Objects

```jsx
const MemoChild = React.memo(Child);

function Parent() {
  const [count, setCount] = useState(0);

  // ✅ This is memoized
  const config = useMemo(() => ({ theme: 'dark' }), []);

  // ❌ But this isn't!
  const settings = { fontSize: 16 };

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      {/* React.memo is broken because settings is always new */}
      <MemoChild config={config} settings={settings} />
    </div>
  );
}
```

**One non-memoized prop ruins the entire memoization!**

### Pitfall 2: Spread Props

This is particularly dangerous because it's hard to spot:

```jsx
const MemoChild = React.memo(Child);

function Component(props) {
  // We don't control what's in props!
  // Some of them might not be memoized
  return <MemoChild {...props} />;
}

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      {/* Passing non-memoized data through Component */}
      <Component data={{ id: 1 }} name="John" />
    </div>
  );
}
```

**What happens:**
1. `Parent` passes `data={{ id: 1 }}` (new object) to `Component`
2. `Component` spreads all props to `MemoChild`
3. `MemoChild` receives non-memoized `data` prop
4. React.memo fails, child re-renders

### Pitfall 3: Custom Hooks

Non-memoized values can hide inside custom hooks!

```jsx
// Custom hook with non-memoized return value
function useUserData(userId) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(setUser);
  }, [userId]);

  // ❌ Returns a new object every render!
  return {
    user,
    isLoading: user === null,
  };
}

const MemoChild = React.memo(Child);

function Parent() {
  const [count, setCount] = useState(0);
  
  // Hook returns new object every render
  const userData = useUserData(1);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      {/* MemoChild re-renders every time! */}
      <MemoChild data={userData} />
    </div>
  );
}
```

```jsx
// ✅ Fixed: Memoize hook return value
function useUserData(userId) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(setUser);
  }, [userId]);

  // Memoize the return object
  return useMemo(() => ({
    user,
    isLoading: user === null,
  }), [user]);
}
```

### Pitfall 4: Children as Props

This is one of the most common pitfalls!

```jsx
const MemoChild = React.memo(Child);

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      
      {/* Children are props! */}
      <MemoChild>
        <div>Hello</div>
      </MemoChild>
    </div>
  );
}
```

**Why it doesn't work:**

Remember, this is equivalent to:
```jsx
<MemoChild children={<div>Hello</div>} />
```

And `<div>Hello</div>` creates a **new element object** on every render:
```jsx
// Every render creates a NEW object
{
  type: 'div',
  props: { children: 'Hello' },
  // ... new reference!
}
```

So `React.memo` sees `children` prop changed and re-renders anyway!

```jsx
// ✅ Solution 1: Memoize the children element
function Parent() {
  const [count, setCount] = useState(0);

  const childElement = useMemo(() => <div>Hello</div>, []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <MemoChild>{childElement}</MemoChild>
    </div>
  );
}

// ✅ Solution 2: Move MemoChild outside (better!)
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <Wrapper />
    </div>
  );
}

const MemoChild = React.memo(Child);

// Element created here, not affected by Parent re-renders
function Wrapper() {
  return (
    <MemoChild>
      <div>Hello</div>
    </MemoChild>
  );
}
```

### Complex Real-World Example: Everything Wrong

```jsx
// ❌ This looks memoized but isn't!
const MemoChild = React.memo(Child);

function useConfig() {
  // Non-memoized object from hook
  return {
    theme: 'dark',
    layout: 'grid',
  };
}

function Parent(externalProps) {
  const [count, setCount] = useState(0);
  const config = useConfig(); // Non-memoized!

  const handleClick = useCallback(() => {
    console.log('Clicked');
  }, []); // This IS memoized

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      
      <MemoChild
        {...externalProps}      // Might contain non-memoized props
        config={config}          // Non-memoized from hook
        onClick={handleClick}    // Memoized ✓
      >
        <div>Content</div>       {/* Non-memoized element! */}
      </MemoChild>
    </div>
  );
}

// Child WILL re-render on every Parent re-render!
// Reasons: config, externalProps, and children are not memoized
```

```jsx
// ✅ Properly memoized version
const MemoChild = React.memo(Child);

function useConfig() {
  // Memoize the return value
  return useMemo(() => ({
    theme: 'dark',
    layout: 'grid',
  }), []);
}

function Parent(externalProps) {
  const [count, setCount] = useState(0);
  const config = useConfig(); // Now memoized

  const handleClick = useCallback(() => {
    console.log('Clicked');
  }, []);

  // Memoize children
  const childContent = useMemo(() => <div>Content</div>, []);

  // Memoize spread props
  const memoizedExternalProps = useMemo(() => externalProps, [externalProps]);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      
      <MemoChild
        {...memoizedExternalProps}
        config={config}
        onClick={handleClick}
      >
        {childContent}
      </MemoChild>
    </div>
  );
}
```

**Reality check:** At this point, you might want to reconsider if memoization is worth it! Often, the better solution is restructuring your components.

---

## Rules of Effective Memoization

### Rule 1: Memoize with Purpose

Only memoize when:
- Prop is used in dependency array in child
- Component is wrapped with `React.memo`
- You have a proven performance problem

### Rule 2: All Props Must Be Memoized

For `React.memo` to work, **ALL** props (including children) must have stable references.

```jsx
// One non-memoized prop ruins everything
<MemoChild
  data={memoizedData}           // ✓ Memoized
  onClick={memoizedCallback}    // ✓ Memoized
  config={{ theme: 'dark' }}    // ✗ NOT memoized - breaks everything!
/>
```

### Rule 3: Watch Out for Hidden Non-Memoized Values

Check these places:
- Custom hooks return values
- Spread props (`{...props}`)
- Children elements
- Context values
- Inline objects/arrays/functions

### Rule 4: Consider Component Structure First

Often, restructuring is better than memoization:

```jsx
// ❌ Trying to memoize everything
const MemoExpensive = React.memo(ExpensiveComponent);

function Parent() {
  const [count, setCount] = useState(0);
  const data = useMemo(() => ({ id: 1 }), []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <MemoExpensive data={data} />
    </div>
  );
}

// ✅ Better: Move state down
function Parent() {
  return (
    <div>
      <Counter />
      <ExpensiveComponent data={{ id: 1 }} />
    </div>
  );
}

function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

### Rule 5: Measure Before and After

Use React DevTools Profiler to verify your optimization actually helps:

```jsx
// Wrap in Profiler to measure
import { Profiler } from 'react';

<Profiler id="MyComponent" onRender={onRenderCallback}>
  <MyComponent />
</Profiler>
```

---

## Key Takeaways

1. **Memoization maintains stable references** across re-renders
2. **React uses shallow comparison** (by reference, not value)
3. **Functions and objects are recreated** on every render by default
4. **`useCallback`** memoizes functions
5. **`useMemo`** memoizes values (objects, arrays, expensive calculations)
6. **Anti-pattern**: Memoizing props for regular DOM elements (useless)
7. **Memoization is useful in exactly two cases**:
   - Prop used in dependency array in child component
   - Component wrapped with `React.memo`
8. **For `React.memo` to work, ALL props must be memoized** (including children!)
9. **Hidden pitfalls**: Non-memoized values in hooks, spread props, children
10. **Better solution often**: Restructure components (move state down, composition)
11. **Don't over-optimize**: Memoization has overhead, only use when needed
12. **Measure performance**: Use React DevTools Profiler to verify improvements

---

## Decision Tree: Should I Memoize?

```
Is the prop a function or object?
│
├─ YES → Is it used in a dependency array?
│   │
│   ├─ YES → ✅ Use useCallback/useMemo
│   │
│   └─ NO → Is the component wrapped with React.memo?
│       │
│       ├─ YES → Are ALL other props also memoized?
│       │   │
│       │   ├─ YES → ✅ Use useCallback/useMemo
│       │   │
│       │   └─ NO → ❌ Won't work, don't bother
│       │
│       └─ NO → ❌ Don't memoize
│
└─ NO (primitive) → ❌ Don't memoize
```

---

## Visual Summary

```jsx
// ❌ USELESS MEMOIZATION
function Component() {
  const onClick = useCallback(() => {}, []);
  return <button onClick={onClick}>Click</button>;
  // Regular DOM elements don't benefit from memoization
}

// ✅ USEFUL MEMOIZATION #1: Dependency Array
function Parent() {
  const fetchData = useCallback(() => fetch('/api'), []);
  return <Child onFetch={fetchData} />;
}
function Child({ onFetch }) {
  useEffect(() => { onFetch(); }, [onFetch]); // Stable reference!
}

// ✅ USEFUL MEMOIZATION #2: React.memo
const MemoChild = React.memo(Child);
function Parent() {
  const data = useMemo(() => ({ id: 1 }), []);
  return <MemoChild data={data} />; // Won't re-render unnecessarily
}

// ❌ BROKEN MEMOIZATION: Children not memoized
const MemoChild = React.memo(Child);
function Parent() {
  return (
    <MemoChild>
      <div>Hello</div> {/* New element every render! */}
    </MemoChild>
  );
}
```

---

## Additional Resources

- [React Documentation: useMemo](https://react.dev/reference/react/useMemo)
- [React Documentation: useCallback](https://react.dev/reference/react/useCallback)
- [React Documentation: React.memo](https://react.dev/reference/react/memo)
- [Before You memo()](https://overreacted.io/before-you-memo/)
- [React DevTools Profiler](https://react.dev/learn/react-developer-tools#profiler)


