# Documentation: `src/App.jsx`

### 🎯 Purpose & Scope
Primary application shell for the GreenChain dashboard. Combines product lifecycle management, CRUD operations via REST API, CO2 footprint statistics, and conditional UI rendering. Serves as the central coordinator between mock timeline data, backend API, and the user interface. Solves the problem of integrating a product selection journey view with a persistent dashboard containing global statistics and an add-product form.

### 🏗️ Architecture & Component Design
- **Pattern**: React function component with Hooks (`useState`, `useEffect`). Follows a presenter/shell pattern where `App` manages global state and delegates detailed views.
- **Component Hierarchy**: 
  - `App` (this file) → manages state, API calls, and renders either the dashboard or a product-specific timeline.
  - `ProductDetails.jsx` (imported but primarily used as an alternative view; timeline logic in `App` is inline via JSX).
  - `App.css` → provides styling for containers, stats cards, timeline, and interactive elements.
- **Design Decisions**: 
  - Inline mock timeline data (`MOCK_TIMELINE`) for rapid prototyping without backend dependency for journey display.
  - Conditional rendering based on `selectedProductId` to toggle between dashboard and detailed journey view.
  - Form state (`showForm`, `newProduct`) co-located with submit handler for simplicity, suitable for a small-scale dashboard.

### 📦 Key Functions / Classes
| Name | Type | Description |
|------|------|-------------|
| `App` | function component | Main app shell; manages all state, fetch logic, and UI composition. |
| `MOCK_TIMELINE` | constant | Nested object holding timeline events grouped by product type (`RAW_MATERIAL`, `COMPONENT`, `FINAL_PRODUCT`). Used when `selectedProductId` is active. |
| `handleAddProduct` | function | Handles form submission via `POST /api/products`. Persists to backend, updates local state, resets form. |
| `handleStatusChange` | function | Handles status update via `PUT /api/products/{id}/status`. Refreshes the specific product card with server data. |
| `handleDelete` | function | Handles deletion via `DELETE /api/products/{id}`. Includes user confirmation; removes product from local state. |
| `useEffect` (initial fetch) | hook | `[]` dependency fetch on mount: `GET /api/products`. Populates `products` state. |
| `totalProducts` | derived | `products.length` — rendered in dashboard stats. |
| `totalCo2` | derived | `reduce` sum of `baseCo2Impact` across all products, `.toFixed(1)` — rendered as "kg" in stats. |
| `highImpactCount` | derived | `filter` count where `baseCo2Impact > 10` — rendered as urgent statistic. |