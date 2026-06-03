---
name: react-state-management
description: Guidelines for layered React state management, using TanStack Query, Zustand, and React Hook Form.
---

# React State Management Best Practices

We implement a **Layered State Model** to ensure that data is stored in the correct layer of the application. This reduces re-renders, simplifies logic, and prevents state synchronization bugs.

---

## 1. Server State: TanStack Query (React Query)

Do not fetch data inside `useEffect` and copy it into global state (e.g. Redux/Zustand) or local `useState`. 

*   **The Rule**: Treat server data as a temporary cache. Use **TanStack Query** (or SWR) to manage loading, caching, polling, and mutations.
*   **Best Practice**: Create custom hooks for all queries to separate data retrieval from component render logic.
    ```typescript
    import { useQuery } from '@tanstack/react-query';
    import { getTranslationHistory } from '../api/translator-api';

    export function useTranslationHistory() {
      return useQuery({
        queryKey: ['translation-history'],
        queryFn: getTranslationHistory,
        staleTime: 5 * 60 * 1000, // Cache valid for 5 mins
      });
    }
    ```

---

## 2. Global UI State: Zustand

For low-frequency, application-wide UI state (e.g., app theme, active user settings, sidebar open/close), use **Zustand**.

### Best Practices
*   **Use Selectors**: Always use state selectors when reading values. This prevents the component from re-rendering when unrelated store values change.
*   **Keep Stores Small & Single-Purpose**: Instead of one massive store for the entire app, create modular, feature-oriented stores.
*   **Example**:
    ```typescript
    import { create } from 'zustand';

    interface ThemeStore {
      theme: 'dark' | 'light';
      toggleTheme: () => void;
    }

    export const useThemeStore = create<ThemeStore>((set) => ({
      theme: 'dark',
      toggleTheme: () => set((state) => ({ theme: state.theme === 'dark' ? 'light' : 'dark' })),
    }));

    // Consuming inside a component
    export function ThemeToggle() {
      // Selecting only the theme and toggle function
      const theme = useThemeStore((state) => state.theme);
      const toggleTheme = useThemeStore((state) => state.toggleTheme);

      return <button onClick={toggleTheme}>Theme: {theme}</button>;
    }
    ```

---

## 3. Form State: React Hook Form & Zod

Do not use raw `useState` for complex forms or validate inputs manually.

*   **The Rule**: Use **React Hook Form** to keep inputs uncontrolled. This ensures that typing a character does not cause the entire form component tree to re-render.
*   **Validation**: Pair it with **Zod** to compile strict client-side validation rules.
*   **Example**:
    ```typescript
    import { useForm } from 'react-hook-form';
    import { zodResolver } from '@hookform/resolvers/zod';
    import * as z from 'zod';

    const schema = z.object({
      sourceText: z.string().min(1, 'Source text is required').max(500, 'Max 500 characters'),
      targetLanguage: z.string().min(2, 'Select a valid language'),
    });

    type FormValues = z.infer<typeof schema>;

    export function TranslatorForm() {
      const { register, handleSubmit, formState: { errors } } = useForm<FormValues>({
        resolver: zodResolver(schema),
      });

      const onSubmit = (data: FormValues) => {
        console.log(data);
      };

      return (
        <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
          <textarea {...register('sourceText')} className="border p-2 w-full" />
          {errors.sourceText && <span className="text-red-500">{errors.sourceText.message}</span>}
          
          <button type="submit">Translate</button>
        </form>
      );
    }
    ```

---

## 4. URL State

If a UI state affects what page view, filters, search terms, or tabs are active, store it in the **URL Search Params** (Query Parameters).
*   **Why**: This makes the page's state shareable (a user can copy the URL and send it to someone else), and integrates with the browser’s forward/back navigation naturally.
