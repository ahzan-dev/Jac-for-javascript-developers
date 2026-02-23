# JAC-Client: Quick Start Cheat Sheet

**One-Page Reference** | **Version**: 1.0 | **Print This!**

---

## 5-Minute Setup

```bash
# 1. Create project
jac create --cl my-app && cd my-app

# 2. Add dependencies (if needed)
jac add --cl axios lodash

# 3. Start dev server
jac serve
```

**Access at**: `http://localhost:8000/`

---

## Essential Syntax

| JavaScript | JAC |
|-----------|-----|
| `const x = 5` | `x = 5` |
| `function fn() {}` | `def fn() -> any {}` |
| `() => {}` | `lambda -> None {}` |
| `a ? b : c` | `(b) if a else (c)` |
| `true / false / null` | `True / False / None` |
| `&&` / `\|\|` / `!` | `and` / `or` / `not` |
| `obj.key` | `obj["key"]` |

---

## Minimal jac.toml

```toml
[project]
name = "my-app"
entry-point = "src/app.jac"
```

---

## Minimal Component

```jac
cl {
    def app() -> any {
        return <div>Hello World!</div>;
    }
}
```

**Must be named `app` (lowercase)**

---

## Component with State

```jac
cl import from react { useState }

cl {
    def Counter() -> any {
        [count, setCount] = useState(0);
        return <button onClick={lambda: setCount(count + 1)}>
            Count: {count}
        </button>;
    }

    def app() -> any {
        return <Counter />;
    }
}
```

---

## Imports

```jac
# npm packages
cl import from react { useState, useEffect }
cl import from "react-dom" { render }
cl import from axios { default as axios }

# Local files
cl import from .components.Button { Button }
cl import from ..utils { formatDate }

# Namespace
cl import from lodash { * as _ }

# Built-in
cl import from '@jac-client/utils' { jacSpawn, navigate }
```

---

## Exports

```jac
# Export (available to other files)
cl def:pub MyComponent() -> any { ... }

# Not exported
cl def helperFunction() -> any { ... }
```

---

## React Hooks

```jac
cl import from react { useState, useEffect, useCallback, useMemo }

cl {
    def MyComponent() -> any {
        # State
        [count, setCount] = useState(0);

        # Effect (runs once)
        useEffect(lambda -> None {
            print("Mounted");
        }, []);

        # Effect (runs when count changes)
        useEffect(lambda -> None {
            print("Count changed:", count);
        }, [count]);

        # Callback
        handleClick = useCallback(lambda -> None {
            setCount(count + 1);
        }, [count]);

        # Memo
        doubled = useMemo(lambda -> int {
            return count * 2;
        }, [count]);

        return <div>
            <p>Count: {count}</p>
            <p>Doubled: {doubled}</p>
            <button onClick={handleClick}>Increment</button>
        </div>;
    }
}
```

---

## Event Handling

```jac
# Click
<button onClick={lambda: handleClick()}>Click</button>

# Form submit
def handleSubmit(e: any) -> None {
    e.preventDefault();
    print("Submitted");
}
<form onSubmit={handleSubmit}>...</form>

# Input change
<input onChange={lambda e: setValue(e.target.value)} />

# Keyboard
<input onKeyDown={lambda e -> None {
    if e.key == 'Enter' {
        submit();
    }
}} />
```

---

## Backend Communication

```jac
cl import from '@jac-client/utils' { jacSpawn }

cl {
    def DataComponent() -> any {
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

## Routing

```jac
cl import from '@jac-client/utils' {
    Router, Routes, Route, Link, navigate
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

## Common Commands

```bash
# Development
jac serve                    # Start dev server
jac serve --port 3000       # Custom port
jac serve --verbose         # Debug output

# Build
jac build                    # Production build
jac build --verbose         # Show build steps

# Packages
jac add --cl package        # Add dependency
jac add --cl sass --dev     # Add dev dependency
jac remove --cl package     # Remove dependency
jac list --cl               # List dependencies

# Cleanup
jac clean                    # Clean build artifacts
jac clean --cache           # Clean cache
```

---

## Quick Configuration

```toml
# Development
[plugins.client.vite.build]
sourcemap = true
minify = false

[plugins.client.vite.server]
port = 3000
open = true

# Production
[plugins.client.vite.build]
sourcemap = false
minify = "esbuild"
cssCodeSplit = true

# Tailwind CSS
[plugins.client.vite]
plugins = ["tailwindcss()"]
lib_imports = ["import tailwindcss from '@tailwindcss/vite'"]

[dependencies.npm.dev]
"@tailwindcss/vite" = "^4.1.17"

# Path Aliases
[plugins.client.vite.resolve.alias]
"@components" = "./src/components"
"@utils" = "./src/utils"
"@" = "./src"

# TypeScript Strict
[plugins.client.ts.compilerOptions]
strict = true
noUnusedLocals = true
noUnusedParameters = true

# Dependencies
[dependencies.npm]
axios = "^1.6.0"
lodash = "^4.17.21"

[dependencies.npm.dev]
sass = "^1.77.8"
"@types/react" = "^18.2.0"
```

---

## Conditional Rendering

```jac
# Ternary
{(<Dashboard />) if isLoggedIn else (<Login />)}

# Logical AND
{isLoggedIn and <Dashboard />}

# If-else block
if isLoggedIn {
    return <Dashboard />;
} else {
    return <Login />;
}
```

---

## Lists

```jac
# Map
{items.map(lambda item, index -> any {
    return <div key={index}>{item["name"]}</div>;
})}

# Filter
activeItems = items.filter(lambda item -> bool {
    return item["active"];
});

# For-in
for item in items {
    print(item["name"]);
}
```

---

## Forms

```jac
cl {
    def LoginForm() -> any {
        [username, setUsername] = useState("");
        [password, setPassword] = useState("");

        def handleSubmit(e: any) -> None {
            e.preventDefault();
            print("Login:", username, password);
        }

        return <form onSubmit={handleSubmit}>
            <input
                value={username}
                onChange={lambda e: setUsername(e.target.value)}
                placeholder="Username"
            />
            <input
                type="password"
                value={password}
                onChange={lambda e: setPassword(e.target.value)}
                placeholder="Password"
            />
            <button type="submit">Login</button>
        </form>;
    }
}
```

---

## Project Structure

```
my-app/
├── jac.toml              # Configuration
├── src/
│   ├── app.jac          # Entry point (required)
│   ├── components/      # Reusable components
│   ├── pages/           # Page components
│   ├── hooks/           # Custom hooks
│   └── utils/           # Utilities
├── assets/              # Images, fonts, etc.
└── .jac/                # Generated (gitignore this)
    └── client/
        ├── configs/     # Generated configs
        ├── compiled/    # Jac → JS
        ├── build/       # Babel output
        └── dist/        # Final bundle
```

---

## Common Errors

| Error | Fix |
|-------|-----|
| Module not found | Check `entry-point` in jac.toml |
| Component not rendering | Function must be named `app` (lowercase) |
| Vite plugin error | Check `lib_imports` matches `plugins` |
| Port in use | Use `--port 3001` |
| CSS not loading | Import: `cl import "./styles.css"` |
| State not updating | Use setter: `setCount(count + 1)` |

---

## Quick Fixes

```bash
# Build fails
jac clean && jac build

# Stale cache
jac clean --cache

# Missing packages
cd .jac/client/configs && npm install

# Check configuration
jac config validate

# Verbose output
jac serve --verbose --debug
```

---

## .gitignore

```gitignore
.jac/
__jaccache__/
dist/
build/
node_modules/
package-lock.json
```

---

## Authentication

```jac
cl import from '@jac-client/utils' {
    jacLogin, jacLogout, jacIsLoggedIn
}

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

    def app() -> any {
        if jacIsLoggedIn() {
            return <Dashboard />;
        } else {
            return <Login />;
        }
    }
}
```

---

## Styling

```jac
# Inline styles
<div style={{ "color": "red", "fontSize": "16px" }}>Text</div>

# CSS import
cl import "./styles.css"

# With className
<div className="container">Content</div>
```

---

## Loading State Pattern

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

## Error Handling Pattern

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

## Resources

- **Full Config Guide**: JAC-CLIENT-CONFIGURATION-COMPLETE-GUIDE.md
- **Deep Dive**: JAC-CLIENT-DEEP-DIVE-SUMMARY.md
- **More Cheat Sheets**:
  - CHEATSHEET-JAC-TOML-CONFIG.md
  - CHEATSHEET-CLI-COMMANDS.md
  - CHEATSHEET-SYNTAX-PATTERNS.md
  - CHEATSHEET-TROUBLESHOOTING.md

---

**Last Updated**: 2026-01-08 | **Version**: 1.0 | **Print and Pin This!**
