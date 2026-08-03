# `useDeepClone`

A powerful hook that clones data deeply while guaranteeing a **stable memory reference** across renders if the input structure hasn't changed. This completely fixes broken memoization caused by inline object literals.

## Signature

```typescript
function useDeepClone<T>(value: T): T;
```

## Core Working

1. **Deep Cloning**: Under the hood, it uses an advanced recursive cloning algorithm (or `structuredClone` when applicable) that supports all data types: primitives, Objects, Arrays, Maps, Sets, Dates, TypedArrays, and even handles Circular References natively.
2. **Reference Stability**: The hook stores the *previously cloned value* inside a React `useRef`. 
3. **Deep Equality Check**: On every render, it deeply compares the new incoming `value` against the original value from the previous render using a custom `deepEqual` function.
4. If the values are deeply equal (e.g. ` { a: 1 }` vs `{ a: 1 }`), it intercepts the new object and returns the cached reference from the `useRef`. If they are different, it clones the new object, updates the ref, and returns the new clone.

## Example Usage

```tsx
import { useDeepClone } from "react-hook-lab";
import { useEffect } from "react";

function HeavyComponent({ complexConfig }) {
  // complexConfig might be a brand new object reference every render.
  // safeConfig guarantees the same memory reference if contents are equal!
  const safeConfig = useDeepClone(complexConfig);

  useEffect(() => {
    // This effect is perfectly stable and won't infinite loop.
    console.log("Config actually changed!", safeConfig);
  }, [safeConfig]);

  return <div>...</div>;
}
```
