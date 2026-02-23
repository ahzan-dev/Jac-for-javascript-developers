# JAC for JavaScript Developers - Project Structure Guide

This document explains how this learning resource is organized. Use this when uploading files to Claude Desktop (since folders cannot be uploaded directly).

---

## Overview

This is a comprehensive learning resource for JavaScript developers transitioning to JAC-Client. The project contains:

1. **Tutorial Chapters** (01-16): Progressive learning path from beginner to advanced
2. **Architecture Documentation**: Deep dive into how JAC-Client works internally
3. **All-in-One Example**: A complete real-world project showing JAC-Client in action

---

## Directory Organization

```
Jac-for-javascript-developers/
├── README.md                           # Main entry point, overview, quick start
├── JAC-CLIENT-CHEATSHEET.md           # Quick reference for all syntax
├── architecture-deep-dive.md          # HOW JAC-CLIENT IS ARCHITECTED (see below)
├── PROJECT-STRUCTURE.md               # This file
│
├── 01-introduction/                   # BEGINNER: Start here
│   ├── 01-what-is-jac.md             # Introduction to JAC-Client
│   ├── 02-quick-start.md             # Your first JAC program
│   └── 03-syntax-cheatsheet.md       # Quick syntax reference
│
├── 02-core-syntax/                    # BEGINNER: Core language features
│   ├── 01-variables-and-types.md     # Variables, types, None vs null
│   ├── 02-functions.md               # Function declarations
│   ├── 03-lambda-functions.md        # Arrow function equivalents
│   ├── 04-operators.md               # and/or/not vs &&/||/!
│   └── 05-control-flow.md            # if/else, match statements
│
├── 03-components/                     # BEGINNER: Building UI
│   ├── 01-basic-components.md        # Component structure in JAC
│   ├── 02-props.md                   # Passing data to components
│   ├── 03-children.md                # Composition patterns
│   └── 04-jsx-in-jac.md              # Using JSX in JAC
│
├── 04-state-and-hooks/                # INTERMEDIATE: Reactivity
│   ├── 01-useState.md                # State management
│   ├── 02-useEffect.md               # Side effects
│   ├── 03-useCallback-useMemo.md     # Performance optimization
│   ├── 04-useRef.md                  # DOM references
│   └── 05-custom-hooks.md            # Creating reusable hooks
│
├── 05-event-handling/                 # INTERMEDIATE: User interactions
│   ├── 01-click-events.md            # Click handlers
│   ├── 02-form-events.md             # Form submissions
│   └── 03-keyboard-events.md         # Keyboard inputs
│
├── 06-conditional-rendering/          # INTERMEDIATE: Dynamic UI
│   ├── 01-if-else.md                 # Basic conditionals
│   ├── 02-ternary.md                 # Ternary expressions
│   ├── 03-logical-operators.md       # and/or for rendering
│   └── 04-advanced-patterns.md       # Complex conditional logic
│
├── 07-lists-and-loops/                # INTERMEDIATE: Collections
│   ├── 01-for-loops.md               # Traditional for loops
│   ├── 02-for-in-loops.md            # Iterating collections
│   ├── 03-while-loops.md             # While loops
│   ├── 04-array-methods.md           # map, filter, reduce
│   └── 05-rendering-lists.md         # Rendering arrays in JSX
│
├── 08-exception-handling/             # INTERMEDIATE: Error handling
│   └── index.md                       # try/except patterns
│
├── 09-imports-and-exports/            # ADVANCED: Modules
│   └── index.md                       # cl import syntax, exports
│
├── 16-appendix/                       # REFERENCE: Complete guide
│   └── index.md                       # Gotchas, migration tips
│
└── all-in-one/                        # REAL PROJECT EXAMPLE (see below)
    ├── jac.toml                       # Project configuration
    ├── package.json                   # NPM dependencies
    ├── README.md                      # Project overview
    └── src/                           # Source code
        ├── app.jac                    # Entry point
        ├── app.cl.jac                 # Client-side entry
        ├── components/                # Reusable components
        ├── pages/                     # Page components
        ├── hooks/                     # Custom hooks
        ├── context/                   # React context
        ├── constants/                 # Static data
        ├── utils/                     # Helper functions
        └── styles/                    # CSS files
```

---

## 📚 Understanding JAC-Client Architecture

**See: `architecture-deep-dive.md`**

This file explains:
- How JAC-Client compiles to JavaScript/React
- The `cl { }` block and client-side code
- Import system and how it maps to ES6 imports
- Type system and how it relates to TypeScript
- Build process and tooling
- Compiler internals and optimization

**Read this to understand HOW JAC-CLIENT WORKS internally.**

---

## 🚀 Real-World Project Example

**See: `all-in-one/` directory**

This is a complete Budget Planner application built with JAC-Client. It demonstrates:

### Project Structure
```
all-in-one/src/
├── app.jac                    # Entry point (required)
├── app.cl.jac                 # Client-side specific code
├── components/                # Reusable UI components
│   ├── Header.jac            # Navigation header
│   ├── TransactionList.jac   # List of transactions
│   ├── TransactionForm.jac   # Add transaction form
│   ├── TransactionItem.jac   # Single transaction
│   ├── CategoryFilter.jac    # Filter by category
│   ├── ProfitOverview.jac    # Profit summary
│   ├── Summary.jac           # Overall summary
│   └── PieChart.tsx          # Chart component (TypeScript!)
├── pages/                     # Page components
│   ├── BudgetPlanner.jac     # Main budget page
│   ├── LandingPage.jac       # Landing page
│   ├── LandingPage.cl.jac    # Landing page client code
│   ├── FeaturesTest.jac      # Feature examples
│   └── FeaturesTest.cl.jac   # Feature examples client code
├── hooks/                     # Custom React hooks
│   ├── useBudget.jac         # Budget state management
│   └── useLocalStorage.jac   # LocalStorage hook
├── context/                   # React Context
│   └── BudgetContext.jac     # Global budget state
├── constants/                 # Static data
│   ├── clients.jac           # Client data
│   └── categories.jac        # Category definitions
├── utils/                     # Helper functions
│   ├── formatters.jac        # Date/number formatting
│   └── helpers.js            # JS utility functions
└── styles/                    # CSS
    ├── global.css            # Global styles
    └── landing.css           # Landing page styles
```

### Key Patterns Demonstrated

1. **Component Organization**: How to structure reusable components
2. **State Management**: Context API + custom hooks pattern
3. **Form Handling**: Controlled inputs and validation
4. **Data Persistence**: LocalStorage integration
5. **Styling**: CSS imports and inline styles
6. **Mixed Languages**: Using .tsx (TypeScript) with .jac files
7. **Project Configuration**: jac.toml setup
8. **NPM Integration**: Using React packages

**Refer to this directory to see HOW JAC-CLIENT IS USED IN PRACTICE.**

---

## How to Use This Resource with Claude Desktop

Since Claude Desktop doesn't support folder uploads, you can:

1. **Start with**: `README.md` - Get overview
2. **Learn basics**: Upload files from `01-introduction/`, `02-core-syntax/`, `03-components/`
3. **Learn intermediate**: Upload files from `04-state-and-hooks/` through `07-lists-and-loops/`
4. **Understand architecture**: Upload `architecture-deep-dive.md`
5. **See real example**: Upload files from `all-in-one/src/` to see patterns in action
6. **Quick reference**: Keep `JAC-CLIENT-CHEATSHEET.md` handy

---

## Learning Path Recommendation

### For Quick Reference
→ Upload `JAC-CLIENT-CHEATSHEET.md`

### For Complete Understanding
1. `README.md` - Overview
2. `01-introduction/01-what-is-jac.md` - What is JAC?
3. `02-core-syntax/` files - Learn the syntax
4. `03-components/` files - Build UI components
5. `architecture-deep-dive.md` - Understand internals
6. `all-in-one/src/` files - See real patterns

### For Specific Topics
- **State management** → `04-state-and-hooks/01-useState.md` + `all-in-one/src/context/BudgetContext.jac`
- **Forms** → `05-event-handling/02-form-events.md` + `all-in-one/src/components/TransactionForm.jac`
- **Custom hooks** → `04-state-and-hooks/05-custom-hooks.md` + `all-in-one/src/hooks/`
- **Project setup** → `all-in-one/jac.toml` + `all-in-one/package.json`

---

## Key Files to Upload for Claude Desktop

### Essential Files (Start Here)
1. `PROJECT-STRUCTURE.md` (this file)
2. `README.md`
3. `JAC-CLIENT-CHEATSHEET.md`

### Core Learning Files
4. `01-introduction/01-what-is-jac.md`
5. `01-introduction/02-quick-start.md`
6. `02-core-syntax/01-variables-and-types.md`
7. `02-core-syntax/02-functions.md`
8. `02-core-syntax/03-lambda-functions.md`
9. `03-components/01-basic-components.md`
10. `04-state-and-hooks/01-useState.md`

### Architecture & Real Example
11. `architecture-deep-dive.md` - **Understand how JAC-Client works**
12. `all-in-one/README.md` - **Real project overview**
13. `all-in-one/src/app.jac` - **Entry point example**
14. `all-in-one/src/components/TransactionForm.jac` - **Form example**
15. `all-in-one/src/hooks/useBudget.jac` - **Custom hook example**

---

## File Naming Conventions

- `.jac` - JAC source files
- `.cl.jac` - Client-side only JAC files
- `.session` - Session configuration
- `.toml` - Project configuration
- `.tsx` / `.ts` - TypeScript files (can be used alongside JAC)
- `.js` - JavaScript files (can be imported in JAC)
- `.css` - Stylesheets

---

## Questions to Ask Claude Desktop

Once you upload the files, you can ask:

- "How do I convert this React component to JAC?"
- "Show me how to implement [feature] based on the all-in-one example"
- "Explain the difference between JAC and JavaScript for [concept]"
- "How does the architecture work? (refer to architecture-deep-dive.md)"
- "Show me the pattern for [state/forms/hooks] from the all-in-one project"

---

## Additional Resources

- **JAC-CLIENT-CHEATSHEET.md**: Quick syntax reference
- **architecture-deep-dive.md**: How JAC-Client is architected
- **all-in-one/**: How JAC-Client is used in a real project
- **README.md**: Main documentation entry point

---

**Ready to learn JAC-Client?** Start by uploading this file along with `README.md` and `JAC-CLIENT-CHEATSHEET.md` to Claude Desktop!
