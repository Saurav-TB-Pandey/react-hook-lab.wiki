# `useRenderReason`

Stop guessing why your React component is lagging or looping. Drop this hook into any component to instantly log exactly what prop, state, or Context changed, or if a parent triggered a "wasted render".

*Note: This hook is completely zero-overhead in production! It automatically disables itself when `process.env.NODE_ENV === 'production'` to ensure your app remains lightning fast.*

## Signature

```typescript
function useRenderReason(
  label: string,
  dependencies: Record<string, any>
): void;
```

## Core Working

1. **Production Guard:** On mount, it checks `process.env.NODE_ENV`. If it equals `'production'`, the hook returns immediately doing absolutely nothing.
2. **Reference Tracking:** It uses a `useRef` to store the previous values of all keys provided in the `dependencies` object.
3. **Render Analysis:** On every render, it loops over the keys in the new `dependencies` object and compares them to the old references.
4. **Deep Diagnostics:** 
   - If `oldValue !== newValue`, it checks if the value is an object or function.
   - If it's an object, it runs a deep equality check. If `oldValue !== newValue` but `deepEqual(oldValue, newValue)` is true, it logs a warning that you are creating a new object literal with the same content (a very common cause of re-render loops), advising you to use `useMemo`.
   - If nothing changed but a render occurred, it logs a "wasted render" warning, advising you to wrap the component in `React.memo`.

## Example Usage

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
- 🟡 `No tracked props/state changed — likely a wasted render triggered by a parent. Consider React.memo.`
