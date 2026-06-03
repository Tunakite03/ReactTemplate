---
name: react-security
description: Security guidelines for React, handling XSS prevention, token storage, and secure inputs.
---

# React Security Best Practices

Security must be treated as a core architectural layer of client-side React applications. Following these rules prevents common injection, authentication, and CSRF vulnerabilities.

---

## 1. XSS (Cross-Site Scripting) Prevention

By default, React auto-escapes string variables rendered in JSX. However, certain patterns can bypass this protection.

### A. Avoid `dangerouslySetInnerHTML`
*   **The Rule**: Do not use `dangerouslySetInnerHTML` unless absolutely necessary (e.g., rendering rich text from a trusted editor).
*   **Sanitization**: If you must use it, always sanitize the content first using a proven sanitizer like **`dompurify`**.
    ```typescript
    import DOMPurify from 'dompurify';

    interface SafeHTMLProps {
      rawContent: string;
    }

    export function SafeHTML({ rawContent }: SafeHTMLProps) {
      const sanitized = DOMPurify.sanitize(rawContent);
      return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
    }
    ```

### B. Avoid Dynamic Execution
*   Never use `eval()`, `new Function()`, or pass dynamic user-input strings directly to `setTimeout()` or `setInterval()`.

---

## 2. Secure Token Storage & Authentication

Storing sensitive session identifiers or JWTs on the client side is a primary target for attackers.

*   **localStorage / sessionStorage**: **Never store sensitive session JWTs or OAuth tokens in local/session storage**. LocalStorage is accessible by any script running on the page, leaving it wide open to XSS theft.
*   **Best Practice**: Store tokens in **`httpOnly` secure cookies** managed by the server. This makes the cookie inaccessible to client-side JavaScript, entirely mitigating token theft via XSS.
*   **Memory Store fallback**: If cookies are not viable due to cross-domain setups, store tokens strictly in local component memory (e.g., React Context state) and use a silent refresh mechanism in the background to renew the session via an HttpOnly cookie endpoint.

---

## 3. Safe External Link Navigation

When opening links in a new window or tab, you must prevent reverse tabnabbing attacks.

*   **Rule**: When using `target="_blank"`, always add `rel="noopener noreferrer"`.
*   **Example**:
    ```tsx
    // Good
    <a href="https://example.com" target="_blank" rel="noopener noreferrer">
      External Source
    </a>
    ```
*   **Why**: Without `rel="noopener noreferrer"`, the new page has access to the original window object via `window.opener`, allowing the malicious external site to redirect the user's original tab to a phishing clone.

---

## 4. Input Validation & Form Security

*   **Input Sanitization**: Treat all user inputs as untrusted. Sanitization should happen at the database ingestion/server level, but client-side visual validation (using libraries like `zod` alongside `react-hook-form`) helps ensure clean data structures.
*   **Dynamic URIs**: When routing users dynamically using user-provided links (e.g., in a portfolio link component), validate that the URL protocol is safe (`http:` or `https:`) to avoid execution of `javascript:` protocol payloads.
    ```typescript
    export function isValidHref(url: string): boolean {
      try {
        const parsed = new URL(url);
        return ['http:', 'https:'].includes(parsed.protocol);
      } catch {
        return false;
      }
    }
    ```
