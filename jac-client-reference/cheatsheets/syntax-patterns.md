# JAC-Client: Syntax & Patterns Cheat Sheet

**Quick Reference** | **Version**: 1.0 | **Print-Friendly**

---

## Basic Syntax Comparison

| Concept | JavaScript | JAC-Client |
|---------|-----------|------------|
| **Variable** | `const x = 5` | `x = 5` |
| **State** | `const [x, setX] = useState(0)` | `[x, setX] = useState(0)` |
| **Function** | `function fn() {}` | `def fn() -> any {}` |
| **Arrow function** | `() => {}` | `lambda -> None {}` |
| **Arrow (short)** | `() => doIt()` | `lambda: doIt()` |
| **Ternary** | `a ? b : c` | `(b) if a else (c)` |
| **AND** | `&&` | `and` |
| **OR** | `\|\|` | `or` |
| **NOT** | `!x` | `not x` |
| **Boolean** | `true / false` | `True / False` |
| **Null** | `null` | `None` |
| **Object** | `{ key: val }` | `{ "key": val }` |
| **Property** | `obj.key` | `obj["key"]` |
| **For loop** | `for(let i=0; i<5; i++)` | `for i=0 to i<5 by i+=1` |
| **For-of** | `for(x of arr)` | `for x in arr` |
| **Comment** | `// comment` | `# comment` |

---

## Component Structure

### Basic Component

**JavaScript:**
```jsx
function MyComponent() {
  return <div>Hello</div>;
}
```

**JAC:**
```jac
cl {
    def MyComponent() -> any {
        return <div>Hello</div>;
    }
}
```

---

### Component with Props

**JavaScript:**
```jsx
function Greeting({ name, age }) {
  return <h1>Hello {name}, age {age}</h1>;
}
```

**JAC:**
```jac
cl {
    def Greeting(props: dict) -> any {
        name = props["name"];
        age = props["age"];
        return <h1>Hello {name}, age {age}</h1>;
    }
}
```

---

### Component with State

**JavaScript:**
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>
    Count: {count}
  </button>;
}
```

**JAC:**
```jac
cl {
    def Counter() -> any {
        [count, setCount] = useState(0);
        return <button onClick={lambda: setCount(count + 1)}>
            Count: {count}
        </button>;
    }
}
```

---

## Import/Export Patterns

### Named Imports

```jac
# From npm packages
cl import from react { useState, useEffect }
cl import from "react-dom" { render }

# From local files
cl import from .components.Button { Button }
cl import from ..utils { formatDate }

# Multiple imports
cl import from lodash { map, filter, reduce }
```

---

### Default Imports

```jac
cl import from react { default as React }
cl import from axios { default as axios }
```

---

### Namespace Imports

```jac
cl import from lodash { * as _ }
cl import from "react-router-dom" { * as Router }
```

---

### Mixed Imports

```jac
cl import from react { default as React, useState, useEffect }
```

---

### Import Aliases

```jac
cl import from axios { get as httpGet, post as httpPost }
```

---

### Scoped Packages

```jac
cl import from "@mui/material" { Button, TextField }
cl import from "@company/ui-kit" { Card }
```

---

### Path Aliases (from jac.toml)

```jac
# Requires: [plugins.client.vite.resolve.alias]
# "@components" = "./src/components"

cl import from '@components/Button' { Button }
cl import from '@utils/format' { formatDate }
cl import from '@hooks/useAuth' { useAuth }
```

---

### Exports

```jac
# Public export (available to other modules)
cl def:pub MyComponent() -> any { ... }

# Not exported
cl def helperFunction() -> any { ... }

# Global export
cl glob:pub API_URL = "https://api.example.com"
```

---

## React Hooks

### useState

**JavaScript:**
```jsx
const [count, setCount] = useState(0);
const [name, setName] = useState("John");
const [user, setUser] = useState({ name: "John", age: 30 });
```

**JAC:**
```jac
[count, setCount] = useState(0);
[name, setName] = useState("John");
[user, setUser] = useState({ "name": "John", "age": 30 });
```

---

### useEffect

**JavaScript:**
```jsx
// Run once on mount
useEffect(() => {
  fetchData();
}, []);

// Run when deps change
useEffect(() => {
  fetchUser(userId);
}, [userId]);
```

**JAC:**
```jac
# Run once on mount
useEffect(lambda -> None {
    fetchData();
}, []);

# Run when deps change
useEffect(lambda -> None {
    fetchUser(userId);
}, [userId]);
```

---

### useCallback

**JavaScript:**
```jsx
const handleClick = useCallback(() => {
  doSomething(a, b);
}, [a, b]);
```

**JAC:**
```jac
handleClick = useCallback(lambda -> None {
    doSomething(a, b);
}, [a, b]);
```

---

### useMemo

**JavaScript:**
```jsx
const expensiveValue = useMemo(() => {
  return computeExpensiveValue(a, b);
}, [a, b]);
```

**JAC:**
```jac
expensiveValue = useMemo(lambda -> any {
    return computeExpensiveValue(a, b);
}, [a, b]);
```

---

### useRef

**JavaScript:**
```jsx
const inputRef = useRef(null);
<input ref={inputRef} />
```

**JAC:**
```jac
inputRef = useRef(None);
<input ref={inputRef} />
```

---

### Custom Hook

**JavaScript:**
```jsx
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  const increment = () => setCount(count + 1);
  return { count, increment };
}
```

**JAC:**
```jac
cl {
    def useCounter(initialValue: int = 0) -> dict {
        [count, setCount] = useState(initialValue);
        def increment() -> None {
            setCount(count + 1);
        }
        return { "count": count, "increment": increment };
    }
}
```

---

## Event Handling

### Click Events

**JavaScript:**
```jsx
<button onClick={() => handleClick()}>Click</button>
<button onClick={handleClick}>Click</button>
```

**JAC:**
```jac
<button onClick={lambda: handleClick()}>Click</button>
<button onClick={handleClick}>Click</button>
```

---

### Form Events

**JavaScript:**
```jsx
function handleSubmit(e) {
  e.preventDefault();
  console.log("Submitted");
}

<form onSubmit={handleSubmit}>
  <input onChange={(e) => setValue(e.target.value)} />
</form>
```

**JAC:**
```jac
def handleSubmit(e: any) -> None {
    e.preventDefault();
    print("Submitted");
}

<form onSubmit={handleSubmit}>
    <input onChange={lambda e: setValue(e.target.value)} />
</form>
```

---

### Keyboard Events

**JavaScript:**
```jsx
<input
  onKeyDown={(e) => {
    if (e.key === 'Enter') submit();
  }}
/>
```

**JAC:**
```jac
<input
    onKeyDown={lambda e -> None {
        if e.key == 'Enter' {
            submit();
        }
    }}
/>
```

---

## Conditional Rendering

### Ternary

**JavaScript:**
```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```

**JAC:**
```jac
{(<Dashboard />) if isLoggedIn else (<Login />)}
```

---

### Logical AND

**JavaScript:**
```jsx
{isLoggedIn && <Dashboard />}
```

**JAC:**
```jac
{isLoggedIn and <Dashboard />}
```

---

### Logical OR

**JavaScript:**
```jsx
{user || "Guest"}
```

**JAC:**
```jac
{user or "Guest"}
```

---

### If-Else Block

**JAC:**
```jac
def render() -> any {
    if isLoggedIn {
        return <Dashboard />;
    } else {
        return <Login />;
    }
}
```

---

## Lists and Loops

### Map

**JavaScript:**
```jsx
{items.map((item, index) => (
  <div key={index}>{item.name}</div>
))}
```

**JAC:**
```jac
{items.map(lambda item, index -> any {
    return <div key={index}>{item["name"]}</div>;
})}
```

---

### Filter

**JavaScript:**
```jsx
const activeItems = items.filter(item => item.active);
```

**JAC:**
```jac
activeItems = items.filter(lambda item -> bool {
    return item["active"];
});
```

---

### For-In Loop

**JAC:**
```jac
result = [];
for item in items {
    result.append(item["name"]);
}
```

---

## Backend Communication

### Call Backend Walker

**JAC:**
```jac
cl import from '@jac-client/utils' { jacSpawn }

cl {
    def MyComponent() -> any {
        [data, setData] = useState(None);

        async def fetchData() -> None {
            result = await jacSpawn("get_users", "root", {});
            setData(result);
        }

        useEffect(lambda: fetchData(), []);

        return <div>{data}</div>;
    }
}
```

---

### Authentication

**JAC:**
```jac
cl import from '@jac-client/utils' { jacLogin, jacLogout, jacIsLoggedIn }

cl {
    async def handleLogin() -> None {
        success = await jacLogin(username, password);
        if success {
            print("Logged in!");
        }
    }

    def handleLogout() -> None {
        jacLogout();
    }

    def render() -> any {
        if jacIsLoggedIn() {
            return <Dashboard />;
        } else {
            return <Login />;
        }
    }
}
```

---

## Routing

### Setup Router

**JAC:**
```jac
cl import from '@jac-client/utils' {
    Router, Routes, Route, Link, Navigate
}

cl {
    def app() -> any {
        return <Router>
            <nav>
                <Link to="/">Home</Link>
                <Link to="/about">About</Link>
            </nav>

            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
            </Routes>
        </Router>;
    }
}
```

---

### Programmatic Navigation

**JAC:**
```jac
cl import from '@jac-client/utils' { navigate, useNavigate }

cl {
    def MyComponent() -> any {
        # Using navigate function
        def goToHome() -> None {
            navigate("/");
        }

        # OR using useNavigate hook
        navigateFn = useNavigate();
        def goToAbout() -> None {
            navigateFn("/about");
        }

        return <div>
            <button onClick={goToHome}>Home</button>
            <button onClick={goToAbout}>About</button>
        </div>;
    }
}
```

---

### Route Parameters

**JAC:**
```jac
cl import from '@jac-client/utils' { useParams, useLocation }

cl {
    def UserProfile() -> any {
        params = useParams();
        userId = params["id"];

        location = useLocation();
        currentPath = location.pathname;

        return <div>
            <h1>User ID: {userId}</h1>
            <p>Path: {currentPath}</p>
        </div>;
    }
}
```

---

## Styling

### Inline Styles

**JavaScript:**
```jsx
<div style={{ color: 'red', fontSize: '16px' }}>Text</div>
```

**JAC:**
```jac
<div style={{ "color": "red", "fontSize": "16px" }}>Text</div>
```

---

### CSS Import

**JAC:**
```jac
cl import "./styles.css"

cl {
    def MyComponent() -> any {
        return <div className="container">Content</div>;
    }
}
```

---

### CSS Modules (if configured)

**JAC:**
```jac
cl import styles from "./Button.module.css"

cl {
    def Button() -> any {
        return <button className={styles.btn}>Click</button>;
    }
}
```

---

## Common Patterns

### Form with Controlled Inputs

**JAC:**
```jac
cl {
    def ContactForm() -> any {
        [name, setName] = useState("");
        [email, setEmail] = useState("");

        def handleSubmit(e: any) -> None {
            e.preventDefault();
            print("Name:", name);
            print("Email:", email);
        }

        return <form onSubmit={handleSubmit}>
            <input
                value={name}
                onChange={lambda e: setName(e.target.value)}
                placeholder="Name"
            />
            <input
                value={email}
                onChange={lambda e: setEmail(e.target.value)}
                placeholder="Email"
            />
            <button type="submit">Submit</button>
        </form>;
    }
}
```

---

### Loading State

**JAC:**
```jac
cl {
    def DataComponent() -> any {
        [data, setData] = useState(None);
        [loading, setLoading] = useState(True);

        async def fetchData() -> None {
            setLoading(True);
            result = await jacSpawn("get_data", "root", {});
            setData(result);
            setLoading(False);
        }

        useEffect(lambda: fetchData(), []);

        if loading {
            return <div>Loading...</div>;
        }

        return <div>{data}</div>;
    }
}
```

---

### Error Handling

**JAC:**
```jac
cl {
    def DataComponent() -> any {
        [data, setData] = useState(None);
        [error, setError] = useState(None);

        async def fetchData() -> None {
            try {
                result = await jacSpawn("get_data", "root", {});
                setData(result);
            } except Exception as e {
                setError(str(e));
            }
        }

        useEffect(lambda: fetchData(), []);

        if error {
            return <div>Error: {error}</div>;
        }

        return <div>{data}</div>;
    }
}
```

---

## Entry Point Structure

### Required Entry Point

**src/app.jac:**
```jac
cl {
    def app() -> any {
        return <div>
            <h1>My App</h1>
        </div>;
    }
}
```

**Function MUST be named `app` (lowercase)**

---

### With Imports

**src/app.jac:**
```jac
cl import from react { useState }
cl import from '@jac-client/utils' { Router, Routes, Route }
cl import from .components.Header { Header }
cl import from .pages.Home { Home }

cl {
    def app() -> any {
        return <div>
            <Header />
            <Router>
                <Routes>
                    <Route path="/" element={<Home />} />
                </Routes>
            </Router>
        </div>;
    }
}
```

---

## Type Hints

### Function Signatures

```jac
# Return type
def myFunction() -> any { ... }
def getString() -> str { ... }
def getNumber() -> int { ... }
def getBoolean() -> bool { ... }
def noReturn() -> None { ... }

# With parameters
def greet(name: str) -> str { ... }
def add(a: int, b: int) -> int { ... }
def process(data: dict) -> any { ... }
```

---

### Variable Types

```jac
name: str = "John"
age: int = 30
active: bool = True
user: dict = { "name": "John" }
items: list = [1, 2, 3]
value: any = "anything"
```

---

## Quick Tips

### ✅ Do

```jac
# Use def for functions
def myFunction() -> any { ... }

# Use lambda for inline functions
onClick={lambda: doSomething()}

# Use dict for objects
user = { "name": "John", "age": 30 }

# Use True/False (capitalized)
isActive = True

# Use None for null
value = None

# Use and/or/not for logic
if isActive and not isDisabled { ... }
```

---

### ❌ Don't

```jac
# Don't use function keyword
function myFunction() { ... }  # Wrong

# Don't use arrow functions
onClick={() => doSomething()}  # Wrong

# Don't use unquoted object keys
user = { name: "John" }  # Wrong

# Don't use lowercase booleans
isActive = true  # Wrong

# Don't use null
value = null  # Wrong

# Don't use &&/||/!
if isActive && !isDisabled { ... }  # Wrong
```

---

**Last Updated**: 2026-01-08 | **Version**: 1.0
