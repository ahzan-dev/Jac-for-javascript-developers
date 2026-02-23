# JAC-Client Configuration: Complete Guide

**Version**: Based on jac-client latest architecture
**Last Updated**: 2026-01-08
**Audience**: Developers working with JAC-Client

---

## Table of Contents

1. [Introduction](#introduction)
2. [Configuration Architecture](#configuration-architecture)
3. [Complete jac.toml Reference](#complete-jactoml-reference)
4. [Configuration System Internals](#configuration-system-internals)
5. [Build Pipeline Deep Dive](#build-pipeline-deep-dive)
6. [Plugin Architecture](#plugin-architecture)
7. [Advanced Configuration Patterns](#advanced-configuration-patterns)
8. [Troubleshooting](#troubleshooting)
9. [Best Practices](#best-practices)

---

## Introduction

JAC-Client is a plugin for the Jac language that enables building full-stack web applications with React-like components compiled to JavaScript. The entire configuration is managed through a single `jac.toml` file, which replaces multiple JavaScript configuration files (webpack.config.js, vite.config.js, tsconfig.json, babel.config.js, etc.).

### What This Guide Covers

- **Complete jac.toml syntax and all available options**
- **How configuration flows through the system**
- **Build pipeline from .jac files to JavaScript bundles**
- **Plugin architecture and how jac-client integrates with the core**
- **Advanced patterns and customization strategies**
- **Troubleshooting common configuration issues**

---

## Configuration Architecture

### Single Source of Truth: jac.toml

```
jac.toml (project root)
    ↓
JacConfig (core) + JacClientConfig (plugin)
    ↓
Deep merge with defaults
    ↓
Generated configs: vite.config.js, package.json, tsconfig.json
    ↓
Build pipeline execution
```

### Directory Structure

```
my-jac-project/
├── jac.toml                      # YOUR configuration (committed to git)
├── src/
│   ├── app.jac                   # Entry point
│   ├── components/
│   └── utils/
├── assets/
└── .jac/                         # Generated (gitignored)
    └── client/
        ├── configs/              # Generated configuration files
        │   ├── package.json     # Generated from jac.toml
        │   ├── package-lock.json
        │   ├── vite.config.js   # Generated from jac.toml
        │   └── tsconfig.json    # Generated from jac.toml
        ├── compiled/             # Jac → JavaScript output
        ├── build/                # Babel transpiled output
        └── dist/                 # Final Vite bundle
            ├── client.[hash].js
            └── main.css
```

### Configuration Flow

1. **Parse**: jac.toml is parsed by JacConfig (core)
2. **Plugin Load**: JacClientConfig extends PluginConfigBase, loads `[plugins.client]` section
3. **Deep Merge**: User config is deeply merged with defaults from `plugin/defaults/`
4. **Generate**: Build system generates vite.config.js, package.json, tsconfig.json
5. **Build**: Generated configs drive the build pipeline

---

## Complete jac.toml Reference

### Full Example with All Options

```toml
# ============================================================
# PROJECT METADATA
# ============================================================
[project]
name = "my-jac-app"                    # Project name
version = "1.0.0"                      # Semantic version
description = "My JAC application"     # Project description
entry-point = "src/app.jac"           # Main entry file (required)

# ============================================================
# VITE CONFIGURATION
# ============================================================
[plugins.client.vite]

# Vite plugins to use (as function call strings)
plugins = [
	"tailwindcss()",
	"react()",
	"myCustomPlugin({ option: 'value' })"
]

# Import statements for plugins
lib_imports = [
	"import tailwindcss from '@tailwindcss/vite'",
	"import react from '@vitejs/plugin-react'",
	"import myCustomPlugin from 'my-vite-plugin'"
]

# ============================================================
# VITE BUILD OPTIONS
# ============================================================
[plugins.client.vite.build]
sourcemap = true                       # Enable source maps (true/false/"inline"/"hidden")
minify = "esbuild"                    # Minification: "esbuild", "terser", or false
outDir = "dist"                       # Output directory
emptyOutDir = true                    # Clear output dir before build
target = "es2015"                     # Browser target
cssCodeSplit = true                   # Split CSS into separate files

# Rollup-specific options
[plugins.client.vite.build.rollupOptions]
treeshake = true                      # Enable tree-shaking

[plugins.client.vite.build.rollupOptions.output]
entryFileNames = "client.[hash].js"   # Entry file naming pattern
chunkFileNames = "[name].[hash].js"   # Chunk file naming
assetFileNames = "[name].[ext]"       # Asset file naming

# ============================================================
# VITE DEV SERVER OPTIONS
# ============================================================
[plugins.client.vite.server]
port = 3000                           # Dev server port (default: 5173)
strictPort = false                    # Error if port is in use (default: false)
host = "0.0.0.0"                      # Server host (default: "localhost")
open = true                           # Auto-open browser (default: false)
cors = true                           # Enable CORS (default: false)

# HTTPS configuration
[plugins.client.vite.server.https]
key = "./certs/key.pem"               # Path to SSL key
cert = "./certs/cert.pem"             # Path to SSL cert

# ============================================================
# MODULE RESOLUTION
# ============================================================
[plugins.client.vite.resolve]
dedupe = ["react", "react-dom"]       # Packages to deduplicate

# Path aliases for imports
[plugins.client.vite.resolve.alias]
"@components" = "./src/components"
"@utils" = "./src/utils"
"@styles" = "./src/styles"
"@hooks" = "./src/hooks"
"@" = "./src"

# ============================================================
# TYPESCRIPT CONFIGURATION
# ============================================================
[plugins.client.ts.compilerOptions]
# JavaScript compatibility
target = "ES2020"                     # ES target: ES2015, ES2018, ES2020, ES2022, ESNext
lib = ["ES2020", "DOM", "DOM.Iterable"]
module = "ESNext"                     # Module format: CommonJS, ESNext, AMD
moduleResolution = "bundler"          # Resolution strategy: node, bundler

# Type checking
strict = true                         # Enable all strict options
strictNullChecks = true
strictFunctionTypes = true
strictBindCallApply = true
strictPropertyInitialization = true
noImplicitAny = true
noImplicitThis = true
noUnusedLocals = true                 # Error on unused local variables
noUnusedParameters = true             # Error on unused function parameters
noFallthroughCasesInSwitch = true
noUncheckedIndexedAccess = false

# JSX configuration
jsx = "react-jsx"                     # JSX mode: react, react-jsx, preserve
jsxFactory = "React.createElement"    # JSX factory function
jsxFragmentFactory = "React.Fragment" # Fragment factory

# Module handling
allowImportingTsExtensions = true
resolveJsonModule = true              # Allow importing .json files
isolatedModules = true                # Ensure each file can be transpiled independently
esModuleInterop = true
allowSyntheticDefaultImports = true

# Output
declaration = false                   # Generate .d.ts files
declarationMap = false                # Generate source maps for .d.ts
sourceMap = true                      # Generate .map files
inlineSourceMap = false               # Inline source maps
outDir = "./dist"                     # Output directory

[plugins.client.ts]
# Files to include in compilation
include = [
	"src/**/*",
	"components/**/*",
	"lib/**/*"
]

# Files to exclude from compilation
exclude = [
	"node_modules",
	"dist",
	".jac",
	"**/*.test.ts"
]

# ============================================================
# NPM DEPENDENCIES
# ============================================================
[dependencies.npm]
# Runtime dependencies (bundled with app)
react = "^18.2.0"                     # React (included by default)
react-dom = "^18.2.0"                 # React DOM (included by default)
react-router-dom = "^6.22.0"          # Router (included by default)

# Additional packages
lodash = "^4.17.21"                   # Utility library
axios = "^1.6.0"                      # HTTP client
"@mui/material" = "^5.14.0"           # Material UI
"@emotion/react" = "^11.11.0"
"@emotion/styled" = "^11.11.0"
zustand = "^4.4.0"                    # State management
recharts = "latest"                   # Charts

[dependencies.npm.dev]
# Development dependencies (not bundled)
"@types/react" = "^18.2.0"            # React type definitions
"@types/react-dom" = "^18.2.0"        # React DOM types
"@types/node" = "^20.0.0"             # Node types
"@types/lodash" = "^4.14.0"           # Lodash types

# Build tools
sass = "^1.77.8"                      # Sass preprocessor
"@tailwindcss/vite" = "^4.1.17"       # Tailwind Vite plugin
typescript = "^5.0.0"                 # TypeScript compiler
vite = "^5.0.0"                       # Vite bundler

# ============================================================
# SERVER CONFIGURATION
# ============================================================
[serve]
cl_route_prefix = "cl"                # URL prefix for client apps: /cl/appname
base_route_app = "app"                # App to serve at root /: defaults to "app"
host = "0.0.0.0"                      # Server host
port = 8000                           # Server port

# ============================================================
# ENVIRONMENT & RESPONSE HEADERS
# ============================================================
[environments.response.headers]
"Cross-Origin-Opener-Policy" = "same-origin"
"Cross-Origin-Embedder-Policy" = "require-corp"
"Access-Control-Allow-Origin" = "*"
"X-Frame-Options" = "SAMEORIGIN"
"X-Content-Type-Options" = "nosniff"

# ============================================================
# BUILD CACHE CONFIGURATION
# ============================================================
[cache]
enabled = true                        # Enable build caching
directory = ".jac/__jaccache__"       # Cache directory

# ============================================================
# PLUGIN CONFIGURATION
# ============================================================
[plugins]
disabled = []                         # List of plugins to disable
```

---

## Configuration System Internals

### 1. Configuration Classes

#### JacConfig (Core)
- Located in: `jac/jaclang/project/config.jac`
- Parses `jac.toml` using TOML parser
- Auto-discovers config file by walking up directory tree
- Provides structured access to all sections

#### JacClientConfig (Plugin)
- Located in: `jac-client/jac_client/plugin/src/config_loader.jac`
- Extends `PluginConfigBase` from core
- Loads from `[plugins.client]` section
- Deep merges with defaults from `plugin/defaults/`

### 2. Configuration Loading Process

```python
# Step 1: Load jac.toml
config = JacConfig.load(project_dir)

# Step 2: Plugin registers its config handler
@hookimpl
def get_config_schema() -> dict:
    return {
        "plugins": {
            "client": {
                "vite": {...},
                "ts": {...}
            }
        }
    }

# Step 3: Deep merge user config with defaults
client_config = JacClientConfig.load(config)
vite_config = client_config.get_vite_config()  # Merged result

# Step 4: Generate files
vite_config_js = generate_vite_config(vite_config)
package_json = generate_package_json(client_config.get_package_config())
```

### 3. Default Configuration Files

Located in `jac-client/jac_client/plugin/defaults/`:

#### vite_config.json
```json
{
	"plugins": ["react()"],
	"lib_imports": ["import react from '@vitejs/plugin-react'"],
	"resolve": {
		"alias": {
			"@jac-client/utils": "compiled/client_runtime.js",
			"@jac-client/assets": "compiled/assets"
		},
		"extensions": [".mjs", ".js", ".mts", ".ts", ".jsx", ".tsx", ".json"]
	},
	"build": {
		"rollupOptions": {
			"output": {
				"entryFileNames": "client.[hash].js",
				"assetFileNames": "[name].[ext]"
			}
		}
	}
}
```

#### tsconfig.json
```json
{
	"compilerOptions": {
		"target": "ES2020",
		"module": "ESNext",
		"jsx": "react-jsx",
		"strict": true,
		"moduleResolution": "bundler",
		"allowImportingTsExtensions": true,
		"resolveJsonModule": true,
		"isolatedModules": true
	},
	"include": ["components/**/*"],
	"exclude": [".jac"]
}
```

#### package_scripts.json
```json
{
	"build": "npm run compile && vite build",
	"dev": "vite dev",
	"preview": "vite preview",
	"compile": "babel compiled --out-dir build --extensions '.jsx,.js' --out-file-extension .js"
}
```

### 4. Deep Merge Strategy

User configuration is deeply merged with defaults:

```python
# Example: User specifies only one Vite plugin
# User jac.toml:
[plugins.client.vite]
plugins = ["tailwindcss()"]

# Result after merge:
{
	"plugins": ["react()", "tailwindcss()"],  # React preserved from defaults
	"lib_imports": ["import react...", "import tailwindcss..."],
	"resolve": { ... }  # All defaults preserved
}
```

**Merge Rules:**
- Lists are concatenated (plugins, lib_imports, include, exclude)
- Dicts are recursively merged
- User values override defaults at the same key
- Nested structures are preserved

---

## Build Pipeline Deep Dive

### Complete Build Flow

```
┌─────────────────────────────────────────────────────────┐
│ Phase 1: Jac Compilation                                │
│ Input: src/app.jac                                      │
│                                                          │
│ 1. Compile client_runtime.cl.jac → client_runtime.js   │
│ 2. Compile root module → JavaScript                     │
│ 3. Extract exports and globals from manifest            │
│                                                          │
│ Output: compiled/app.js + collected_exports             │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│ Phase 2: Recursive Dependency Resolution                │
│                                                          │
│ For each import in app.js:                             │
│   - If .jac file: Compile to JS, extract exports       │
│   - If .js/.ts/.tsx: Copy as-is                        │
│   - If .css/.png/etc: Copy to compiled/                │
│   - If bare import (lodash): Skip (handled by Vite)    │
│                                                          │
│ Preserve folder structure from source root              │
│                                                          │
│ Output: compiled/ directory with full dependency tree   │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│ Phase 3: Babel Transpilation                            │
│                                                          │
│ Run: babel compiled --out-dir build                     │
│                                                          │
│ - Transpile ES6+ → ES5 compatibility                    │
│ - Preserve import statements (handled by Vite)          │
│ - Apply Babel presets: preset-env, preset-react        │
│                                                          │
│ Output: build/ directory (transpiled code)              │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│ Phase 4: Asset Processing                               │
│                                                          │
│ - Copy CSS files: compiled/*.css → build/*.css         │
│ - Copy images, fonts, other assets                      │
│ - Ensure import paths are correct for Vite              │
│                                                          │
│ Output: build/ directory with all assets                │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│ Phase 5: Entry Point Generation                         │
│                                                          │
│ Create build/main.js:                                   │
│   - Import React and ReactDOM                           │
│   - Import app component                                │
│   - Render: ReactDOM.createRoot(...).render(<App />)   │
│                                                          │
│ Output: build/main.js (entry point)                     │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│ Phase 6: Vite Bundling                                  │
│                                                          │
│ 1. Ensure node_modules exists (npm install if needed)   │
│ 2. Generate vite.config.js from jac.toml               │
│ 3. Run: npm run build (vite build)                     │
│ 4. Process CSS imports → dist/main.css                 │
│ 5. Bundle JavaScript → dist/client.[hash].js           │
│ 6. Apply minification (esbuild/terser)                 │
│ 7. Generate source maps if enabled                      │
│                                                          │
│ Output: dist/client.[hash].js + dist/main.css          │
└─────────────────────────────────────────────────────────┘
```

### Generated File Locations

| Phase | Input | Output | Description |
|-------|-------|--------|-------------|
| 1. Compilation | `src/app.jac` | `.jac/client/compiled/app.js` | Jac → JavaScript |
| 2. Dependencies | `import "./utils"` | `.jac/client/compiled/utils.js` | Resolved imports |
| 3. Transpilation | `compiled/*.js` | `.jac/client/build/*.js` | ES6+ → ES5 |
| 4. Assets | `compiled/*.css` | `.jac/client/build/*.css` | Asset copying |
| 5. Entry | - | `.jac/client/build/main.js` | React entry |
| 6. Bundle | `build/main.js` | `.jac/client/dist/client.[hash].js` | Final bundle |

### Folder Structure Preservation

The build system preserves folder structure from a **source root** (parent of entry point):

**Example:**
```
Project structure:
my-app/
├── src/
│   ├── app.jac (entry-point)
│   ├── utils.jac
│   └── components/
│       └── Button.jac

Compiled output (.jac/client/compiled/):
├── app.js
├── utils.js
└── components/
    └── Button.js
```

This enables relative imports to work correctly:
```jac
# In app.jac:
cl import from .components.Button { Button }

# Compiles to app.js:
import { Button } from "./components/Button.js";
```

---

## Plugin Architecture

### How Jac-Client Integrates with Core

JAC uses a **pluggy**-based plugin system with hooks:

#### 1. Plugin Registration

**Entry point** (setup.py):
```python
entry_points={
	"jac": [
		"client = jac_client:JacClientPlugin"
	]
}
```

#### 2. Hook Implementation

**plugin_config.jac:**
```jac
@hookimpl
static def get_plugin_metadata() -> dict {
	return {
		"name": "client",
		"version": "1.0.0",
		"description": "Client-side rendering with Vite"
	};
}

@hookimpl
static def get_config_schema() -> dict {
	return {
		"plugins": {
			"client": {
				"vite": {...},
				"ts": {...}
			}
		}
	};
}

@hookimpl
static def register_dependency_type() -> dict {
	return {
		"npm": {
			"install_handler": _npm_install_handler,
			"uninstall_handler": _npm_uninstall_handler,
			"install_dir": ".jac/client/configs",
			"cli_flag": "--cl"
		}
	};
}
```

#### 3. CLI Integration

**cli.jac:**
```jac
@cmd_registry.register(source="jac-client", priority=200)
def create_cl(args) -> None {
	# Handles: jac create --cl my-app
	# Creates organized folder structure
}
```

**Priority levels:**
- CORE = 100 (core jac commands)
- PLUGIN = 200 (plugin commands, can override core)
- USER = 300 (user-defined commands)

#### 4. Available Hooks

| Hook | Purpose | Implemented By |
|------|---------|----------------|
| `get_plugin_metadata` | Plugin identification | plugin_config.jac |
| `get_config_schema` | Define `[plugins.client]` schema | plugin_config.jac |
| `register_dependency_type` | Register npm as dependency type | plugin_config.jac |
| `create_cmd` | Extend `jac create` command | cli.jac |
| `add_cmd` | Extend `jac add` command | cli.jac |
| `remove_cmd` | Extend `jac remove` command | cli.jac |

---

## Advanced Configuration Patterns

### 1. Environment-Specific Configuration

While not explicitly documented, you can use environment profiles:

```toml
[project]
name = "my-app"
entry-point = "src/app.jac"

[plugins.client.vite.build]
sourcemap = true                    # Development default
minify = false

# Production profile
[environments.production.plugins.client.vite.build]
sourcemap = false
minify = "esbuild"
```

Run with: `JAC_ENV=production jac serve`

### 2. Path Aliases for Clean Imports

```toml
[plugins.client.vite.resolve.alias]
"@components" = "./src/components"
"@hooks" = "./src/hooks"
"@utils" = "./src/utils"
"@styles" = "./src/styles"
"@assets" = "./assets"
"@" = "./src"
```

**Usage in Jac:**
```jac
cl import from '@components/Button' { Button }
cl import from '@hooks/useAuth' { useAuth }
cl import from '@utils/format' { formatDate }
```

### 3. Custom Vite Plugins

**Create plugin:**
```javascript
// my-vite-plugin.js
export default function myPlugin(options) {
	return {
		name: 'my-plugin',
		transform(code, id) {
			// Custom transformation
			return code;
		}
	};
}
```

**Configure in jac.toml:**
```toml
[plugins.client.vite]
plugins = ["myPlugin({ option: 'value' })"]
lib_imports = ["import myPlugin from './my-vite-plugin.js'"]
```

### 4. TypeScript Strict Mode

```toml
[plugins.client.ts.compilerOptions]
strict = true
strictNullChecks = true
strictFunctionTypes = true
noImplicitAny = true
noUnusedLocals = true
noUnusedParameters = true
noFallthroughCasesInSwitch = true
```

### 5. Multiple Entry Points (Advanced)

For projects with multiple apps:

```toml
# Main app
[project]
entry-point = "src/app.jac"

# Additional apps can be built separately
# Create separate jac.toml in subdirectories
# Or use build scripts to switch entry-point
```

### 6. Optimized Production Build

```toml
[plugins.client.vite.build]
minify = "esbuild"                # Fast minification
sourcemap = false                 # No source maps in prod
cssCodeSplit = true               # Split CSS per component
emptyOutDir = true                # Clean before build

[plugins.client.vite.build.rollupOptions]
treeshake = true                  # Remove dead code

[plugins.client.vite.build.rollupOptions.output]
chunkFileNames = "chunks/[name].[hash].js"
assetFileNames = "assets/[name].[ext]"
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: Module Not Found

**Symptom:**
```
Error: Cannot find module './components/Button'
```

**Solution:**
1. Check if folder structure is preserved in compiled/
2. Verify import path matches file structure
3. Ensure file extension is correct (.jac compiles to .js)

#### Issue 2: Vite Plugin Not Loading

**Symptom:**
```
Error: Plugin 'tailwindcss' not found
```

**Solution:**
1. Ensure plugin is installed: `jac add --cl @tailwindcss/vite`
2. Check lib_imports includes correct import statement
3. Verify plugin function call syntax in plugins array

#### Issue 3: TypeScript Errors

**Symptom:**
```
Error: Property 'foo' does not exist on type 'Bar'
```

**Solution:**
1. Install type definitions: `jac add --cl @types/library --dev`
2. Adjust strictness in ts.compilerOptions
3. Add custom type declarations if needed

#### Issue 4: Build Fails with "npm install needed"

**Symptom:**
```
Error: node_modules not found. Please run npm install.
```

**Solution:**
1. Build system should auto-install, but manually run:
   ```bash
   cd .jac/client/configs
   npm install
   ```
2. Check package.json was generated correctly
3. Verify npm is installed and accessible

#### Issue 5: CSS Not Loading

**Symptom:** Styles not applied, CSS file not generated

**Solution:**
1. Ensure CSS import in Jac file: `cl import "./styles.css"`
2. Check CSS file copied to compiled/ directory
3. Verify Vite processes CSS imports (check vite.config.js)
4. Look for CSS in dist/main.css

#### Issue 6: Slow Build Times

**Solution:**
1. Disable source maps in development:
   ```toml
   [plugins.client.vite.build]
   sourcemap = false
   ```
2. Use esbuild for faster minification:
   ```toml
   [plugins.client.vite.build]
   minify = "esbuild"
   ```
3. Enable Vite caching (enabled by default)
4. Reduce TypeScript strictness temporarily

---

## Best Practices

### 1. Version Control

**.gitignore:**
```gitignore
# Generated build artifacts
.jac/
__jaccache__/
dist/
build/

# npm dependencies
node_modules/
package-lock.json

# Keep jac.toml committed
!jac.toml
```

### 2. Dependency Management

**Use semantic versioning:**
```toml
[dependencies.npm]
lodash = "^4.17.21"      # Caret: Compatible updates
axios = "~1.6.0"         # Tilde: Patch updates only
react = "18.2.0"         # Exact version
recharts = "latest"      # Always latest (not recommended for prod)
```

**Separate dev dependencies:**
```toml
[dependencies.npm.dev]
"@types/react" = "^18.2.0"
sass = "^1.77.8"
typescript = "^5.0.0"
```

### 3. Configuration Organization

**Keep jac.toml clean and commented:**
```toml
# ============================================================
# DEVELOPMENT CONFIGURATION
# ============================================================
[plugins.client.vite.server]
port = 3000
open = true

# ============================================================
# PRODUCTION BUILD OPTIMIZATION
# ============================================================
[plugins.client.vite.build]
minify = "esbuild"
sourcemap = false
```

### 4. Path Aliases

**Use consistent naming:**
```toml
[plugins.client.vite.resolve.alias]
"@components" = "./src/components"   # Plural
"@hooks" = "./src/hooks"             # Plural
"@utils" = "./src/utils"             # Plural
"@types" = "./src/types"             # Plural
"@" = "./src"                        # Root shortcut
```

### 5. TypeScript Configuration

**Start with strict mode, relax if needed:**
```toml
[plugins.client.ts.compilerOptions]
strict = true                        # All strict checks
noUnusedLocals = true                # Catch unused variables
noUnusedParameters = true            # Catch unused params
```

### 6. Build Optimization

**Development:**
```toml
[plugins.client.vite.build]
sourcemap = true                     # Enable debugging
minify = false                       # Faster builds
```

**Production:**
```toml
[plugins.client.vite.build]
sourcemap = false                    # Smaller bundles
minify = "esbuild"                   # Fast minification
cssCodeSplit = true                  # Split CSS
```

### 7. Custom Headers

**For SharedArrayBuffer support:**
```toml
[environments.response.headers]
"Cross-Origin-Opener-Policy" = "same-origin"
"Cross-Origin-Embedder-Policy" = "require-corp"
```

**For CORS:**
```toml
[environments.response.headers]
"Access-Control-Allow-Origin" = "*"
"Access-Control-Allow-Methods" = "GET, POST, PUT, DELETE, OPTIONS"
"Access-Control-Allow-Headers" = "Content-Type, Authorization"
```

---

## Summary

### Key Takeaways

1. **Single Configuration**: `jac.toml` replaces multiple JavaScript config files
2. **Deep Merge**: User config is deeply merged with sensible defaults
3. **Generated Configs**: Build system generates vite.config.js, package.json, tsconfig.json
4. **Plugin Architecture**: jac-client uses pluggy hooks to integrate with core
5. **Build Pipeline**: 6-phase pipeline from .jac to optimized JavaScript bundle
6. **Folder Preservation**: Source folder structure is maintained for relative imports
7. **Git-Friendly**: Only jac.toml committed, all generated files gitignored

### Configuration Checklist

- [ ] Set project metadata (name, version, entry-point)
- [ ] Configure Vite plugins if using Tailwind, Sass, etc.
- [ ] Set up path aliases for clean imports
- [ ] Configure TypeScript strictness level
- [ ] Add npm dependencies with semantic versions
- [ ] Set development server port and options
- [ ] Configure production build optimization
- [ ] Set up custom response headers if needed
- [ ] Add .jac/ to .gitignore
- [ ] Test build with `jac serve`

### Additional Resources

- **Official Docs**: `/home/ahzan/Documents/jaseci/jaseci/docs/docs/jac-client`
- **Examples**: `/home/ahzan/Documents/jaseci/jaseci/jac-client/examples`
- **Source Code**: `/home/ahzan/Documents/jaseci/jaseci/jac-client/jac_client/plugin`

---

**End of Guide**
