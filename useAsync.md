# `useAsync`

Manage complex asynchronous data fetching with a clean state object. This hook handles loading states, error catching, and data storage automatically.

## Signature

```typescript
function useAsync<T, E = Error>(
  asyncFunction: () => Promise<T>,
  dependencies: any[] = []
): {
  execute: () => Promise<void>;
  data: T | null;
  loading: boolean;
  error: E | null;
};
```

## Core Working

1. **State Hooks:** It initializes three `useState` variables to track `data`, `loading`, and `error`.
2. **Execution Wrapper:** It wraps the provided `asyncFunction` in a `useCallback` (re-calculated when `dependencies` change). 
3. **Promise Handling:** When `execute` is called, it immediately sets `loading` to `true` and clears any previous `error`. It then awaits the `asyncFunction`. 
   - If it resolves, it updates `data` with the result and sets `loading` to `false`. 
   - If it rejects, it catches the error, updates `error`, and sets `loading` to `false`.

## Example Usage

```tsx
import { useAsync } from "react-hook-lab";

function UserProfile({ userId }) {
  const { execute, data, loading, error } = useAsync(
    () => fetch(`/api/users/${userId}`).then((res) => res.json()),
    [userId]
  );

  if (!data && !loading && !error) return <button onClick={execute}>Fetch User</button>;
  if (loading) return <div>Loading spinner...</div>;
  if (error) return <div>Error: {error.message}</div>;
  return <div>Welcome, {data?.name}</div>;
}
```
