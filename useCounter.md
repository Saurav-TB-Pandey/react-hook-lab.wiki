# `useCounter`

Manage numeric state safely with built-in `min` and `max` constraints, along with helpers to increment, decrement, reset, and set specific values.

## Signature

```typescript
interface CounterOptions {
  min?: number;
  max?: number;
}

function useCounter(
  initialValue: number, 
  options?: CounterOptions
): {
  count: number;
  increment: (amount?: number) => void;
  decrement: (amount?: number) => void;
  set: (value: number) => void;
  reset: () => void;
};
```

## Core Working

1. **State:** Stores a numeric value using `useState`.
2. **Clamping:** All update methods (`increment`, `decrement`, and `set`) pass their resulting values through a clamping function. If you set `min: 0`, and attempt to decrement `-5`, the internal logic will run `Math.max(0, -5)` ensuring it never drops below the bounds.
3. **Actions:** Provides `useCallback` memoized helpers to modify the state cleanly (e.g. `increment` by default adds 1, or a specific passed amount). The `reset` function sets the value back to the `initialValue` provided on mount.

## Example Usage

```tsx
import { useCounter } from "react-hook-lab";

function Cart() {
  // Starts at 1, cannot drop below 1, cannot exceed 10
  const { count, increment, decrement, reset, set } = useCounter(1, { min: 1, max: 10 });
  
  return (
    <div>
      <button onClick={() => decrement()}>-</button>
      <span>{count} Items</span>
      <button onClick={() => increment()}>+</button>
      
      <button onClick={reset}>Empty Cart (Reset to 1)</button>
    </div>
  );
}
```
