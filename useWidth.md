# `useWidth`

Track the global inner window width dynamically. Excellent for creating JS-driven responsive layouts when CSS media queries are insufficient.

## Signature

```typescript
function useWidth(): number;
```

## Core Working

1. **Server-Side Safety:** On the server, `window.innerWidth` doesn't exist. The hook safely initializes to `0` or a predefined default.
2. **Hydration & Resizing:** In a `useEffect` that fires post-hydration, it immediately sets the state to `window.innerWidth`. 
3. **Event Listener:** It attaches a `window.addEventListener('resize')` listener. As the user drags their browser window to resize it, the hook continuously updates the React state with the new width, forcing your component to re-render in sync with the viewport size.
4. **Performance:** While it triggers frequent re-renders during active resizing, the event listener is automatically detached on unmount. If you need a throttled/debounced resize, consider wrapping the returned value in `useThrottle`.

## Example Usage

```tsx
import { useWidth } from "react-hook-lab";

function ViewportStatus() {
  const width = useWidth();
  
  if (width === 0) return null; // SSR Fallback
  
  let layout = "Desktop";
  if (width < 768) layout = "Mobile";
  else if (width < 1024) layout = "Tablet";

  return <div>Current Layout: {layout} ({width}px)</div>;
}
```
