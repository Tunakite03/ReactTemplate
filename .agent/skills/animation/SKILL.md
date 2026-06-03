---
name: react-animation
description: Animation best practices in React focusing on Framer Motion, GSAP useGSAP, and performance.
---

# React Animation Best Practices

Animations should enhance user experiences, guide the user's attention, and feel premium without adding cognitive overhead or reducing rendering performance.

---

## 1. UI Animations: Motion (Framer Motion)

Use **Motion** (formerly Framer Motion) for standard React UI animations, layout morphing, modal entry/exit, page transitions, and micro-interactions.

### Best Practices

- **Animate Presence**: Use `<AnimatePresence>` to animate components when they are unmounted from the DOM.
- **Layout Animations**: Use the `layout` prop to automatically animate shifts in position or layout size smoothly.
- **Avoid Complex JS calculations**: Let CSS handles coordinates when possible.
- **Example (Modal Transition)**:

  ```typescript
  import { motion, AnimatePresence } from 'motion/react';

  interface ModalProps {
    isOpen: boolean;
    onClose: () => void;
    children: React.ReactNode;
  }

  export function Modal({ isOpen, onClose, children }: ModalProps) {
    return (
      <AnimatePresence>
        {isOpen && (
          <motion.div
            className="fixed inset-0 bg-black/50 backdrop-blur-md flex items-center justify-center"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            onClick={onClose}
          >
            <motion.div
              className="bg-zinc-900 border border-zinc-800 p-6 rounded-2xl max-w-md w-full shadow-2xl"
              initial={{ scale: 0.95, y: 20 }}
              animate={{ scale: 1, y: 0 }}
              exit={{ scale: 0.95, y: 20 }}
              onClick={(e) => e.stopPropagation()}
            >
              {children}
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>
    );
  }
  ```

---

## 2. Advanced / Scroll Animations: GSAP

Use **GSAP** (GreenSock) for high-performance timeline sequencing, SVG path morphing, Canvas animations, or scroll-driven layouts (`ScrollTrigger`).

### A. Always Use `useGSAP()`

Never configure raw `useEffect` with GSAP. Always use the official `@gsap/react` wrapper and its `useGSAP()` hook to handle component lifecycle and memory cleanup automatically.

- **Rule**: `useGSAP()` handles cleanup internally. If you create timelines, they will be killed/reverted automatically upon component unmount, avoiding memory leaks.
- **Scoping**: Always provide a container ref as the `scope` to prevent GSAP from querying elements globally across the page.
- **Example**:

  ```typescript
  import { useRef } from 'react';
  import gsap from 'gsap';
  import { useGSAP } from '@gsap/react';

  export function GSAPAnimation() {
    const containerRef = useRef<HTMLDivElement>(null);

    useGSAP(() => {
      // Scoped target query
      gsap.to('.animated-box', {
        x: 200,
        rotation: 360,
        duration: 1.5,
        ease: 'power2.out',
      });
    }, { scope: containerRef }); // Clean setup

    return (
      <div ref={containerRef}>
        <div className="animated-box w-20 h-20 bg-emerald-500 rounded-xl" />
      </div>
    );
  }
  ```

---

## 3. Critical Performance Rules

- **Avoid Reflow**: Only animate properties that can be offloaded to the GPU.
  - **Yes**: `transform` (`x`, `y`, `scale`, `rotate`), `opacity`, `filter`.
  - **No**: `top`, `left`, `width`, `height`, `margin`, `padding` (these force the browser to recalculate layouts, creating "jank").
- **Hardware Acceleration**: Hint to the browser that an element will animate by styling it with `will-change: transform, opacity;` if it performs highly demanding work.

---

## 4. Accessibility (Reduced Motion)

Always respect users who have enabled "prefers-reduced-motion" settings in their operating system.

- **Framer Motion**: Use the built-in `useReducedMotion` hook.
- **CSS / GSAP**: Read the media query client-side to disable or swap transitions for static states:
  ```typescript
  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  ```
