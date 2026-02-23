# JAC-Client: Troubleshooting Cheat Sheet

**Quick Reference** | **Version**: 1.0 | **Print-Friendly**

---

## Build Errors

### Error: Module not found

**Symptom:**
```
Error: Cannot find module './components/Button'
```

**Causes & Solutions:**

1. **Wrong file path**
   ```bash
   # Check if file exists
   ls src/components/Button.jac

   # Verify import path matches file structure
   ```

2. **Missing .jac extension in import**
   ```jac
   # ❌ Wrong
   cl import from .components.Button.jac { Button }

   # ✅ Correct
   cl import from .components.Button { Button }
   ```

3. **Folder structure not preserved**
   ```bash
   # Check compiled output
   ls .jac/client/compiled/

   # Should mirror source structure
   ```

4. **Entry point misconfigured**
   ```toml
   # Check jac.toml
   [project]
   entry-point = "src/app.jac"  # Must be correct path
   ```

---

### Error: Vite plugin not found

**Symptom:**
```
Error: Plugin 'tailwindcss' not found
```

**Solutions:**

1. **Install the plugin**
   ```bash
   jac add --cl @tailwindcss/vite --dev
   ```

2. **Check lib_imports**
   ```toml
   [plugins.client.vite]
   plugins = ["tailwindcss()"]
   lib_imports = ["import tailwindcss from '@tailwindcss/vite'"]
   # ↑ Must match plugin package name
   ```

3. **Verify node_modules**
   ```bash
   cd .jac/client/configs
   npm list @tailwindcss/vite
   ```

---

### Error: npm install needed

**Symptom:**
```
Error: node_modules not found. Please run npm install.
```

**Solutions:**

1. **Automatic (should work)**
   ```bash
   jac build  # Auto-installs dependencies
   ```

2. **Manual install**
   ```bash
   cd .jac/client/configs
   npm install
   ```

3. **Regenerate package.json**
   ```bash
   jac clean
   jac build
   ```

---

### Error: TypeScript errors

**Symptom:**
```
Error: Property 'foo' does not exist on type 'Bar'
```

**Solutions:**

1. **Install type definitions**
   ```bash
   jac add --cl @types/library --dev
   ```

2. **Relax TypeScript strictness**
   ```toml
   [plugins.client.ts.compilerOptions]
   strict = false
   noImplicitAny = false
   ```

3. **Add custom type declarations**
   ```typescript
   // types.d.ts
   declare module 'my-module' {
     export const foo: any;
   }
   ```

---

### Error: Build fails with no output

**Symptom:** Build completes but no bundle generated

**Solutions:**

1. **Check build output**
   ```bash
   ls .jac/client/dist/
   # Should contain client.[hash].js
   ```

2. **Run with verbose logging**
   ```bash
   jac build --verbose
   ```

3. **Check Vite config**
   ```bash
   cat .jac/client/configs/vite.config.js
   ```

4. **Clean and rebuild**
   ```bash
   jac clean --all
   jac build
   ```

---

## Runtime Errors

### Error: Component not rendering

**Symptom:** Blank page, no errors in console

**Checklist:**

1. **Check entry point function name**
   ```jac
   # ❌ Wrong
   cl def App() -> any { ... }

   # ✅ Correct
   cl def app() -> any { ... }  # Must be lowercase 'app'
   ```

2. **Check return statement**
   ```jac
   cl def app() -> any {
       return <div>Hello</div>;  # Must return JSX
   }
   ```

3. **Check browser console**
   ```
   Open DevTools → Console
   Look for JavaScript errors
   ```

4. **Verify bundle is loaded**
   ```
   Open DevTools → Network
   Check if client.[hash].js is loaded
   ```

---

### Error: jacSpawn is not defined

**Symptom:**
```
ReferenceError: jacSpawn is not defined
```

**Solutions:**

1. **Import jacSpawn**
   ```jac
   cl import from '@jac-client/utils' { jacSpawn }
   ```

2. **Check client_runtime compiled**
   ```bash
   ls .jac/client/compiled/client_runtime.js
   ```

3. **Rebuild**
   ```bash
   jac clean
   jac build
   ```

---

### Error: State not updating

**Symptom:** State change doesn't trigger re-render

**Common Mistakes:**

1. **Mutating state directly**
   ```jac
   # ❌ Wrong
   [items, setItems] = useState([1, 2, 3]);
   items.append(4);  # Doesn't trigger re-render

   # ✅ Correct
   setItems([...items, 4]);  # Creates new array
   ```

2. **Not using setter**
   ```jac
   # ❌ Wrong
   [count, setCount] = useState(0);
   count = count + 1;  # Won't work

   # ✅ Correct
   setCount(count + 1);
   ```

---

### Error: Infinite loop in useEffect

**Symptom:** Browser freezes, console shows repeated logs

**Causes & Solutions:**

1. **Missing dependency array**
   ```jac
   # ❌ Wrong (runs on every render)
   useEffect(lambda -> None {
       fetchData();
   });

   # ✅ Correct (runs once)
   useEffect(lambda -> None {
       fetchData();
   }, []);
   ```

2. **State update in useEffect without deps**
   ```jac
   # ❌ Wrong (infinite loop)
   useEffect(lambda -> None {
       setCount(count + 1);
   }, [count]);  # count changes → useEffect runs → count changes...

   # ✅ Correct (use callback form)
   useEffect(lambda -> None {
       setCount(lambda prev: prev + 1);
   }, []);
   ```

---

## Configuration Issues

### Issue: CSS not loading

**Symptom:** Styles not applied

**Checklist:**

1. **CSS import syntax**
   ```jac
   # ✅ Correct
   cl import "./styles.css"
   ```

2. **Check CSS copied to compiled/**
   ```bash
   ls .jac/client/compiled/styles.css
   ls .jac/client/build/styles.css
   ```

3. **Check CSS extracted to dist/**
   ```bash
   ls .jac/client/dist/main.css
   ```

4. **Check HTML includes CSS**
   ```
   View page source
   Look for: <link rel="stylesheet" href="/static/main.css">
   ```

5. **Try inline styles temporarily**
   ```jac
   <div style={{ "color": "red" }}>Test</div>
   ```

---

### Issue: Path aliases not working

**Symptom:**
```
Error: Cannot resolve '@components/Button'
```

**Solutions:**

1. **Check alias configuration**
   ```toml
   [plugins.client.vite.resolve.alias]
   "@components" = "./src/components"
   ```

2. **Rebuild to regenerate vite.config.js**
   ```bash
   jac clean
   jac build
   ```

3. **Verify generated config**
   ```bash
   cat .jac/client/configs/vite.config.js
   # Check resolve.alias section
   ```

---

### Issue: Port already in use

**Symptom:**
```
Error: Port 8000 is already in use
```

**Solutions:**

1. **Use different port**
   ```bash
   jac serve --port 8001
   ```

2. **Or configure in jac.toml**
   ```toml
   [serve]
   port = 8001
   ```

3. **Or kill process on port**
   ```bash
   # Find process
   lsof -i :8000

   # Kill it
   kill -9 <PID>
   ```

---

### Issue: Environment variables not working

**Symptom:** Environment variables are undefined

**Solutions:**

1. **Use JAC_ENV**
   ```bash
   JAC_ENV=production jac serve
   ```

2. **Configure in jac.toml**
   ```toml
   [environments.production]
   # Production-specific config
   ```

3. **Access in code (if supported)**
   ```jac
   env = process.env.NODE_ENV
   ```

---

## Dependency Issues

### Issue: Package version conflicts

**Symptom:**
```
npm ERR! ERESOLVE unable to resolve dependency tree
```

**Solutions:**

1. **Use compatible versions**
   ```toml
   [dependencies.npm]
   react = "^18.2.0"
   react-dom = "^18.2.0"  # Must match React version
   ```

2. **Force install**
   ```bash
   cd .jac/client/configs
   npm install --force
   ```

3. **Clear lock file**
   ```bash
   rm .jac/client/configs/package-lock.json
   jac build
   ```

---

### Issue: Package not found after adding

**Symptom:** Import fails after `jac add --cl package`

**Checklist:**

1. **Check jac.toml updated**
   ```bash
   cat jac.toml | grep lodash
   ```

2. **Check package.json generated**
   ```bash
   cat .jac/client/configs/package.json | grep lodash
   ```

3. **Check node_modules**
   ```bash
   ls .jac/client/configs/node_modules/lodash
   ```

4. **Rebuild**
   ```bash
   jac clean
   jac build
   ```

---

## Performance Issues

### Issue: Slow build times

**Solutions:**

1. **Disable source maps**
   ```toml
   [plugins.client.vite.build]
   sourcemap = false
   ```

2. **Use esbuild (faster)**
   ```toml
   [plugins.client.vite.build]
   minify = "esbuild"  # Faster than "terser"
   ```

3. **Clean cache**
   ```bash
   jac clean --cache
   ```

4. **Check for large dependencies**
   ```bash
   cd .jac/client/configs
   npm list --depth=0
   ```

---

### Issue: Large bundle size

**Solutions:**

1. **Enable tree shaking**
   ```toml
   [plugins.client.vite.build.rollupOptions]
   treeshake = true
   ```

2. **Enable CSS code splitting**
   ```toml
   [plugins.client.vite.build]
   cssCodeSplit = true
   ```

3. **Analyze bundle**
   ```bash
   # Add rollup-plugin-visualizer
   jac add --cl rollup-plugin-visualizer --dev

   # Configure in vite plugins
   ```

4. **Check for duplicate dependencies**
   ```toml
   [plugins.client.vite.resolve]
   dedupe = ["react", "react-dom", "lodash"]
   ```

---

## Common Mistakes

### 1. Using JavaScript syntax

```jac
# ❌ Wrong (JavaScript)
const count = 0;
let name = "John";
function myFunc() {}
() => {}
true, false, null
obj.key

# ✅ Correct (JAC)
count = 0;
name = "John";
def myFunc() -> any {}
lambda -> None {}
True, False, None
obj["key"]
```

---

### 2. Forgetting cl block

```jac
# ❌ Wrong
def MyComponent() -> any {
    return <div>Hello</div>;
}

# ✅ Correct
cl {
    def MyComponent() -> any {
        return <div>Hello</div>;
    }
}
```

---

### 3. Wrong entry point name

```jac
# ❌ Wrong
cl def App() -> any { ... }

# ✅ Correct
cl def app() -> any { ... }  # Must be lowercase
```

---

### 4. Missing return type

```jac
# ❌ Wrong
def myFunc() {
    return "hello";
}

# ✅ Correct
def myFunc() -> str {
    return "hello";
}
```

---

### 5. Forgetting import

```jac
# ❌ Wrong
cl {
    def Counter() -> any {
        [count, setCount] = useState(0);  # useState not imported!
        ...
    }
}

# ✅ Correct
cl import from react { useState }

cl {
    def Counter() -> any {
        [count, setCount] = useState(0);
        ...
    }
}
```

---

## Debugging Strategies

### 1. Check Build Artifacts

```bash
# Compiled JavaScript
cat .jac/client/compiled/app.js

# Babel output
cat .jac/client/build/app.js

# Final bundle
ls .jac/client/dist/
```

---

### 2. Verbose Logging

```bash
jac serve --verbose --debug
jac build --verbose
```

---

### 3. Browser DevTools

1. **Console**: Check for JavaScript errors
2. **Network**: Verify bundle is loaded
3. **Sources**: Debug compiled JavaScript (if source maps enabled)
4. **React DevTools**: Inspect component tree

---

### 4. Validate Configuration

```bash
# Check configuration syntax
jac config validate

# Show effective configuration
jac config show

# Check generated configs
cat .jac/client/configs/vite.config.js
cat .jac/client/configs/package.json
cat .jac/client/configs/tsconfig.json
```

---

### 5. Isolate the Problem

1. **Create minimal reproduction**
   ```jac
   cl {
       def app() -> any {
           return <div>Test</div>;
       }
   }
   ```

2. **Gradually add complexity**
   - Add imports
   - Add state
   - Add components
   - Identify what breaks

---

## Quick Fixes

| Problem | Quick Fix |
|---------|-----------|
| Build fails | `jac clean && jac build` |
| Stale cache | `jac clean --cache` |
| Missing packages | `cd .jac/client/configs && npm install` |
| Port in use | `jac serve --port 3001` |
| Module not found | Check `entry-point` in jac.toml |
| Component not rendering | Check function name is `app` (lowercase) |
| State not updating | Use setter function: `setCount(count + 1)` |
| CSS not loading | Check CSS import: `cl import "./styles.css"` |
| Vite plugin error | Check `lib_imports` matches `plugins` |
| TypeScript errors | Add types or disable strict mode |

---

## Getting Help

### 1. Check Logs

```bash
# Development logs
jac serve --verbose

# Build logs
jac build --verbose --debug
```

---

### 2. Check Documentation

```bash
# Command help
jac serve --help
jac build --help

# Configuration help
jac config schema
```

---

### 3. Inspect Generated Files

```bash
# Generated Vite config
cat .jac/client/configs/vite.config.js

# Generated package.json
cat .jac/client/configs/package.json

# Compiled JavaScript
cat .jac/client/compiled/app.js
```

---

### 4. Check GitHub Issues

- Search for error message
- Look for similar problems
- Check closed issues for solutions

---

### 5. Create Minimal Reproduction

1. Create new project: `jac create --cl test-app`
2. Add minimal code that reproduces issue
3. Share jac.toml and source files
4. Include error messages and logs

---

## Checklist: Before Asking for Help

- [ ] Tried `jac clean && jac build`
- [ ] Checked `jac.toml` configuration
- [ ] Verified entry-point path is correct
- [ ] Checked for typos in imports
- [ ] Reviewed browser console for errors
- [ ] Checked `.jac/client/configs/` for generated files
- [ ] Verified dependencies are installed
- [ ] Tried with verbose logging
- [ ] Created minimal reproduction
- [ ] Searched existing issues/documentation

---

**Last Updated**: 2026-01-08 | **Version**: 1.0
