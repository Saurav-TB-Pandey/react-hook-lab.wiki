# 🐛 Debugging Hooks & Utilities

## Debugging Hooks

### `useRenderReason` 🔬 *(Advanced)*
Stop guessing why your React component is lagging or looping. Drop this hook into any component to instantly log exactly what prop, state, or **Context** changed, or if a parent triggered a "wasted render".

*Note: This hook is completely zero-overhead in production! It automatically disables itself when `process.env.NODE_ENV === 'production'` to ensure your app remains lightning fast.*

```tsx
import { useRenderReason } from "react-hook-lab";

function HeavyChart({ data, options, onPointClick }) {
  // Pass a label and an object containing the props you want to track
  useRenderReason("HeavyChart", { data, options, onPointClick });

  return <CanvasChart data={data} />;
}
```

**Console Output Examples:**
- 🟢 `[useRenderReason] HeavyChart — render #2 (14ms since last)`
- 🔴 `data: object reference changed, value unchanged. → Same content, new reference. Consider useMemo.`
- 🔵 `Context(ThemeContext): object reference changed, value unchanged. → Same content, new reference.`
- 🟡 `No tracked props/state changed — likely a wasted render triggered by a parent. Consider React.memo.`
- 🚨 `WARNING: Rendered more than expected in a short window — possible re-render loop or missing memoization.`

---

## 🛠️ Standalone Utilities

`react-hook-lab` includes robust JavaScript utilities that are completely decoupled from React and can be used in standard JavaScript/Node.js environments, making them perfect for your backend or pure logic files.

*Note: Utilities are imported from the `/utils` path to keep the main bundle extremely lightweight.*

### `deepClone`
A highly-optimized, secure deep cloning utility that works for all data types (including nested objects, arrays, Maps, Sets, Dates, and TypedArrays) while flawlessly handling circular references. 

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

### `deepEqual`
A highly-optimized, secure deep equality utility that compares primitives, nested objects, arrays, Maps, Sets, Dates, and TypedArrays by value instead of strict reference equality. It handles circular references safely without crashing.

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
