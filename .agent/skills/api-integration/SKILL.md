---
name: react-api-integration
description: API integration guidelines in React, covering Axios config, AbortController, and clean hook abstractions.
---

# React API Integration Best Practices

We centralize HTTP request logic, maintain strict type-safety, and isolate network execution layers from our component views.

---

## 1. Centralized API Client

Do not write raw `fetch` calls directly inside component files. Always configure a centralized API client instance (using **Axios** or **Fetch**) that controls headers, timeouts, and authorization headers in a single place.

*   **Instance Setup**: Define client configurations in `src/lib/api-client.ts`.
*   **Example (Axios configuration with auth injection)**:
    ```typescript
    import axios from 'axios';

    export const apiClient = axios.create({
      baseURL: import.meta.env.VITE_API_URL || '/api',
      timeout: 10000,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    // Request Interceptor to dynamically inject access token
    apiClient.interceptors.request.use((config) => {
      const token = localStorage.getItem('access_token'); // Or memory fallback
      if (token && config.headers) {
        config.headers.Authorization = `Bearer ${token}`;
      }
      return config;
    });
    ```

---

## 2. API Layer Isolation

Organize API calls inside the feature boundary: `src/features/<feature-name>/api/`.
*   Each API file should exports clean, async TypeScript functions.
*   **No React Hooks** inside API functions: Keep them pure JavaScript/TypeScript so they can be tested and reused easily inside hooks, servers, or CLI environments.

### Example (`src/features/translator/api/translate-text.ts`):
```typescript
import { apiClient } from '@/lib/api-client';

export interface TranslateRequest {
  text: string;
  sourceLang: string;
  targetLang: string;
}

export interface TranslateResponse {
  translatedText: string;
  detectedLanguage: string;
  confidenceScore: number;
}

export async function translateText(payload: TranslateRequest): Promise<TranslateResponse> {
  const { data } = await apiClient.post<TranslateResponse>('/translate', payload);
  return data;
}
```

---

## 3. Handling Race Conditions (AbortController)

Rapid successive user inputs (like live typing translations or dynamic search autocompletion) can trigger network requests that complete out of order, leading to visual bugs.

*   **The Rule**: Cancel active, pending HTTP requests when the inputs change.
*   **TanStack Query implementation**: It supports automatic query cancellation using `signal` objects passed into the query function.
*   **Example**:
    ```typescript
    import { useQuery } from '@tanstack/react-query';
    import { apiClient } from '@/lib/api-client';

    export function useLiveTranslation(text: string) {
      return useQuery({
        queryKey: ['translate', text],
        queryFn: async ({ signal }) => {
          // Pass the Abort Signal to Axios config
          const { data } = await apiClient.post('/translate', { text }, { signal });
          return data;
        },
        enabled: text.length > 2, // Only run when minimum characters met
      });
    }
    ```

---

## 4. API Error Normalization

Ensure API client interceptors catch network or server errors and format them into a unified structure, preventing components from receiving inconsistent error formats.

*   **Interceptor example**:
    ```typescript
    apiClient.interceptors.response.use(
      (response) => response,
      (error) => {
        const message = error.response?.data?.message || 'An unexpected error occurred';
        // Normalize the error format
        return Promise.reject(new Error(message));
      }
    );
    ```
