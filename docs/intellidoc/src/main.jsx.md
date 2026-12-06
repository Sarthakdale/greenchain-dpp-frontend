# Documentation: `src/main.jsx`

### 🎯 Purpose & Scope
Application entry point and root rendering module. Bootstrapes the React application by creating the root DOM node, wrapping the root component in `StrictMode` for development-time checks (e.g., double-render warnings, deprecated API alerts), and initiating the React reconciliation process. Serves as the single point of DOM attachment (`root`) and enforces the app's top-level structure.

### 🏗️ Architecture & Component Design
- **Design Patterns Applied**: Entry point pattern, StrictMode wrapper pattern, single-root DOM instantiation.
- **Interacting Components & Callers**: The sole importer of `src/App.jsx` and `src/index.css`. No other modules import this file; it is the genesis of the React tree.
- **Class/Module Structure**: ES module exporting nothing (default usage as a script entry). Imports `StrictMode` from `react`, `createRoot` from `react-dom/client`, CSS, and the `App` component.

### 📦 Key Functions / Classes
| Name | Type | Description |
|------|------|-------------|
| `createRoot` | Function (from `react-dom/client`) | Creates a root instance attached to a DOM node. Replaces legacy `render` in React 18+, enables concurrent features and automatic batching. |
| `render` | Method (on root instance) | Renders a React element tree into the root. Called once with `<StrictMode><App /></StrictMode>`. |
| `StrictMode` | Component (from `react`) | Development-only wrapper that activates additional checks and warnings for its descendants (e.g., unsafe lifecycle methods, legacy context). Does not render visible UI. |
| `App` | Component (imported from `./App.jsx`) | The root application component rendering the dashboard/ui shell. |
| `index.css` | Module (imported from `./index.css`) | Global styles applied immediately upon module evaluation. |

### ⚙️ Logic Flow & Implementation Details
1. **Module Evaluation**: CSS `src/index.css` is imported first, ensuring global variables and rules are defined before any UI rendering.
2. **Dependency Import**: `react`, `react-dom/client`, local `./index.css`, and `./App.jsx` are imported. Order respects CSS-first loading, but JS imports execute in declaration order.
3. **Root Instantiation**: `createRoot(document.getElementById('root'))` selects the `#root` element from `index.html` and creates a concurrent React root instance.
4. **Tree Rendering**: `root.render(<StrictMode><App /></StrictMode