# Jac-Client Architecture Deep Dive

A beginner-friendly guide to understanding how jac-client works internally and how it differs from regular React development.

---

## Table of Contents

1. [The Big Picture](#1-the-big-picture)
2. [How React Works (For Comparison)](#2-how-react-works-for-comparison)
3. [How Jac-Client Works](#3-how-jac-client-works)
4. [The `cl` Block Magic](#4-the-cl-block-magic)
5. [The Compilation Pipeline](#5-the-compilation-pipeline)
6. [The Manifest System](#6-the-manifest-system)
7. [The Runtime Bridge](#7-the-runtime-bridge)
8. [Key Architectural Differences](#8-key-architectural-differences)
9. [File Structure Explained](#9-file-structure-explained)
10. [Visual Diagrams](#10-visual-diagrams)

---

## 1. The Big Picture

### What Problem Does Jac-Client Solve?

In traditional web development, you write:
- **Frontend**: JavaScript/TypeScript (React, Vue, etc.)
- **Backend**: Python, Node.js, Go, etc.
- **API Layer**: REST endpoints or GraphQL resolvers
- **Configuration**: package.json, webpack.config.js, tsconfig.json, babel.config.js...

**Jac-Client eliminates this fragmentation.** You write ONE language (Jac) for everything:

```
Traditional Stack:
┌─────────────────┐     ┌─────────────────┐
│   Frontend      │     │   Backend       │
│   (React/JS)    │────▶│   (Python)      │
│                 │ API │                 │
│  package.json   │     │  requirements   │
│  webpack.config │     │  Django/Flask   │
│  babel.config   │     │  REST/GraphQL   │
└─────────────────┘     └─────────────────┘

Jac-Client Stack:
┌─────────────────────────────────────────┐
│              Jac Language               │
│  ┌─────────────┐    ┌─────────────────┐ │
│  │  cl blocks  │    │    walkers      │ │
│  │  (Browser)  │───▶│    (Server)     │ │
│  │             │    │                 │ │
│  └─────────────┘    └─────────────────┘ │
│           Single jac.toml config        │
└─────────────────────────────────────────┘
```

---

## 2. How React Works (For Comparison)

Before understanding jac-client, let's see how React works:

### React's Build Process

```
Source Files                    Build Tools                      Output
─────────────────────────────────────────────────────────────────────────
Button.jsx  ──┐
App.jsx     ──┼──▶  Webpack/Vite  ──▶  Babel  ──▶  bundle.js
index.js    ──┘     (bundler)         (transpiler)  (browser-ready)
```

**Step by step:**

1. **You write JSX** (JavaScript + HTML-like syntax)
   ```jsx
   function Button() {
     return <button onClick={() => alert('Hi')}>Click me</button>;
   }
   ```

2. **Babel transforms JSX** to `React.createElement` calls:
   ```javascript
   function Button() {
     return React.createElement('button',
       { onClick: () => alert('Hi') },
       'Click me'
     );
   }
   ```

3. **Webpack/Vite bundles** all files into one `bundle.js`

4. **Browser runs** `bundle.js` which uses React's virtual DOM

### React's API Communication

```jsx
// Frontend (React)
function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    // Manual HTTP call
    fetch('/api/users', {
      headers: { Authorization: `Bearer ${token}` }
    })
    .then(res => res.json())
    .then(data => setUsers(data));
  }, []);
}
```

```python
# Backend (Python/Flask) - SEPARATE FILE
@app.route('/api/users')
def get_users():
    return jsonify(User.query.all())
```

**Problems:**
- Two languages to learn
- Manual API boilerplate
- Token handling everywhere
- Separate deployment processes

---

## 3. How Jac-Client Works

### The Core Idea

Jac-client uses a **marker system** (`cl` blocks) to identify which code runs where:

```jac
# This runs on SERVER (Python runtime)
walker get_users {
    can enter with `root entry {
        report [-->:User:];
    }
}

# This runs in BROWSER (JavaScript runtime)
cl {
    def UserList() -> any {
        users, setUsers = useState([]);

        useEffect(|| {
            jacSpawn("get_users", "root", {}).then(|data| setUsers(data));
        }, []);

        return <ul>{users.map(u => <li>{u.name}</li>)}</ul>;
    }
}
```

### What Happens at Compile Time

```
Your .jac file
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│                    JAC COMPILER                             │
│  ┌─────────────────────┐    ┌─────────────────────────────┐ │
│  │ Server Code         │    │ Client Code (cl blocks)     │ │
│  │ - walkers           │    │ - JSX components            │ │
│  │ - nodes             │    │ - React hooks               │ │
│  │ - edges             │    │ - Browser APIs              │ │
│  │                     │    │                             │ │
│  │ Compiles to Python  │    │ Compiles to JavaScript      │ │
│  └──────────┬──────────┘    └──────────────┬──────────────┘ │
└─────────────┼───────────────────────────────┼───────────────┘
              │                               │
              ▼                               ▼
       Python bytecode                 JavaScript bundle
       (runs on server)                (runs in browser)
```

---

## 4. The `cl` Block Magic

### How Does the Compiler Know What's Client Code?

The Jac parser looks for the `cl` keyword:

```jac
# Server-side (no cl prefix)
glob server_secret = "abc123";

# Client-side (cl prefix)
cl glob app_title = "My App";

# Server-side function
def process_data(x: int) -> int {
    return x * 2;
}

# Client-side function (cl prefix)
cl def Counter() -> any {
    count, setCount = useState(0);
    return <button onClick={|| setCount(count + 1)}>{count}</button>;
}
```

### The `.cl.jac` Shorthand

For files that are **entirely client-side**, use the `.cl.jac` extension:

```jac
# components/Button.cl.jac
# Everything here is automatically client-side!

import from react { useState }

def Button(props: dict) -> any {
    return <button className={props["class"]}>{props["label"]}</button>;
}
```

This is equivalent to wrapping everything in `cl { ... }`.

### Internal Detection Mechanism

The Jac parser (`jac_parser.py`) does this:

```python
def _coerce_client_module(cls, module):
    """For .cl.jac files, mark all statements as client code."""

    # Check if file ends with .cl.jac
    if module.loc.mod_path.endswith('.cl.jac'):
        # Mark every top-level statement
        for stmt in module.body:
            stmt.is_client_decl = True
```

When processing normal `.jac` files:
- Statements inside `cl { ... }` get `is_client_decl = True`
- Statements with `cl` prefix get `is_client_decl = True`
- Everything else stays server-side

---

## 5. The Compilation Pipeline

### Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                     COMPILATION PIPELINE                            │
│                                                                     │
│  Stage 1: JAC → JavaScript                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  app.jac  ──▶  JacToJSCompiler  ──▶  compiled/app.js        │   │
│  │                     │                                        │   │
│  │                     ▼                                        │   │
│  │              ClientManifest                                  │   │
│  │              {exports, globals, imports}                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Stage 2: Dependency Resolution                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  For each import in manifest:                               │   │
│  │    - .jac file? → Compile recursively                       │   │
│  │    - .js file?  → Copy to compiled/                         │   │
│  │    - .css file? → Copy to compiled/                         │   │
│  │    - npm pkg?   → Leave for Vite                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Stage 3: Babel Transpilation                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  compiled/*.js  ──▶  Babel  ──▶  build/*.js                 │   │
│  │                                                              │   │
│  │  Transforms:                                                 │   │
│  │    - ES2020+ → Browser-compatible JS                        │   │
│  │    - JSX → React.createElement                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Stage 4: Vite Bundling                                            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  build/*.js  ──▶  Vite  ──▶  dist/client.[hash].js          │   │
│  │                                                              │   │
│  │  Actions:                                                    │   │
│  │    - Tree shaking (remove unused code)                      │   │
│  │    - Minification (smaller file size)                       │   │
│  │    - CSS extraction → dist/main.css                         │   │
│  │    - Hash generation (cache busting)                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Stage 5: HTML Generation                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Generate index.html with:                                  │   │
│  │    <link href="main.css?v=abc123">                          │   │
│  │    <script src="client.abc123.js">                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Stage 1: Jac to JavaScript (JacToJSCompiler)

**Location:** `jac_client/plugin/src/jac_to_js.impl.jac`

```jac
# What JacToJSCompiler does:

class JacToJSCompiler {
    def compile_module(module_path: Path) -> tuple[str, ModuleType, ClientManifest] {
        # 1. Call Jac compiler to parse and analyze
        mod = jac.compile(module_path)

        # 2. Extract the JavaScript code
        js_code = mod.gen.js

        # 3. Get the manifest (exports, globals, imports)
        manifest = mod.gen.client_manifest

        # 4. Add runtime imports
        js_code = f"import {{__jacJsx, jacSpawn}} from '@jac-client/utils';\n{js_code}"

        return (js_code, mod, manifest)
    }
}
```

**Example Transformation:**

```jac
# Input: app.jac
cl glob TITLE = "Hello";

cl def Greeting() -> any {
    return <h1>{TITLE}</h1>;
}
```

```javascript
// Output: compiled/app.js
import {__jacJsx, jacSpawn} from "@jac-client/utils";

export const TITLE = "Hello";

export function Greeting() {
    return __jacJsx("h1", {}, [TITLE]);
}
```

### Stage 2: Dependency Resolution

**Location:** `jac_client/plugin/src/compiler.impl.jac`

The compiler walks through all imports recursively:

```
app.jac
  │
  ├── cl import from "./components/Button.jac" { Button }
  │         │
  │         └── Button.jac
  │               │
  │               └── cl import from "./styles.css"
  │                         │
  │                         └── styles.css (asset)
  │
  └── cl import from "react" { useState }
                │
                └── (npm package - handled by Vite)
```

**Algorithm:**

```python
def compile_dependencies_recursively(module_path, visited=set()):
    if module_path in visited:
        return  # Prevent circular imports

    visited.add(module_path)

    # Compile this module
    js_code, mod, manifest = jac_compiler.compile_module(module_path)

    # Write compiled JS
    output_path = compiled_dir / relative_path(module_path)
    write_file(output_path, js_code)

    # Process each import
    for import_name, import_path in manifest.imports.items():
        if import_path.endswith('.jac'):
            # Recursively compile
            compile_dependencies_recursively(import_path, visited)
        elif import_path.endswith('.js'):
            # Just copy
            copy_file(import_path, compiled_dir)
        elif is_asset(import_path):
            # Copy CSS, images, etc.
            copy_file(import_path, compiled_dir / 'assets')
        # else: npm package, Vite handles it
```

### Stage 3: Babel Transpilation

**Why Babel?**

Modern JavaScript features need to be converted for older browsers:

```javascript
// Before Babel (ES2020+)
const greet = (name) => `Hello, ${name}!`;
const items = [...array1, ...array2];

// After Babel (ES5)
var greet = function(name) { return "Hello, " + name + "!"; };
var items = array1.concat(array2);
```

**JSX Transformation:**

```javascript
// Before Babel
function App() {
    return <div className="container"><h1>Hello</h1></div>;
}

// After Babel
function App() {
    return React.createElement("div", { className: "container" },
        React.createElement("h1", null, "Hello")
    );
}
```

### Stage 4: Vite Bundling

**What Vite Does:**

1. **Resolves npm packages** (react, react-dom, etc.)
2. **Tree shaking** - removes unused code
3. **Code splitting** - can split into multiple chunks
4. **Minification** - removes whitespace, shortens variable names
5. **CSS extraction** - pulls CSS into separate file
6. **Hash generation** - adds hash to filename for cache busting

**Generated Vite Config:**

```javascript
// .client-build/.jac-client.configs/vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
    root: '.client-build',
    plugins: [react()],
    resolve: {
        alias: {
            '@jac-client/utils': './compiled/client_runtime.js'
        }
    },
    build: {
        rollupOptions: {
            input: './build/main.js',
            output: {
                entryFileNames: 'client.[hash].js'
            }
        },
        outDir: 'dist'
    }
});
```

---

## 6. The Manifest System

### What is a Manifest?

The manifest is metadata collected during compilation that tells the bundler:
- What functions/classes to export
- What global variables exist
- What files are imported

```python
@dataclass
class ClientManifest:
    exports: list[str]           # ["app", "Counter", "Button"]
    globals: list[str]           # ["API_URL", "APP_NAME"]
    globals_values: dict         # {"API_URL": "/api", "APP_NAME": "MyApp"}
    imports: dict[str, str]      # {"Button": "./components/Button.jac"}
    params: dict[str, list]      # {"Counter": ["initialValue"]}
    has_client: bool             # True if any client code exists
```

### How Manifest is Built

During the EsastGenPass (ECMAScript AST Generation Pass):

```jac
# When compiler sees a client function:
impl EsastGenPass.exit_ability(node: Ability) {
    if node.is_client_decl {
        # Add to exports
        self.client_manifest.exports.append(node.name);

        # Record parameters
        self.client_manifest.params[node.name] = [
            param.name for param in node.signature.params
        ];
    }
}

# When compiler sees a client global:
impl EsastGenPass.exit_global_vars(node: GlobalVars) {
    if node.is_client_decl {
        for assignment in node.assignments {
            name = assignment.target.name;
            self.client_manifest.globals.append(name);

            # Try to get literal value
            if is_literal(assignment.value) {
                self.client_manifest.globals_values[name] = assignment.value;
            }
        }
    }
}
```

### Manifest Flow

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────┐
│  app.jac    │────▶│  Jac Compiler   │────▶│  Manifest    │
│             │     │  (EsastGenPass) │     │  {           │
│ cl def app()│     │                 │     │   exports:   │
│ cl glob X   │     │                 │     │    ["app"]   │
│             │     │                 │     │   globals:   │
└─────────────┘     └─────────────────┘     │    ["X"]     │
                                            │  }           │
                                            └──────┬───────┘
                                                   │
                    ┌──────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────┐
│                     ViteCompiler                            │
│                                                             │
│  1. Read manifest.exports → generate export statements      │
│  2. Read manifest.imports → resolve dependencies            │
│  3. Read manifest.globals → inject into bundle              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. The Runtime Bridge

### How Frontend Talks to Backend

The magic happens through the `jacSpawn` function:

```jac
# Frontend code
cl {
    def loadData() -> any {
        # This calls the backend walker
        data = await jacSpawn("get_data", "root", {"query": "test"});
        return data;
    }
}
```

### jacSpawn Implementation

**Location:** `jac_client/plugin/impl/client_runtime.impl.jac`

```javascript
// Simplified implementation
async function jacSpawn(walkerName, nodeId, payload) {
    // 1. Get stored JWT token
    const token = localStorage.getItem("jac_token");

    // 2. Build URL
    const url = nodeId ? `/walker/${walkerName}/${nodeId}` : `/walker/${walkerName}`;

    // 3. Make HTTP request
    const response = await fetch(url, {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "Authorization": token ? `Bearer ${token}` : ""
        },
        body: JSON.stringify(payload)
    });

    // 4. Handle errors
    if (!response.ok) {
        const error = await response.json();
        throw new Error(error.message);
    }

    // 5. Return result
    return await response.json();
}
```

### The __jacJsx Function

Converts JSX syntax to React elements:

```javascript
function __jacJsx(tag, props, children) {
    // Handle fragments
    if (tag === null) {
        tag = React.Fragment;
    }

    // Ensure children is array
    const childArray = Array.isArray(children) ? children : [children];

    // Filter null children
    const validChildren = childArray.filter(c => c != null);

    // Create React element
    if (validChildren.length > 0) {
        return React.createElement(tag, props, ...validChildren);
    }
    return React.createElement(tag, props);
}
```

### Authentication Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Browser   │     │   Server    │     │  Database   │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       │ jacLogin(user,pw) │                   │
       │──────────────────▶│                   │
       │                   │ verify credentials│
       │                   │──────────────────▶│
       │                   │◀──────────────────│
       │   {token: "..."}  │                   │
       │◀──────────────────│                   │
       │                   │                   │
       │ localStorage.set( │                   │
       │   "jac_token",    │                   │
       │   token)          │                   │
       │                   │                   │
       │ jacSpawn("walker")│                   │
       │──────────────────▶│                   │
       │ (with Bearer token│                   │
       │  in header)       │                   │
       │                   │                   │
```

---

## 8. Key Architectural Differences

### React vs Jac-Client: Side by Side

| Aspect | React | Jac-Client |
|--------|-------|------------|
| **Source Language** | JavaScript/TypeScript | Jac |
| **JSX Transform** | Babel plugin | Built into Jac compiler |
| **API Calls** | Manual (fetch/axios) | `jacSpawn()` built-in |
| **Auth Tokens** | Manual handling | Automatic with `jacLogin/jacSpawn` |
| **Configuration** | 5+ config files | Single `jac.toml` |
| **Backend Definition** | Separate codebase | Same file (walkers) |
| **Data Model** | Your choice (SQL, NoSQL) | Graph-native (nodes/edges) |
| **Build Process** | Configure yourself | Auto-configured |

### Code Comparison

**React Project Structure:**
```
my-react-app/
├── package.json           # Dependencies
├── package-lock.json      # Lock file
├── tsconfig.json          # TypeScript config
├── vite.config.js         # Bundler config
├── babel.config.js        # Transpiler config
├── .eslintrc.js           # Linter config
├── src/
│   ├── App.tsx            # Frontend
│   ├── api.ts             # API client
│   └── components/
└── server/                # Separate backend!
    ├── requirements.txt
    └── app.py
```

**Jac-Client Project Structure:**
```
my-jac-app/
├── jac.toml               # ALL configuration
├── app.jac                # Frontend + Backend
└── components/
    └── Button.jac
```

### The Mental Model Shift

**React thinking:**
> "I need to write frontend code, then write backend code, then write API endpoints to connect them, then handle authentication tokens..."

**Jac-Client thinking:**
> "I write my data model (nodes/edges), my business logic (walkers), and my UI (cl blocks). They all work together automatically."

---

## 9. File Structure Explained

### Generated Files

```
my-jac-app/
├── jac.toml                              # Your config (committed)
├── app.jac                               # Your code (committed)
│
└── .client-build/                        # Generated (gitignored)
    │
    ├── .jac-client.configs/              # Generated configs
    │   ├── package.json                  # npm dependencies
    │   ├── package-lock.json             # Lock file
    │   ├── vite.config.js                # Vite configuration
    │   ├── tsconfig.json                 # TypeScript config
    │   └── babel.config.json             # Babel config
    │
    ├── compiled/                         # Stage 1 output (temporary)
    │   ├── app.js                        # Jac → JS
    │   ├── client_runtime.js             # Runtime utilities
    │   └── components/
    │       └── Button.js
    │
    ├── build/                            # Stage 3 output (temporary)
    │   ├── app.js                        # Babel transpiled
    │   ├── main.js                       # Entry point
    │   └── components/
    │       └── Button.js
    │
    └── dist/                             # Final output (served to browser)
        ├── client.a1b2c3d4.js            # Minified bundle
        └── main.css                      # Extracted styles
```

### Why This Structure?

1. **Separation of concerns**: Source code vs generated code
2. **Cacheability**: Hash in filename enables browser caching
3. **Debuggability**: Intermediate `compiled/` and `build/` folders help debugging
4. **Git-friendly**: Only `jac.toml` and `.jac` files committed

---

## 10. Visual Diagrams

### Complete Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              USER'S BROWSER                                 │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  client.a1b2c3d4.js                                                   │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────────────┐  │  │
│  │  │  React Runtime  │  │  Your Components│  │  Jac Client Runtime   │  │  │
│  │  │  (from npm)     │  │  (from .jac)    │  │  (__jacJsx, jacSpawn) │  │  │
│  │  └────────┬────────┘  └────────┬────────┘  └───────────┬───────────┘  │  │
│  │           │                    │                       │              │  │
│  │           └────────────────────┼───────────────────────┘              │  │
│  │                                │                                      │  │
│  └────────────────────────────────┼──────────────────────────────────────┘  │
│                                   │                                         │
│                                   │ HTTP (jacSpawn)                         │
│                                   ▼                                         │
└───────────────────────────────────┼─────────────────────────────────────────┘
                                    │
                                    │
┌───────────────────────────────────┼─────────────────────────────────────────┐
│                              JAC SERVER                                     │
│                                   │                                         │
│  ┌────────────────────────────────▼────────────────────────────────────┐    │
│  │                         Walker Execution                            │    │
│  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐  │    │
│  │  │  get_users   │    │  create_post │    │  delete_comment      │  │    │
│  │  │  walker      │    │  walker      │    │  walker              │  │    │
│  │  └──────┬───────┘    └──────┬───────┘    └──────────┬───────────┘  │    │
│  │         │                   │                       │              │    │
│  │         └───────────────────┼───────────────────────┘              │    │
│  │                             │                                      │    │
│  │                             ▼                                      │    │
│  │  ┌──────────────────────────────────────────────────────────────┐  │    │
│  │  │                    GRAPH DATABASE                            │  │    │
│  │  │   (User)──[:FOLLOWS]──▶(User)──[:POSTED]──▶(Post)           │  │    │
│  │  │      │                                        │              │  │    │
│  │  │      └──[:LIKED]──────────────────────────────┘              │  │    │
│  │  └──────────────────────────────────────────────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Compilation Pipeline Visualization

```
                    ┌─────────────────┐
                    │    app.jac      │
                    │                 │
                    │ walker get_data │ ─────────▶ Python bytecode (server)
                    │                 │
                    │ cl def app() {  │
                    │   return <App/> │
                    │ }               │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Jac Compiler   │
                    │  (EsastGenPass) │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
        ┌──────────┐  ┌───────────┐  ┌────────────┐
        │ app.js   │  │ Manifest  │  │ Imports    │
        │ (ES2020) │  │ {exports} │  │ Resolution │
        └────┬─────┘  └─────┬─────┘  └─────┬──────┘
             │              │              │
             └──────────────┼──────────────┘
                            │
                            ▼
                    ┌─────────────────┐
                    │     Babel       │
                    │  (ES2020→ES5)   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │      Vite       │
                    │  (Bundle + Min) │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ client.[hash].js│
                    │  (Browser-ready)│
                    └─────────────────┘
```

---

## Summary

### What Makes Jac-Client Different

1. **Single Language**: Write frontend and backend in Jac
2. **Automatic Integration**: `cl` blocks compile to JS, walkers stay as Python
3. **Built-in Communication**: `jacSpawn()` handles API calls with auth
4. **Graph-Native Data**: Nodes and edges instead of tables
5. **Minimal Configuration**: One `jac.toml` replaces 5+ config files
6. **Smart Compilation**: Multi-stage pipeline (Jac → JS → Babel → Vite)

### Key Concepts to Remember

| Concept | What It Does |
|---------|--------------|
| `cl` block | Marks code as client-side (browser) |
| `walker` | Server-side logic that traverses graphs |
| `jacSpawn()` | Calls walkers from frontend |
| `ClientManifest` | Metadata about exports, globals, imports |
| `__jacJsx` | Transforms JSX to React.createElement |
| `.client-build/` | Generated build artifacts |

### Learning Path

1. **Start simple**: Write a `cl` block with a counter
2. **Add a walker**: Create server-side logic
3. **Connect them**: Use `jacSpawn()` to call walker from UI
4. **Add auth**: Use `jacLogin()` and protected walkers
5. **Scale up**: Multiple components, routing, complex state

---

*This document explains the jac-client architecture for developers coming from React or similar frameworks. The goal is to show not just WHAT jac-client does, but HOW and WHY it works the way it does.*
