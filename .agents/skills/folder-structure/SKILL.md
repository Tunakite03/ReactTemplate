---
name: react-folder-structure
description: Guide for scalable React folder structure, feature-based architecture, and file co-location.
---

# Feature-Based React Folder Structure

For scalable, clean, and maintainable React applications, do not group files by their "technical type" (e.g., all components in one folder, all hooks in another). Instead, adopt a **Feature-Based Architecture**.

---

## 1. Directory Blueprint

A standard project structure should be organized as follows:

```text
src/
├── assets/             # Global static files (images, SVGs, global fonts)
├── components/         # Shared UI components (atomic, context-agnostic, e.g. Button, Input)
├── context/            # Shared, low-frequency global React contexts (e.g., Theme, Auth)
├── features/           # Domain-specific modules (auth, dashboard, translator, settings)
│   └── translator/     # Example feature
│       ├── api/        # Feature-specific API integration / hooks
│       ├── components/ # Components used exclusively inside this feature
│       ├── hooks/      # Hooks specific to the feature's logic
│       ├── types/      # TypeScript declarations specific to this feature
│       └── index.ts    # Public API entry point for the feature
├── hooks/              # Global, reusable custom hooks (e.g., useLocalStorage, useWindowSize)
├── lib/                # Configurations and initializations (e.g., queryClient, axiosInstance)
├── routes/             # Route configurations and page-level layout wrappers
├── types/              # Global, shared TypeScript types and interfaces
├── index.css           # Tailwind CSS imports & base styles
├── main.tsx            # App entry point
└── vite-env.d.ts       # Vite-specific TS declarations
```

---

## 2. Core Best Practices

### A. Co-locate Related Code
Keep tests, styles, utilities, and storybook files directly adjacent to the component they belong to.
*   **Avoid**: Keeping tests in a root `__tests__` folder and CSS in a root `styles` folder.
*   **Prefer**:
    ```text
    src/components/ui/Button/
    ├── Button.tsx
    ├── Button.test.tsx
    ├── Button.stories.tsx
    └── index.ts
    ```

### B. Use Barrel Exports (`index.ts`)
Each feature and major component folder should have an `index.ts` file acting as a public API boundary.
*   This hides internal implementations (e.g., private utility functions or secondary helper components).
*   Allows clean import paths:
    ```typescript
    // Good
    import { RealtimeTranslator } from '@/features/translator';

    // Avoid (reaching inside the feature boundary)
    import { RealtimeTranslator } from '@/features/translator/components/RealtimeTranslator';
    ```

### C. Leverage Path Mapping (`@/*`)
Configure `tsconfig.json` and Vite to support absolute paths targeting `src/`. This prevents nested relative path import hell (`../../../components`).
*   Example import:
    ```typescript
    import { useAuth } from '@/context/auth-context';
    import { Button } from '@/components/ui/Button';
    ```

### D. Rules for Components vs. Features
*   **Global Components** (`src/components`): Should be pure, highly generic, styling-focused, and context-free (e.g., standard buttons, modals, dropdowns, form controls).
*   **Feature Components** (`src/features/.../components`): Can tie into state, contexts, API calls, and business logic specific to that application feature.
