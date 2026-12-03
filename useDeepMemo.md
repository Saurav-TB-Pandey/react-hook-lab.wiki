# `useDeepMemo`

Memoizes a render-time calculation using `deepEqual` to compare dependency arrays. The factory runs during render, including SSR. Dependencies are retained by reference rather than cloned, so in-place mutation can go undetected. Comparison inherits `deepEqual`'s limitations, including native equality for Map keys/Set members and asymmetric results for some mixed object types.

## Usage Examples

### Basic
Preventing an expensive calculation from running when an object dependency is recreated but unchanged.

```tsx
import { useDeepMemo } from "react-hook-lab";

function DataProcessor({ filters }: { filters: { status: string; sort: string } }) {
  // If the parent passes a new object literal like {{ status: 'active', sort: 'asc' }} 
  // on every render, standard useMemo would fail and recalculate every time.
  // useDeepMemo correctly identifies that the data inside is structurally identical!
  const processedData = useDeepMemo(() => {
    console.log("Expensive processing running...");
    return processHeavyData(filters);
  }, [filters]);

  return <div>{processedData.length} items found</div>;
}
```

### Common
Memoizing API configurations or fetching logic where query parameters are often assembled as inline array/object literals.

```tsx
import { useDeepMemo, useResource } from "react-hook-lab";

function UserList({ userIds }: { userIds: string[] }) {
  // userIds might be a brand new array reference on every render `['1', '2']`.
  // useDeepMemo prevents the search query from being endlessly regenerated.
  const queryConfig = useDeepMemo(() => ({
    url: "/api/users",
    method: "POST",
    body: JSON.stringify({ ids: userIds })
  }), [userIds]);

  const { data } = useResource("users", () => fetch(queryConfig.url, queryConfig).then(r => r.json()));

  return <div>Loaded Users</div>;
}
```

## API Reference

### Parameters

- `factory`
  - Type: `() => T`
  - Description: The function that computes and returns the value you want to memoize.
- `deps`
  - Type: `DependencyList`
  - Description: An array of dependencies that the `factory` function relies on.

### Return Type

Returns `T`, the computed value returned by the `factory` function.

## Core Working

Under the hood, `useDeepMemo` relies on a highly optimized, custom [`deepEqual`](deepEqual) function.
It stores the previous dependencies in a `useRef`. On every render, instead of letting React do its standard shallow comparison, the hook runs `deepEqual(prevDeps, newDeps)`. 
If the structural data inside the dependencies is identical (even if the memory references are completely different), it skips the `factory` function and returns the cached value.
