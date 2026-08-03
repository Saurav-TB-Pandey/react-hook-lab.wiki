# `deepEqual` (Standalone Utility)

A highly-optimized, secure deep equality utility that compares primitives, nested objects, arrays, Maps, Sets, Dates, and TypedArrays by value instead of strict reference equality (`===`). It handles circular references safely without crashing.

*Note: This is a standalone JavaScript utility imported from the `/utils` path, meaning it is completely decoupled from React and safe to use in backend Node.js code.*

## Signature

```typescript
function deepEqual(a: any, b: any): boolean;
```

## Core Working

1. **Strict Equality:** It first attempts a strict `a === b`. If true, it returns `true` immediately (fast path).
2. **Type Checking:** It ensures both `a` and `b` are of the exact same type (`typeof a === typeof b` and `a.constructor === b.constructor`). If they differ, they are not equal.
3. **Circular Reference Protection:** It maintains a `WeakMap` of visited objects to detect cycles and prevent `RangeError: Maximum call stack size exceeded`.
4. **Value Traversal:**
   - **Objects:** Uses `Object.keys()` to verify both objects have the exact same number of keys, then recursively calls `deepEqual` on the values of each key.
   - **Arrays:** Checks length, then iterates and recursively checks each index.
   - **Maps/Sets:** Converts to arrays/entries and compares.
   - **Dates:** Compares their `.getTime()` numeric values.

## Example Usage

```typescript
import { deepEqual } from "react-hook-lab/utils";

const obj1 = { name: "Alice", nested: { a: 1 } };
const obj2 = { name: "Alice", nested: { a: 1 } };

console.log(obj1 === obj2); // false
console.log(deepEqual(obj1, obj2)); // true

const map1 = new Map([["key", "value"]]);
const map2 = new Map([["key", "value"]]);

console.log(deepEqual(map1, map2)); // true
```
