# `usePrevious`

Access the value of a state or prop as it was in the *previous* render cycle.

## Signature

```typescript
function usePrevious<T>(value: T): T | undefined;
```

## Core Working

This hook is a classic React pattern leveraging `useRef` and `useEffect`.
1. It maintains a `useRef` that holds a generic value.
2. During the render phase, it immediately returns the *current* contents of the `useRef` (which is the value from the previous render).
3. After the render phase completes and paints the screen, a `useEffect` triggers and updates the `useRef` to hold the *new* incoming value.
4. On the next render, step 2 repeats, effectively meaning the hook always lags behind the current state by exactly one render cycle.

## Example Usage

```tsx
import { useState } from "react";
import { usePrevious } from "react-hook-lab";

function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);
  
  return (
    <div>
      <p>Now: {count}</p>
      <p>Before: {prevCount}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```
