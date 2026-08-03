# `useDeepMemo`

Like React's native `useMemo`, but it compares the dependencies array using **deep value equality** instead of strict reference equality (`===`).

## Signature

```typescript
function useDeepMemo<T>(
  factory: () => T,
  dependencies: any[]
): T;
```

## Core Working

1. **State Retention**: The hook uses a `useRef` to store two things across renders: the `lastResult` (the value returned by your factory function) and the `lastDependencies` (the dependency array from the previous render).
2. **Deep Comparison**: On a re-render, it takes the new `dependencies` array and runs a deep equality check (iterating through objects and arrays to compare values, rather than memory addresses) against the `lastDependencies` stored in the ref.
3. **Execution**: If the dependencies are deeply equal, it skips running the expensive `factory` function and immediately returns `lastResult`. If they are different, it runs the factory, updates the ref with the new result and new dependencies, and returns the new result.

## Example Usage

```tsx
import { useDeepMemo } from "react-hook-lab";

function DataProcessor({ filterOptions }) {
  // Even if filterOptions is a new object reference every render (e.g. {} passed inline),
  // processedData will ONLY be recomputed if the actual contents of the filter change!
  const processedData = useDeepMemo(() => {
    return expensiveProcessing(filterOptions);
  }, [filterOptions]);

  return <div>{processedData.length} results</div>;
}
```
