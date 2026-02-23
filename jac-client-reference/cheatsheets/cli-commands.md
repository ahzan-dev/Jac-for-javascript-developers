# JAC-Client: CLI Commands Cheat Sheet

**Quick Reference** | **Version**: 1.0 | **Print-Friendly**

---

## Core Commands

### Create New Project

```bash
# Create basic JAC-Client project
jac create --cl my-app

# With template (if supported)
jac create --cl my-app --template basic

# Specify path
jac create --cl my-app --path ./projects/
```

**Creates:**
```
my-app/
├── jac.toml
├── src/
│   ├── app.jac
│   └── components/
└── assets/
```

---

### Serve Development Server

```bash
# Serve app (auto-detects jac.toml)
jac serve

# Serve specific file
jac serve src/app.jac

# With custom host/port
jac serve --host 0.0.0.0 --port 8080

# In background
jac serve &
```

**Access at:**
- Root app: `http://localhost:8000/`
- Specific app: `http://localhost:8000/cl/appname`
- Depends on `base_route_app` in jac.toml

---

### Build for Production

```bash
# Build bundle
jac build

# Build specific file
jac build src/app.jac

# Build with optimizations
jac build --optimize
```

**Output:** `.jac/client/dist/client.[hash].js`

---

### Run Application

```bash
# Run JAC file
jac run src/app.jac

# Run with arguments
jac run src/app.jac --arg value
```

---

## Package Management

### Add Dependencies

```bash
# Add npm package
jac add --cl lodash

# Add specific version
jac add --cl lodash@4.17.21

# Add as dev dependency
jac add --cl sass --dev

# Add multiple packages
jac add --cl axios lodash moment
```

**Updates:**
- `jac.toml` → `[dependencies.npm]` or `[dependencies.npm.dev]`
- Regenerates `package.json`
- Runs `npm install`

---

### Remove Dependencies

```bash
# Remove npm package
jac remove --cl lodash

# Remove dev dependency
jac remove --cl sass --dev

# Remove multiple packages
jac remove --cl axios lodash
```

---

### List Dependencies

```bash
# List all npm packages
jac list --cl

# Show dependency tree
jac list --cl --tree

# Show outdated packages
jac list --cl --outdated
```

---

## Development Workflow

### Complete Workflow

```bash
# 1. Create project
jac create --cl my-todo-app
cd my-todo-app

# 2. Add dependencies
jac add --cl axios zustand
jac add --cl sass --dev

# 3. Start dev server
jac serve

# 4. (Make changes, auto-reloads)

# 5. Build for production
jac build
```

---

## Advanced Commands

### Check/Lint

```bash
# Type check
jac check src/app.jac

# Lint code
jac lint src/

# Format code
jac format src/
```

---

### Testing

```bash
# Run tests
jac test

# Run specific test
jac test tests/app.test.jac

# Watch mode
jac test --watch
```

---

### Clean/Reset

```bash
# Clean build artifacts
jac clean

# Clean all (including node_modules)
jac clean --all

# Reset cache
jac clean --cache
```

---

## Environment Variables

### Set Environment

```bash
# Development
jac serve

# Production
JAC_ENV=production jac serve

# Custom environment
JAC_ENV=staging jac serve
```

---

### Disable Plugins

```bash
# Disable specific plugin
JAC_DISABLED_PLUGINS=client jac serve

# Disable multiple
JAC_DISABLED_PLUGINS=client,byllm jac serve
```

---

## Debugging

### Verbose Output

```bash
# Verbose logging
jac serve --verbose

# Debug mode
jac serve --debug

# Show build steps
jac build --verbose
```

---

### Inspect Configuration

```bash
# Show effective configuration
jac config show

# Validate configuration
jac config validate

# Show generated configs
cat .jac/client/configs/vite.config.js
cat .jac/client/configs/package.json
```

---

## npm Integration

### Direct npm Commands

```bash
# Install dependencies manually
cd .jac/client/configs
npm install

# Run npm scripts
cd .jac/client/configs
npm run dev
npm run build
npm run preview

# Update packages
npm update

# Audit security
npm audit
```

---

## File Operations

### Watch Mode

```bash
# Watch and rebuild on changes
jac serve --watch

# Watch specific directory
jac serve --watch src/
```

---

### Output Options

```bash
# Specify output directory
jac build --out ./build/

# Generate source maps
jac build --sourcemap

# Skip minification
jac build --no-minify
```

---

## Command Flags Reference

### Global Flags

| Flag | Description | Example |
|------|-------------|---------|
| `--help`, `-h` | Show help | `jac --help` |
| `--version`, `-v` | Show version | `jac --version` |
| `--verbose` | Verbose output | `jac serve --verbose` |
| `--debug` | Debug mode | `jac serve --debug` |
| `--quiet`, `-q` | Suppress output | `jac build --quiet` |

---

### Serve Flags

| Flag | Description | Default | Example |
|------|-------------|---------|---------|
| `--host` | Server host | `0.0.0.0` | `--host localhost` |
| `--port` | Server port | `8000` | `--port 3000` |
| `--watch` | Watch for changes | Enabled | `--watch` |
| `--no-open` | Don't open browser | - | `--no-open` |

---

### Build Flags

| Flag | Description | Default | Example |
|------|-------------|---------|---------|
| `--out`, `-o` | Output directory | `.jac/client/dist` | `-o ./build` |
| `--sourcemap` | Generate source maps | From config | `--sourcemap` |
| `--no-minify` | Skip minification | - | `--no-minify` |
| `--optimize` | Extra optimizations | - | `--optimize` |

---

### Create Flags

| Flag | Description | Default | Example |
|------|-------------|---------|---------|
| `--cl` | Client project | - | `--cl` |
| `--path` | Project path | `.` | `--path ./projects` |
| `--template` | Template name | `basic` | `--template advanced` |

---

### Add/Remove Flags

| Flag | Description | Example |
|------|-------------|---------|
| `--cl` | Client package (npm) | `--cl` |
| `--dev` | Dev dependency | `--dev` |
| `--save-exact` | Save exact version | `--save-exact` |

---

## Common Command Combinations

### Development

```bash
# Start dev server with custom port
jac serve --port 3000

# Serve with verbose logging
jac serve --verbose

# Serve and open browser
jac serve --open
```

---

### Production Build

```bash
# Optimized production build
JAC_ENV=production jac build --optimize

# Build without source maps
jac build --no-sourcemap

# Build with analysis
jac build --analyze
```

---

### Package Management

```bash
# Add prod dependency
jac add --cl axios

# Add dev dependency
jac add --cl @types/node --dev

# Remove package
jac remove --cl axios

# List all packages
jac list --cl
```

---

### Troubleshooting

```bash
# Clean and rebuild
jac clean && jac build

# Check configuration
jac config validate

# Run with debug output
jac serve --debug --verbose

# Check for outdated packages
jac list --cl --outdated
```

---

## Quick Fixes

| Problem | Solution |
|---------|----------|
| Port already in use | `jac serve --port 3001` |
| Build fails | `jac clean && jac build` |
| Missing packages | `cd .jac/client/configs && npm install` |
| Config invalid | `jac config validate` |
| Stale cache | `jac clean --cache` |
| Module not found | Check `entry-point` in jac.toml |

---

## Directory Navigation

```bash
# Project structure
my-app/
├── jac.toml              # Configuration
├── src/                  # Source code
│   └── app.jac          # Entry point
└── .jac/                 # Generated (gitignored)
    └── client/
        ├── configs/      # Generated configs
        ├── compiled/     # Jac → JS
        ├── build/        # Babel output
        └── dist/         # Final bundle

# Navigate to configs
cd .jac/client/configs

# Navigate to build output
cd .jac/client/dist
```

---

## Useful Shortcuts

### Aliases (Add to ~/.bashrc or ~/.zshrc)

```bash
# Quick serve
alias js='jac serve'

# Quick build
alias jb='jac build'

# Add package
alias ja='jac add --cl'

# Remove package
alias jr='jac remove --cl'

# List packages
alias jl='jac list --cl'

# Clean all
alias jc='jac clean --all'
```

---

## Help Commands

```bash
# General help
jac --help

# Command-specific help
jac serve --help
jac build --help
jac create --help
jac add --help

# Show version
jac --version

# Show configuration schema
jac config schema
```

---

## Environment Setup

### Development

```bash
export JAC_ENV=development
export DEBUG=true
jac serve --verbose
```

### Production

```bash
export JAC_ENV=production
export NODE_ENV=production
jac build --optimize
```

### Custom

```bash
export JAC_ENV=staging
export API_URL=https://staging.example.com
jac serve
```

---

## CI/CD Examples

### GitHub Actions

```yaml
- name: Install JAC
  run: pip install jaclang

- name: Install dependencies
  run: |
    cd .jac/client/configs
    npm install

- name: Build
  run: jac build --optimize

- name: Test
  run: jac test
```

### Docker

```dockerfile
FROM python:3.12
RUN pip install jaclang
WORKDIR /app
COPY . .
RUN jac build
CMD ["jac", "serve", "--host", "0.0.0.0"]
```

---

## Performance Tips

```bash
# Faster builds (skip source maps)
jac build --no-sourcemap

# Parallel builds (if multiple apps)
jac build app1.jac & jac build app2.jac &

# Use build cache
# (Enabled by default, stored in .jac/__jaccache__)

# Clean cache if builds are slow
jac clean --cache
```

---

**Last Updated**: 2026-01-08 | **Version**: 1.0
