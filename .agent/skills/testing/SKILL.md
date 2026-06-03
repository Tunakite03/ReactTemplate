---
name: react-testing
description: React testing strategies focusing on RTL accessibility queries, MSW network mocking, and Playwright E2E.
---

# React Testing Best Practices

We focus on testing **user behavior** instead of internal implementation details. Tests should verify that the application works as intended from the end-user's perspective.

---

## 1. Unit & Integration Testing (React Testing Library)

Use **Vitest** (or Jest) paired with **React Testing Library (RTL)** for unit and component integration tests.

### A. Query Priority (Accessibility-First)
Always query the DOM the way an assistive reader or user would. This ensures your tests implicitly audit accessibility.
1.  **`getByRole`**: For interactive elements (`button`, `heading`, `checkbox`, `textbox`). Always prefer this.
    ```typescript
    // Good
    screen.getByRole('button', { name: /submit/i });
    ```
2.  **`getByLabelText`**: For form fields.
3.  **`getByPlaceholderText` / `getByText`**: For non-interactive elements or text nodes.
4.  **`getByTestId`**: Use ONLY when elements have dynamic content or cannot be reached via semantic roles.

### B. Avoid Asserting Implementation Details
*   **Do not** check if a component's internal state (e.g. `useState`) has changed.
*   **Do** assert that the text or visual elements on the screen have updated following a user interaction (e.g., clicking a button).

---

## 2. Network Mocking with Mock Service Worker (MSW)

Do not manually spy on or mock fetch/axios functions inside your test files. This creates fragile tests that break when implementation details change.

*   **Best Practice**: Use **Mock Service Worker (MSW)** to intercept network calls at the browser or process boundary.
*   **Why**: Your components perform actual HTTP requests, and MSW intercepts them, returning mock responses. This keeps test setup clean and tests highly resilient.
*   **Example handler setup**:
    ```typescript
    import { http, HttpResponse } from 'msw';
    import { setupServer } from 'msw/node';

    export const handlers = [
      http.get('/api/translate', () => {
        return HttpResponse.json({ translation: 'Hello World' });
      }),
    ];

    export const server = setupServer(...handlers);
    ```

---

## 3. Async-Safe Testing (Handling React 19 Actions)

With React 19 actions being inherently asynchronous, test interactions must wait for updates to settle.

*   **Use `userEvent`**: Always prefer `@testing-library/user-event` over `fireEvent` to simulate realistic keystrokes and click events.
*   **Wait for elements**: Use `findBy...` queries or `waitFor` for elements appearing as a result of async calls or action transitions.
    ```typescript
    import userEvent from '@testing-library/user-event';

    test('performs translator submission', async () => {
      const user = userEvent.setup();
      render(<TranslatorForm />);

      const input = screen.getByRole('textbox', { name: /source text/i });
      const submitBtn = screen.getByRole('button', { name: /translate/i });

      await user.type(input, 'Hello');
      await user.click(submitBtn);

      // Async verification
      const result = await screen.findByText('Xin chào');
      expect(result).toBeInTheDocument();
    });
    ```

---

## 4. End-to-End (E2E) Testing (Playwright)

Use **Playwright** to test full user flows that span across multiple features, routes, and services (e.g., login -> start translation stream -> verify real-time translation -> history log).
*   Run tests against a local or staging build to ensure high-fidelity verification of the production bundle.
*   Focus E2E tests strictly on critical user journeys (the "happy path" and primary error pathways).
