# `useAsyncDebounce`

Debounce an asynchronous callback. Useful for preventing spam API calls when a user types in an autocomplete search box.

## Signature

```typescript
function useAsyncDebounce<T, Args extends any[]>(
  asyncFunction: (...args: Args) => Promise<T>,
  delay: number
): {
  execute: (...args: Args) => Promise<T>;
  result: T | null;
  loading: boolean;
  error: Error | null;
};
```

## Core Working

1. **Debounce Logic:** It utilizes a `useRef` to store a `NodeJS.Timeout` reference. 
2. **Timer Resetting:** When `execute` is invoked, it clears the previous timeout (using `clearTimeout(ref.current)`) and sets a new timeout for the specified `delay`. This means if `execute` is called rapidly (e.g. on every keystroke), the actual `asyncFunction` won't run until the typing pauses for the length of `delay`.
3. **Promise Management:** Once the timeout completes, it runs the `asyncFunction` and manages the `loading`, `result`, and `error` states similarly to `useAsync`.

## Example Usage

```tsx
import { useAsyncDebounce } from "react-hook-lab";

function Search() {
  const { result, loading, execute } = useAsyncDebounce(
    async (query) => {
      return await api.get(`/search?q=${query}`);
    }, 
    300 // Only fires 300ms after the last keystroke
  );

  return <input onChange={(e) => execute(e.target.value)} placeholder="Search..." />;
}
```
