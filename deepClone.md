# `deepClone` (Standalone Utility)

A highly-optimized, secure deep cloning utility that works for all data types (including nested objects, arrays, Maps, Sets, Dates, and TypedArrays) while flawlessly handling circular references. 

*Note: This is a standalone JavaScript utility imported from the `/utils` path, meaning it is completely decoupled from React and safe to use in backend Node.js code.*

## Signature

```typescript
function deepClone<T>(value: T): T;
```

## Core Working

1. **Type Checking:** It first checks if the value is a primitive (string, number, boolean, null, undefined). If so, it returns it immediately (as primitives are passed by value).
2. **Circular Reference Map:** It initializes a `WeakMap` (or passes an internal one recursively) to track all objects it has already visited. If it encounters an object that already exists in the `WeakMap`, it returns the cloned reference, preventing infinite loops.
3. **Type Specific Cloning:**
   - **Dates/Regex:** Instantiates a new `Date` or `RegExp` with the existing value.
   - **Maps/Sets:** Iterates over the entries and recursively calls `deepClone` on the keys and values.
   - **Arrays/Objects:** Creates a new empty Array/Object and recursively maps over the properties, assigning the deep cloned children to the new parent.

## Example Usage

```typescript
import { deepClone } from "react-hook-lab/utils";

const original = {
  user: { name: "Alice" },
  date: new Date(),
  config: new Map([["theme", "dark"]])
};

// Even handles complex circular references!
original.self = original; 

const cloned = deepClone(original);

console.log(cloned !== original); // true
console.log(cloned.user !== original.user); // true
console.log(cloned.self === cloned); // true (reference structure preserved)
```
