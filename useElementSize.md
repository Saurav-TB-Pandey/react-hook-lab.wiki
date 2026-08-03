# `useElementSize`

Continuously track the width and height of a specific DOM element in real-time.

## Signature

```typescript
function useElementSize<T extends HTMLElement = HTMLDivElement>(): {
  ref: React.RefObject<T>;
  width: number;
  height: number;
};
```

## Core Working

1. **Observer Instantiation:** Under the hood, this hook is powered by the browser's native `ResizeObserver` API, which is significantly more performant than attaching global `window.onresize` listeners.
2. **Measurement:** When the referenced element's dimensions change (due to window resizing, content injection, CSS changes, etc.), the `ResizeObserver` fires a callback containing the new `contentRect` (the width and height of the content box).
3. **State Sync:** The hook destructures the `width` and `height` from the `contentRect` and updates the React state, causing your component to re-render with the new accurate dimensions down to the sub-pixel level.

## Example Usage

```tsx
import { useElementSize } from "react-hook-lab";

function ResponsiveBox() {
  const { ref, width, height } = useElementSize<HTMLDivElement>();
  
  return (
    <div ref={ref} style={{ width: "100%", height: "200px" }}>
      <p>My current dimensions are:</p>
      <p>Width: {Math.round(width)}px</p>
      <p>Height: {Math.round(height)}px</p>
    </div>
  );
}
```
