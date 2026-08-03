# `useResizeObserver`

Access the raw `ResizeObserverEntry` for a DOM element to track advanced sizing metrics. If you just need the `width` and `height`, consider using `useElementSize` instead.

## Signature

```typescript
function useResizeObserver<T extends Element = Element>(): {
  ref: React.RefObject<T>;
  entry: ResizeObserverEntry | null;
};
```

## Core Working

1. **Observation:** Uses the native browser `ResizeObserver` API to monitor the element attached to the `ref`.
2. **State Updates:** When the element's size changes, the observer's callback receives a `ResizeObserverEntry` object. The hook stores this raw object in React state.
3. **Advanced Metrics:** This gives you access to advanced browser layout metrics including `contentRect`, `borderBoxSize`, and `contentBoxSize`, allowing you to calculate padding and border widths dynamically in JS.
4. **SSR Protection:** Instantiation is heavily guarded to prevent `window is not defined` errors during server-side rendering.

## Example Usage

```tsx
import { useResizeObserver } from "react-hook-lab";

function AdvancedBox() {
  const { ref, entry } = useResizeObserver<HTMLDivElement>();
  
  return (
    <div ref={ref}>
      <p>Content Width: {entry?.contentRect.width}</p>
      <p>Border Box Width: {entry?.borderBoxSize[0]?.inlineSize}</p>
    </div>
  );
}
```
