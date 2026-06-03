---
name: react-error-handling
description: Guidelines for robust React error handling, Error Boundaries, Action error propagation, and global error logging.
---

# React 19 Error Handling Best Practices

We implement resilient error boundaries and centralized error logging to ensure that isolated component failures do not crash the entire application viewport.

---

## 1. Declarative Error Boundaries

An **Error Boundary** is a class component that catches JavaScript errors anywhere in its child component tree, logs those errors, and displays a fallback UI instead of the crashed component tree.

*   **Rule**: Wrap key feature panels, dashboards, or widgets in individual Error Boundaries. This ensures that if the translation widget crashes, the main sidebar, navigation, and other tabs remain fully functional.
*   **Example (Standard Error Boundary Component)**:
    ```typescript
    import React, { Component, ErrorInfo, ReactNode } from 'react';

    interface Props {
      children: ReactNode;
      fallback?: ReactNode;
    }

    interface State {
      hasError: boolean;
    }

    export class ErrorBoundary extends Component<Props, State> {
      public state: State = {
        hasError: false
      };

      public static getDerivedStateFromError(_: Error): State {
        return { hasError: true };
      }

      public componentDidCatch(error: Error, errorInfo: ErrorInfo) {
        console.error('Uncaught error:', error, errorInfo);
        // Here you would log to an external service like Sentry or LogRocket
      }

      public render() {
        if (this.state.hasError) {
          return this.props.fallback || (
            <div className="p-6 bg-red-950/20 border border-red-900/50 rounded-2xl text-center">
              <h2 className="text-lg font-semibold text-red-400 mb-2">Something went wrong</h2>
              <button 
                onClick={() => this.setState({ hasError: false })}
                className="px-4 py-2 bg-red-900/60 hover:bg-red-800 text-red-200 rounded-lg text-sm transition-colors"
              >
                Try Again
              </button>
            </div>
          );
        }

        return this.props.children;
      }
    }
    ```

---

## 2. React 19 Actions & Asynchronous Errors

React 19 Actions automatically catch errors thrown during transitions or form submissions and propagate them to the nearest Error Boundary or expose them directly via `useActionState`.

*   **Async Action Propagation**:
    ```typescript
    import { useActionState } from 'react';

    async function submitTranslation(prevState: any, formData: FormData) {
      try {
        const text = formData.get('text') as string;
        const response = await fetchTranslation(text);
        return { success: true, data: response };
      } catch (err: any) {
        // Return error object to display inline or throw to propagate to ErrorBoundary
        return { success: false, error: err.message };
      }
    }

    export function TranslatorInput() {
      const [state, formAction, isPending] = useActionState(submitTranslation, null);

      return (
        <form action={formAction}>
          <input name="text" />
          <button type="submit" disabled={isPending}>Translate</button>
          {state?.error && <p className="text-red-500">{state.error}</p>}
        </form>
      );
    }
    ```

---

## 3. Centralized Global Logging (React 19)

React 19 introduces options to handle uncaught and caught errors at the Root renderer configuration level (e.g., inside `main.tsx` or framework setups).

*   **onCaughtError**: Triggers when an error boundary successfully catches a rendering error.
*   **onUncaughtError**: Triggers when an error is thrown and not caught by any boundary.
*   **main.tsx Configuration**:
    ```typescript
    import { createRoot } from 'react-dom/client';
    import { App } from './App';

    const container = document.getElementById('root');
    const root = createRoot(container!, {
      onCaughtError: (error, errorInfo) => {
        console.error('Caught by boundary:', error, errorInfo.componentStack);
        // Send to monitoring service
      },
      onUncaughtError: (error, errorInfo) => {
        console.error('Uncaught error root:', error, errorInfo.componentStack);
        // Send critical alert to monitoring service
      }
    });

    root.render(<App />);
    ```
