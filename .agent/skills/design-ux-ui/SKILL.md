---
name: react-design-ux-ui
description: UI/UX guidelines for high-quality web applications using Tailwind CSS v4, dark mode, and glassmorphism.
---

# UI/UX & Styling Best Practices

We build visual experiences that are highly responsive, modern, accessible, and premium. Design systems must avoid default colors, layouts, or fonts.

---

## 1. Design System & Typography

*   **Harmony of Typography**: Never use browser default fonts. Use modern font families loaded via `@fontsource-variable` (e.g., **Inter** or **Outfit**). Define clear size and weight scale hierarchies (`tracking-tight`, `font-semibold`, etc.).
*   **Colors**: Avoid saturated primary colors (pure red, green, blue). Use tailored Tailwind CSS v4 palettes with a strong emphasis on modern neutrals (slates, zincs) and HSL-based accents (e.g., emerald, indigo, violet).

---

## 2. Premium Design Accents

### A. Glassmorphism
For cards, sidebars, and modals, use semi-transparent background cards with border overlays and background blurs to create depth.
```html
<div class="bg-white/10 dark:bg-zinc-950/40 backdrop-blur-md border border-white/20 dark:border-zinc-800/80 rounded-2xl shadow-xl">
  <!-- Content -->
</div>
```

### B. Dark Mode Support
Support dark mode natively. In Tailwind CSS v4, dark styles are prefixed with `dark:` classes or managed via a dark color theme variable. Ensure color contrasts satisfy WCAG AA standards in both modes.

### C. Subtle Shadows & Borders
*   Use double-bordering for premium panels (a very light inner border inside a shadow container).
*   Prefer `shadow-2xl` or customized low-intensity shadows (`shadow-black/5`) rather than hard black shadows.

---

## 3. Dynamic Micro-Animations

Interactive elements should feel "alive" by providing responsive hover and active click feedback.

*   **Hover Scaling**: Scale elements slightly when hovered.
*   **Translate Shifts**: Shift buttons or cards slightly up (`hover:-translate-y-0.5`).
*   **Example (Interactive Card)**:
    ```tsx
    export function InteractiveCard({ children }: { children: React.ReactNode }) {
      return (
        <div className="p-6 bg-zinc-900 border border-zinc-800 rounded-2xl transition-all duration-300 ease-out hover:-translate-y-1 hover:border-zinc-700 hover:shadow-lg hover:shadow-indigo-500/5 active:scale-[0.98]">
          {children}
        </div>
      );
    }
    ```

---

## 4. Responsive Layout Rules

Always code with a **mobile-first** development workflow.
*   Use grid or flexbox with responsive modifiers (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`).
*   **Touch Targets**: Keep buttons and interactive targets at a minimum height of `44px` (or `h-11` in Tailwind) on mobile viewports to accommodate touch inputs.
*   **Focus Rings**: Ensure clear keyboard accessibility. All interactive buttons/links must have visible focus rings (`focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-indigo-500`).
