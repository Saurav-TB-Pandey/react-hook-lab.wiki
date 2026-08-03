# `useDebounce`

Debounce a fast-changing state value. The debounced value will only reflect the latest value after the specified delay has passed without any new updates.

## Signature

```typescript
function useDebounce<T>(value: T, delay: number): T;
```

## Core Working

1. **Internal State:** The hook maintains its own internal `useState` containing the debounced value (initially set to the incoming `value`).
2. **Effect Timer:** It runs a `useEffect` that depends on `value` and `delay`. 
3. **Delay:** Inside the effect, it sets a `setTimeout` for `delay` milliseconds. When the timeout completes, it updates the internal state to match the new `value`.
4. **Cleanup:** If the `value` changes again *before* the timeout completes, the `useEffect` cleanup function runs, clearing the timeout (`clearTimeout`). This prevents the state from updating until the value stabilizes.

## Example Usage

```tsx
import { useState } from "react";
import { useDebounce } from "react-hook-lab";

function Input() {
  const [term, setTerm] = useState("");
  const debouncedTerm = useDebounce(term, 500);

  // 'debouncedTerm' only updates 500ms after the user stops typing
  return (
    <div>
      <input onChange={(e) => setTerm(e.target.value)} />
      <p>Actual: {term}</p>
      <p>Debounced: {debouncedTerm}</p>
    </div>
  );
}
```
