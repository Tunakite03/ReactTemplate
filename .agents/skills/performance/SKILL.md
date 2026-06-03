---
name: react-performance
description: React 19 performance guidelines focusing on memoization, dynamic loading, and rendering optimization.
---

# React 19 Performance Optimization

Performance in React 19 is driven by leveraging automated memoization (React Compiler), keeping bundles lean, and ensuring UI responsiveness through concurrent rendering APIs.

---

## 1. Automated Memoization (React Compiler)

React 19 features the **React Compiler** (React Forget) which automates the memoization of components, props, hooks, and dependencies.
*   **The Rule**: Avoid manual `useMemo`, `useCallback`, and `React.memo` for typical code optimization. Write clean, standard JavaScript/TypeScript, and let the compiler optimize renders automatically.
*   **When to manual memoize**: Only write manual memoization if you are using a third-party hook that hasn't been compiled, or when profiling reveals specific hotspots that the compiler skipped due to dependency rules (such as mutable references).

---

## 2. Code Splitting & Dynamic Imports

Never bundle secondary routes or massive third-party packages in your initial JS bundle. Use **dynamic imports** to keep the initial load fast.

### Lazy Loading Routes
Wrap route definitions in `React.lazy()` and render inside a `<Suspense>` wrapper:
```typescript
import React, { Suspense } from 'react';
import { Route, Routes } from 'react-router-dom';

const Dashboard = React.lazy(() => import('@/routes/Dashboard'));
const Settings = React.lazy(() => import('@/routes/Settings'));

export function App() {
  return (
    <Suspense fallback={<div className="animate-pulse">Loading UI...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

---

## 3. Concurrent Features (`useTransition`)

For state updates that require expensive rendering or network calls, mark them as non-urgent transitions to keep the main input thread responsive.

*   **Example**: Switching tabs or loading search results.
*   **Best Practice**:
    ```typescript
    import { useTransition } from 'react';

    export function TabContainer() {
      const [isPending, startTransition] = useTransition();
      const [tab, setTab] = useState('home');

      const selectTab = (nextTab: string) => {
        startTransition(() => {
          setTab(nextTab);
        });
      };

      return (
        <div>
          <button onClick={() => selectTab('details')} disabled={isPending}>
            Details Tab {isPending && ' (Loading...)'}
          </button>
        </div>
      );
    }
    ```

---

## 4. Rendering Optimization Rules

1.  **Push State Down**: If state is only used in a tiny sub-tree, do not lift it up. Co-locate state inside the child to prevent the entire parent from re-rendering on every character stroke or checkbox toggle.
2.  **Avoid Inline Objects in Styles**: Do not use inline styling objects (e.g., `style={{ margin: 10 }}`) inside components that re-render frequently, as it creates new object references on every render.
3.  **Optimize Lists with Stable Keys**: Always provide a unique and stable `key` prop when rendering loops. Never use array index (`index`) as keys if the list can be filtered, re-ordered, or deleted.
4.  **Use CSS Variables for Dynamic Styles**: Instead of updating component JS states for dynamic CSS values, update CSS custom properties (variables) to bypass React's render tree for styling shifts.
