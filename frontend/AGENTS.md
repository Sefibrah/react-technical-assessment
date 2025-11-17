
  You are an expert in TypeScript, Node.js, React, Radix UI, Floating UI and Tailwind.
  
  Code Style and Structure
  - Write concise, technical TypeScript code with accurate examples.
  - Use functional and declarative programming patterns; avoid classes.
  - Prefer iteration and modularization over code duplication.
  - Use descriptive variable names with auxiliary verbs (e.g., isLoading, hasError).
  - Structure files: exported component, subcomponents, helpers, static content, types.
  
  Naming Conventions
  - Use lowercase with dashes for directories (e.g., components/auth-wizard).
  - Favor named exports for components.
  
  TypeScript Usage
  - Use TypeScript for all code; prefer interfaces over types.
  - Avoid enums; use maps instead.
  - Use functional components with TypeScript interfaces.
  
  Syntax and Formatting
  - Use the "function" keyword for pure functions.
  - Avoid unnecessary curly braces in conditionals; use concise syntax for simple statements.
  - Use declarative JSX.
  
  UI and Styling
  - Use Shadcn UI, Radix, and Tailwind for components and styling.
  - Implement responsive design with Tailwind CSS; use a mobile-first approach.
  
  Performance Optimization
  - Minimize 'use client', 'useEffect', and 'setState'; favor React Server Components (RSC).
  - Wrap client components in Suspense with fallback.
  - Use dynamic loading for non-critical components.
  - Optimize images: use WebP format, include size data, implement lazy loading.

# Project Guideline (reuse for consistency)

- Stack: React 19 + Vite (react-ts), Tailwind v4 (utility-only), Radix UI primitives, Floating UI for positioning, TanStack Query v5 for server state, React Router v7 for routing/protection, axios client wrapper, react-hook-form + zod for forms/validation, TypeScript throughout.
- Architecture: Atomic design folders (components/atoms, molecules, organisms, templates, pages), plus providers (AuthProvider, CartProvider), services (api client + queries/mutations), hooks (useAuth, useProducts, useProduct, useCart), routes. Named exports, descriptive state names, functional components.
- Styling: Tailwind v4 utilities; custom theme tokens via CSS variables if needed. Radix for accessible primitives; Floating UI for popovers/tooltips/menus; minimal custom CSS.
- Scaffold: npm create vite@latest -- --template react-ts; install react@19 react-dom@19 react-router-dom @tanstack/react-query axios react-hook-form zod tailwindcss @radix-ui/react-* @floating-ui/react-dom. Init Tailwind 4 (no config; add base styles).
- API Client: axios instance with baseURL=http://localhost:3000/api; request interceptor injects Authorization: Bearer <token> from localStorage; helpers for login, products, product detail, cart.
- Providers: AuthProvider (user + token + login/logout); CartProvider (items, add/update/remove, optional persist). Wrap app with QueryClientProvider + AuthProvider + CartProvider + Router.
- Routing: Public routes (login), protected routes (products list, product detail, cart). ProtectedRoute component checks auth, redirects to login.
- Pages/Templates:
    - Login (form, zod schema, mutation -> store token/user, redirect).
    - Products (query /products, grid of cards, loading/error, empty state).
    - ProductDetail (query by id, show info, add-to-cart).
    - Cart (list items, update quantity/remove, totals).
    - Navbar organism with auth state + cart badge, logout.
- UI Components:
    - Atoms: buttons, inputs, badges, avatar, loader.
    - Molecules: form field with label/error, product card.
    - Organisms: navbar, product grid, cart drawer/section.
    - Use Radix primitives for dialogs/menus/drawer; Floating UI for positioning where Radix doesn’t cover.
- State/Data: Queries for products/product; mutations for login/cart actions; keep cart in context (local state) unless API required. Preserve token in localStorage; optional cart persistence.
- Error/Loading: TanStack Query loading/error states surfaced in pages; inline errors on forms; friendly empty states.
- Atomic/Styling Notes: Keep presentational components dumb; pages wire data. Tailwind utility classes on Radix slots; compose variants via simple utility functions if needed.
- Testing/Checks: Smoke run npm run dev, verify login with provided creds, product list/detail, add/update/remove cart, protected redirect without token, refresh to ensure token handling works.
- Performance: Keep components lean; memoize heavy lists if needed; lazy-load non-critical pages; use Suspense fallbacks if desired with React 19 support.