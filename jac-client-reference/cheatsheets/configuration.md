# JAC-Client: jac.toml Configuration Cheat Sheet

**Quick Reference** | **Version**: 1.0 | **Print-Friendly**

---

## Minimal Configuration

```toml
[project]
name = "my-app"
entry-point = "src/app.jac"
```

---

## Complete Configuration Template

```toml
# ==================== PROJECT ====================
[project]
name = "my-app"
version = "1.0.0"
description = "My JAC application"
entry-point = "src/app.jac"              # Required

# ==================== VITE PLUGINS ====================
[plugins.client.vite]
plugins = ["tailwindcss()", "react()"]
lib_imports = [
    "import tailwindcss from '@tailwindcss/vite'",
    "import react from '@vitejs/plugin-react'"
]

# ==================== BUILD OPTIONS ====================
[plugins.client.vite.build]
sourcemap = true                         # true | false | "inline" | "hidden"
minify = "esbuild"                      # "esbuild" | "terser" | false
outDir = "dist"
emptyOutDir = true
target = "es2015"
cssCodeSplit = true

# ==================== DEV SERVER ====================
[plugins.client.vite.server]
port = 3000                             # Default: 5173
strictPort = false
host = "0.0.0.0"                        # "localhost" | "0.0.0.0"
open = true                             # Auto-open browser
cors = true

# ==================== MODULE RESOLUTION ====================
[plugins.client.vite.resolve]
dedupe = ["react", "react-dom"]

[plugins.client.vite.resolve.alias]
"@components" = "./src/components"
"@utils" = "./src/utils"
"@" = "./src"

# ==================== TYPESCRIPT ====================
[plugins.client.ts.compilerOptions]
target = "ES2020"                       # ES2015 | ES2018 | ES2020 | ES2022
strict = true
noUnusedLocals = true
noUnusedParameters = true
jsx = "react-jsx"                       # react | react-jsx | preserve

[plugins.client.ts]
include = ["src/**/*", "components/**/*"]
exclude = ["node_modules", "dist", ".jac"]

# ==================== DEPENDENCIES ====================
[dependencies.npm]
lodash = "^4.17.21"
axios = "^1.6.0"

[dependencies.npm.dev]
sass = "^1.77.8"
"@types/react" = "^18.2.0"

# ==================== SERVER ====================
[serve]
cl_route_prefix = "cl"                  # URL: /cl/appname
base_route_app = "app"                  # Root app at /
host = "0.0.0.0"
port = 8000

# ==================== HEADERS ====================
[environments.response.headers]
"Cross-Origin-Opener-Policy" = "same-origin"
"Cross-Origin-Embedder-Policy" = "require-corp"
"Access-Control-Allow-Origin" = "*"
```

---

## Common Configuration Patterns

### Development Setup
```toml
[plugins.client.vite.build]
sourcemap = true
minify = false

[plugins.client.vite.server]
port = 3000
open = true
```

### Production Optimization
```toml
[plugins.client.vite.build]
sourcemap = false
minify = "esbuild"
cssCodeSplit = true
emptyOutDir = true
```

### Tailwind CSS
```toml
[plugins.client.vite]
plugins = ["tailwindcss()"]
lib_imports = ["import tailwindcss from '@tailwindcss/vite'"]

[dependencies.npm.dev]
"@tailwindcss/vite" = "^4.1.17"
```

### TypeScript Strict Mode
```toml
[plugins.client.ts.compilerOptions]
strict = true
strictNullChecks = true
noImplicitAny = true
noUnusedLocals = true
noUnusedParameters = true
```

### Path Aliases
```toml
[plugins.client.vite.resolve.alias]
"@components" = "./src/components"
"@hooks" = "./src/hooks"
"@utils" = "./src/utils"
"@styles" = "./src/styles"
"@assets" = "./assets"
"@" = "./src"
```

### HTTPS Dev Server
```toml
[plugins.client.vite.server]
[plugins.client.vite.server.https]
key = "./certs/key.pem"
cert = "./certs/cert.pem"
```

### CORS Headers
```toml
[environments.response.headers]
"Access-Control-Allow-Origin" = "*"
"Access-Control-Allow-Methods" = "GET, POST, PUT, DELETE, OPTIONS"
"Access-Control-Allow-Headers" = "Content-Type, Authorization"
```

---

## Configuration Options Reference

### [project]
| Option | Type | Required | Example |
|--------|------|----------|---------|
| `name` | string | No | `"my-app"` |
| `version` | string | No | `"1.0.0"` |
| `description` | string | No | `"My app"` |
| `entry-point` | string | **Yes** | `"src/app.jac"` |

### [plugins.client.vite]
| Option | Type | Default | Example |
|--------|------|---------|---------|
| `plugins` | list | `[]` | `["tailwindcss()"]` |
| `lib_imports` | list | `[]` | `["import x from 'y'"]` |

### [plugins.client.vite.build]
| Option | Type | Default | Values |
|--------|------|---------|--------|
| `sourcemap` | bool/string | `false` | `true`, `false`, `"inline"`, `"hidden"` |
| `minify` | string/bool | `"esbuild"` | `"esbuild"`, `"terser"`, `false` |
| `outDir` | string | `"dist"` | Any directory name |
| `emptyOutDir` | bool | `true` | `true`, `false` |
| `target` | string | `"modules"` | `"es2015"`, `"es2020"`, etc. |
| `cssCodeSplit` | bool | `true` | `true`, `false` |

### [plugins.client.vite.server]
| Option | Type | Default | Example |
|--------|------|---------|---------|
| `port` | int | `5173` | `3000` |
| `strictPort` | bool | `false` | `true`, `false` |
| `host` | string | `"localhost"` | `"0.0.0.0"` |
| `open` | bool | `false` | `true`, `false` |
| `cors` | bool | `false` | `true`, `false` |

### [plugins.client.vite.resolve.alias]
| Pattern | Example |
|---------|---------|
| `"@name" = "path"` | `"@components" = "./src/components"` |
| `"@" = "path"` | `"@" = "./src"` |

### [plugins.client.ts.compilerOptions]
| Option | Type | Default | Values |
|--------|------|---------|--------|
| `target` | string | `"ES2020"` | `"ES2015"`, `"ES2018"`, `"ES2020"`, `"ES2022"`, `"ESNext"` |
| `strict` | bool | `true` | `true`, `false` |
| `jsx` | string | `"react-jsx"` | `"react"`, `"react-jsx"`, `"preserve"` |
| `module` | string | `"ESNext"` | `"CommonJS"`, `"ESNext"`, `"AMD"` |
| `moduleResolution` | string | `"bundler"` | `"node"`, `"bundler"` |
| `noUnusedLocals` | bool | `false` | `true`, `false` |
| `noUnusedParameters` | bool | `false` | `true`, `false` |

### [dependencies.npm] / [dependencies.npm.dev]
| Version Format | Example | Meaning |
|----------------|---------|---------|
| Exact | `"1.2.3"` | Exact version |
| Caret | `"^1.2.3"` | Compatible (>=1.2.3 <2.0.0) |
| Tilde | `"~1.2.3"` | Patch updates (>=1.2.3 <1.3.0) |
| Latest | `"latest"` | Always latest (not recommended) |

### [serve]
| Option | Type | Default | Example |
|--------|------|---------|---------|
| `cl_route_prefix` | string | `"cl"` | `"pages"` |
| `base_route_app` | string | `""` | `"app"` |
| `host` | string | `"0.0.0.0"` | `"localhost"` |
| `port` | int | `8000` | `3000` |

---

## Default Values

### Auto-Included (No Need to Specify)
```toml
[dependencies.npm]
react = "^18.2.0"
react-dom = "^18.2.0"
react-router-dom = "^6.22.0"
```

### Built-in Aliases
```toml
[plugins.client.vite.resolve.alias]
"@jac-client/utils" = "compiled/client_runtime.js"
"@jac-client/assets" = "compiled/assets"
```

---

## Common Mistakes

### ❌ Wrong
```toml
[project]
entry-point = "app.jac"    # Missing src/ directory
```

### ✅ Correct
```toml
[project]
entry-point = "src/app.jac"
```

---

### ❌ Wrong
```toml
[plugins.client.vite]
plugins = ["tailwindcss"]   # Missing parentheses
```

### ✅ Correct
```toml
[plugins.client.vite]
plugins = ["tailwindcss()"]
```

---

### ❌ Wrong
```toml
[dependencies]
lodash = "^4.17.21"         # Wrong section
```

### ✅ Correct
```toml
[dependencies.npm]
lodash = "^4.17.21"
```

---

### ❌ Wrong
```toml
[plugins.client.vite.resolve.alias]
@components = "./src/components"   # Missing quotes
```

### ✅ Correct
```toml
[plugins.client.vite.resolve.alias]
"@components" = "./src/components"
```

---

## Quick Troubleshooting

| Issue | Check |
|-------|-------|
| Module not found | Verify `entry-point` path is correct |
| Vite plugin error | Check `lib_imports` matches `plugins` |
| TypeScript errors | Adjust `strict` or add type definitions |
| CSS not loading | Ensure CSS is imported in .jac file |
| Port in use | Change `port` in `[plugins.client.vite.server]` |
| npm package not found | Run `jac add --cl package-name` |

---

## File Locations

| What | Where |
|------|-------|
| Configuration | `jac.toml` (project root) |
| Generated configs | `.jac/client/configs/` |
| Build artifacts | `.jac/client/dist/` |
| Compiled code | `.jac/client/compiled/` |

---

## .gitignore Recommendations

```gitignore
# Generated build artifacts
.jac/
__jaccache__/
dist/
build/

# npm
node_modules/
package-lock.json

# Keep this
!jac.toml
```

---

**Last Updated**: 2026-01-08 | **Version**: 1.0
