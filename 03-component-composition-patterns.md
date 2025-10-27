# Chapter 3: Component Composition Patterns

## Table of Contents
- [The Problem: Props Explosion](#the-problem-props-explosion)
- [Solution 1: Elements as Props](#solution-1-elements-as-props)
- [Working with React.cloneElement](#working-with-reactcloneelement)
- [Performance Considerations](#performance-considerations)
- [Real-World Example: React Router](#real-world-example-react-router)
- [Advanced Composition Patterns](#advanced-composition-patterns)
  - [Compound Components](#compound-components)
  - [Render Props](#render-props)
  - [Slot Pattern](#slot-pattern)
- [Best Practices](#best-practices)
- [Key Takeaways](#key-takeaways)

---

## The Problem: Props Explosion

How can we make our components more generic and reusable?

Let's say we have a `Button` component. A button can have different colors, fonts, sizes, icons, variants, and more. Our first instinct might be to pass all of these as props.

```jsx
// ❌ PROBLEM: Props explosion - too many props to manage!
function Button({
  children,
  color,
  size,
  variant,
  icon,
  iconPosition,
  iconSize,
  iconColor,
  disabled,
  loading,
  loadingIcon,
  tooltip,
  onClick,
  // ... the list goes on
}) {
  return (
    <button
      className={`btn btn-${color} btn-${size} btn-${variant}`}
      disabled={disabled || loading}
      onClick={onClick}
    >
      {iconPosition === 'left' && icon && (
        <span className={`icon icon-${iconSize} color-${iconColor}`}>
          {icon}
        </span>
      )}
      {loading ? loadingIcon : children}
      {iconPosition === 'right' && icon && (
        <span className={`icon icon-${iconSize} color-${iconColor}`}>
          {icon}
        </span>
      )}
    </button>
  );
}

// Usage becomes overwhelming:
<Button
  color="primary"
  size="large"
  variant="solid"
  icon="🔍"
  iconPosition="left"
  iconSize="medium"
  iconColor="white"
  onClick={handleClick}
>
  Search
</Button>
```

**Problems with this approach:**
1. Too many props to remember
2. Hard to maintain and extend
3. Icons are just strings - what if we need complex icon components?
4. Difficult to customize individual parts
5. Component becomes a "God component" trying to handle everything

---

## Solution 1: Elements as Props

Instead of passing primitive values, we can **pass React elements as props**. This gives us much more flexibility.

```jsx
// ✅ BETTER: Pass elements as props
function Button({ children, leftIcon, rightIcon, isLoading, onClick }) {
  return (
    <button className="btn" onClick={onClick}>
      {leftIcon && <span className="btn-icon-left">{leftIcon}</span>}
      {isLoading ? <Spinner /> : children}
      {rightIcon && <span className="btn-icon-right">{rightIcon}</span>}
    </button>
  );
}

// Usage is much cleaner and more flexible:
<Button
  leftIcon={<SearchIcon size={20} color="blue" />}
  onClick={handleSearch}
>
  Search
</Button>

// Or with custom icon components:
<Button
  leftIcon={<CustomAnimatedIcon />}
  rightIcon={<ArrowIcon direction="right" />}
>
  Continue
</Button>

// Or even with multiple elements:
<Button
  leftIcon={
    <div className="icon-group">
      <StarIcon />
      <Badge count={5} />
    </div>
  }
>
  Favorites
</Button>
```

### Why This Works Better

1. **Flexibility**: Users can pass any element they want
2. **Simplicity**: Fewer props to manage
3. **Composability**: Elements can be composed from other components
4. **Separation of Concerns**: Icon complexity is handled where it's created, not in Button

---

## Working with React.cloneElement

Sometimes you want to **enhance** the element passed as a prop - add default props, override styles, or inject behavior.

This is where `React.cloneElement` comes in handy.

### Basic Usage

```jsx
// Clone an element and add/override props
const element = <Icon color="blue" size={20} />;

const clonedElement = React.cloneElement(
  element,
  { size: 30, className: 'custom-icon' }
  // Result: <Icon color="blue" size={30} className="custom-icon" />
);
```

### Practical Example: Button with Icon Enhancement

```jsx
function Button({ children, icon, iconPosition = 'left', onClick }) {
  // Clone the icon element and add consistent styling
  const enhancedIcon = icon && React.cloneElement(icon, {
    // Merge with existing props
    className: `btn-icon ${icon.props.className || ''}`,
    size: icon.props.size || 18,
    // Add aria-hidden for accessibility
    'aria-hidden': true,
  });

  return (
    <button className="btn" onClick={onClick}>
      {iconPosition === 'left' && enhancedIcon}
      <span className="btn-content">{children}</span>
      {iconPosition === 'right' && enhancedIcon}
    </button>
  );
}

// Usage:
<Button icon={<SearchIcon color="primary" />}>
  Search
</Button>
// Renders: <SearchIcon color="primary" size={18} className="btn-icon" aria-hidden />
```

### Merging Props Safely

```jsx
function Card({ icon, title, children }) {
  // Get default props
  const defaultIconProps = {
    size: 24,
    className: 'card-icon',
    'aria-hidden': true,
  };

  // Clone and merge props - icon's props take precedence
  const enhancedIcon = icon && React.cloneElement(icon, {
    ...defaultIconProps,
    ...icon.props, // Original props override defaults
    // Special handling for className to merge both
    className: `${defaultIconProps.className} ${icon.props.className || ''}`.trim(),
  });

  return (
    <div className="card">
      <div className="card-header">
        {enhancedIcon}
        <h3>{title}</h3>
      </div>
      <div className="card-body">{children}</div>
    </div>
  );
}

// Usage:
<Card
  icon={<StarIcon color="gold" size={32} />}
  title="Premium Feature"
>
  This is a premium feature!
</Card>
// Icon will have: size={32} (from user), color="gold" (from user), 
// className="card-icon", aria-hidden={true}
```

### Real Example: List Item with Custom Icons

```jsx
function ListItem({ icon, children, onClick }) {
  // Clone icon and ensure it has consistent styling
  const styledIcon = icon && React.cloneElement(icon, {
    size: icon.props.size || 20,
    className: `list-icon ${icon.props.className || ''}`,
    style: {
      marginRight: '12px',
      ...icon.props.style, // Preserve user's styles
    },
  });

  return (
    <li className="list-item" onClick={onClick}>
      {styledIcon}
      {children}
    </li>
  );
}

// Usage:
<ul>
  <ListItem icon={<HomeIcon />}>Home</ListItem>
  <ListItem icon={<SettingsIcon color="blue" />}>Settings</ListItem>
  <ListItem icon={<UserIcon size={24} />}>Profile</ListItem>
</ul>
```

---

## Performance Considerations

### Creating Elements is Cheap

You might wonder: **"What if I pass an element as a prop but don't use it? Isn't that wasteful?"**

**The answer is NO.** Creating elements is very cheap!

```jsx
function Container({ icon, showIcon, children }) {
  // Even if showIcon is false, creating the icon element is not expensive
  return (
    <div className="container">
      {showIcon && icon}
      {children}
    </div>
  );
}

// Usage - icon element is created but not rendered
<Container
  icon={<ComplexExpensiveIcon />}  // Just creates an object
  showIcon={false}                  // Icon is not rendered
>
  Content
</Container>
```

**Why it's not expensive:**

1. When you write `<ComplexExpensiveIcon />`, React just creates a **plain JavaScript object**:
```jsx
{
  type: ComplexExpensiveIcon,
  props: {},
  // ... other properties
}
```

2. The `ComplexExpensiveIcon` **function is NOT called** yet
3. No rendering happens, no effects run, no DOM is created
4. It's only when the element appears in the **return tree** and React processes it that rendering occurs

### When It Becomes Expensive

```jsx
// ❌ This is cheap - just object creation
const iconElement = <ExpensiveIcon />;

// ✅ This is expensive - component actually renders
function App() {
  const iconElement = <ExpensiveIcon />;
  
  return (
    <div>
      {iconElement} {/* NOW it's rendered - function is called */}
    </div>
  );
}
```

### Conditional Rendering is Efficient

```jsx
function TabPanel({ tabs, activeTab }) {
  return (
    <div className="tab-panel">
      {tabs.map(tab => (
        <div key={tab.id}>
          {/* All tab.content elements are created (cheap) */}
          {/* But only active tab is rendered (expensive) */}
          {tab.id === activeTab && tab.content}
        </div>
      ))}
    </div>
  );
}

// Usage:
<TabPanel
  activeTab="home"
  tabs={[
    { id: 'home', content: <HomeTab /> },
    { id: 'profile', content: <ProfileTab /> },
    { id: 'settings', content: <SettingsTab /> },
  ]}
/>
// Only HomeTab's function is called and rendered
// ProfileTab and SettingsTab elements exist as objects, but don't render
```

---

## Real-World Example: React Router

React Router uses this exact pattern! You pass elements as props, but only the matching route renders.

```jsx
import { Routes, Route } from 'react-router-dom';

function App() {
  return (
    <Routes>
      {/* All these elements are created (cheap) */}
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
      <Route path="/contact" element={<Contact />} />
      <Route path="/dashboard" element={<Dashboard />} />
      
      {/* Only the matching route's element actually renders! */}
    </Routes>
  );
}
```

**How it works:**

1. All `<Route>` elements are created - just objects
2. React Router looks at the current URL
3. Only the matching route's `element` prop is rendered
4. Other elements stay as objects, their components never execute

This allows you to declare all routes upfront without performance penalty!

### Custom Router-Like Component

```jsx
function Switcher({ cases, value }) {
  // Find the matching case
  const matchedCase = cases.find(c => c.when === value);
  
  // Only render the matched element
  return matchedCase ? matchedCase.render : null;
}

// Usage:
function App() {
  const [view, setView] = useState('list');
  
  return (
    <Switcher
      value={view}
      cases={[
        { when: 'list', render: <ListView /> },
        { when: 'grid', render: <GridView /> },
        { when: 'table', render: <TableView /> },
      ]}
    />
  );
  // All view elements created, but only the active one renders
}
```

---

## Advanced Composition Patterns

### Compound Components

Create components that work together while sharing internal state.

```jsx
// Compound component pattern
function Menu({ children }) {
  const [isOpen, setIsOpen] = useState(false);
  const [selectedItem, setSelectedItem] = useState(null);

  return (
    <MenuContext.Provider value={{ isOpen, setIsOpen, selectedItem, setSelectedItem }}>
      <div className="menu">{children}</div>
    </MenuContext.Provider>
  );
}

Menu.Button = function MenuButton({ children }) {
  const { isOpen, setIsOpen } = useContext(MenuContext);
  return (
    <button onClick={() => setIsOpen(!isOpen)} className="menu-button">
      {children}
    </button>
  );
};

Menu.Items = function MenuItems({ children }) {
  const { isOpen } = useContext(MenuContext);
  return isOpen ? <div className="menu-items">{children}</div> : null;
};

Menu.Item = function MenuItem({ children, onClick }) {
  const { setSelectedItem, setIsOpen } = useContext(MenuContext);
  
  const handleClick = () => {
    setSelectedItem(children);
    setIsOpen(false);
    onClick?.();
  };

  return (
    <button onClick={handleClick} className="menu-item">
      {children}
    </button>
  );
};

// Usage:
<Menu>
  <Menu.Button>Options</Menu.Button>
  <Menu.Items>
    <Menu.Item onClick={() => console.log('Edit')}>Edit</Menu.Item>
    <Menu.Item onClick={() => console.log('Delete')}>Delete</Menu.Item>
    <Menu.Item onClick={() => console.log('Share')}>Share</Menu.Item>
  </Menu.Items>
</Menu>
```

### Render Props

Pass rendering logic as a function for maximum flexibility.

```jsx
function DataFetcher({ url, render }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err);
        setLoading(false);
      });
  }, [url]);

  // Call render prop with state
  return render({ data, loading, error });
}

// Usage:
<DataFetcher
  url="/api/users"
  render={({ data, loading, error }) => {
    if (loading) return <Spinner />;
    if (error) return <Error message={error.message} />;
    return (
      <ul>
        {data.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    );
  }}
/>
```

### Slot Pattern

Define specific "slots" where content can be placed.

```jsx
function PageLayout({ header, sidebar, content, footer }) {
  return (
    <div className="page-layout">
      <header className="header">{header}</header>
      <div className="main">
        <aside className="sidebar">{sidebar}</aside>
        <main className="content">{content}</main>
      </div>
      <footer className="footer">{footer}</footer>
    </div>
  );
}

// Usage:
<PageLayout
  header={
    <div>
      <Logo />
      <Navigation />
    </div>
  }
  sidebar={
    <div>
      <UserProfile />
      <MenuList />
    </div>
  }
  content={
    <div>
      <h1>Main Content</h1>
      <Article />
    </div>
  }
  footer={<Copyright />}
/>
```

---

## Best Practices

### 1. Use Elements for Complex, Flexible Content

```jsx
// ✅ Good: Complex icons as elements
<Button icon={<Icon name="search" animate pulse color="blue" />}>
  Search
</Button>

// ❌ Bad: Too many primitive props
<Button
  iconName="search"
  iconAnimate
  iconPulse
  iconColor="blue"
>
  Search
</Button>
```

### 2. Provide Sensible Defaults with cloneElement

```jsx
function Alert({ icon, children, variant = 'info' }) {
  const defaultIconProps = {
    size: 20,
    color: variant === 'error' ? 'red' : variant === 'warning' ? 'orange' : 'blue',
  };

  const enhancedIcon = icon && React.cloneElement(icon, {
    ...defaultIconProps,
    ...icon.props,
  });

  return (
    <div className={`alert alert-${variant}`}>
      {enhancedIcon}
      {children}
    </div>
  );
}
```

### 3. Document Element Props with PropTypes or TypeScript

```typescript
// TypeScript
interface ButtonProps {
  children: React.ReactNode;
  icon?: React.ReactElement;
  onClick?: () => void;
}

function Button({ children, icon, onClick }: ButtonProps) {
  // ...
}

// Or PropTypes
Button.propTypes = {
  children: PropTypes.node.isRequired,
  icon: PropTypes.element,
  onClick: PropTypes.func,
};
```

### 4. Consider Default Slots

```jsx
function Card({ icon, title, children, actions }) {
  return (
    <div className="card">
      <div className="card-header">
        {icon}
        <h3>{title}</h3>
      </div>
      <div className="card-body">
        {children}
      </div>
      {actions && (
        <div className="card-actions">
          {actions}
        </div>
      )}
    </div>
  );
}

// Default actions
Card.defaultProps = {
  actions: (
    <>
      <button>Cancel</button>
      <button>OK</button>
    </>
  ),
};
```

### 5. Avoid Cloning Too Deeply

```jsx
// ❌ Bad: Cloning children of children
function Container({ children }) {
  return React.Children.map(children, child => 
    React.cloneElement(child, {
      children: React.Children.map(child.props.children, grandchild =>
        React.cloneElement(grandchild, { /* ... */ })
      )
    })
  );
}

// ✅ Good: Use Context for deep prop sharing
const ThemeContext = React.createContext();

function Container({ children }) {
  return (
    <ThemeContext.Provider value={{ color: 'blue', size: 'large' }}>
      {children}
    </ThemeContext.Provider>
  );
}
```

---

## Key Takeaways

1. **Elements as props** solve the "props explosion" problem
2. **Creating elements is cheap** - just creates JavaScript objects
3. **Rendering is expensive** - only happens when element is in the return tree
4. **React.cloneElement** lets you enhance elements with additional props
5. **Conditional rendering is efficient** - unused elements don't render
6. **React Router** uses this pattern - all routes defined upfront, only matched route renders
7. **Composition patterns**:
   - **Compound components**: Related components sharing state
   - **Render props**: Pass rendering logic as a function
   - **Slot pattern**: Named slots for specific content areas
8. **Best practices**:
   - Use elements for complex, flexible content
   - Provide sensible defaults with cloneElement
   - Document with TypeScript or PropTypes
   - Avoid deep cloning, use Context instead

---

## Visual Summary

```jsx
// Props Explosion ❌
<Button
  icon="search"
  iconSize={20}
  iconColor="blue"
  iconPosition="left"
/>

// Elements as Props ✅
<Button
  icon={<SearchIcon size={20} color="blue" />}
  iconPosition="left"
/>

// With Enhancement ✨
function Button({ icon }) {
  const enhanced = React.cloneElement(icon, {
    className: 'btn-icon',
    ...icon.props
  });
  return <button>{enhanced}</button>;
}
```

---

## Additional Resources

- [React Documentation: Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [React Documentation: cloneElement](https://react.dev/reference/react/cloneElement)
- [React Documentation: Children utilities](https://react.dev/reference/react/Children)
- [Compound Components Pattern](https://kentcdodds.com/blog/compound-components-with-react-hooks)
- [Advanced React Patterns](https://javascript.plainenglish.io/5-advanced-react-patterns-a6b7624267a6)


