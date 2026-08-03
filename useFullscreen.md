# `useFullscreen`

Enter and exit fullscreen mode for a specific element (or the entire document) with automated cross-browser vendor prefix fallbacks and strict SSR safety.

## Signature

```typescript
function useFullscreen<T extends HTMLElement = HTMLDivElement>(): {
  ref: React.RefObject<T>;
  isFullscreen: boolean;
  enter: () => Promise<void>;
  exit: () => Promise<void>;
  toggle: () => Promise<void>;
  error: Error | null;
};
```

## Core Working

1. **Vendor Prefixes:** Modern browsers support `element.requestFullscreen()`, but legacy WebKit (Safari/iOS) and Mozilla browsers require `webkitRequestFullscreen` or `mozRequestFullScreen`. The hook completely abstracts this away by checking and calling whichever property exists on the element.
2. **State Tracking:** To keep React in sync with the browser UI, the hook attaches a `fullscreenchange` (and prefixed `webkitfullscreenchange` / `mozfullscreenchange`) event listener to the `document`. Whenever the fullscreen state changes (e.g., the user hits the ESC key), the hook detects it and updates the `isFullscreen` boolean.
3. **Promise Rejections:** Fullscreen requests must be triggered by a direct user interaction (like a button click). If triggered programmatically, the browser rejects the promise. The hook catches this rejection and sets the `error` state instead of crashing your app.

## Example Usage

```tsx
import { useFullscreen } from "react-hook-lab";

function VideoPlayer() {
  // Pass the ref to the element you want to maximize (e.g. a video container)
  const { ref, isFullscreen, toggle, error } = useFullscreen<HTMLDivElement>();
  
  return (
    <div ref={ref} style={{ background: isFullscreen ? "black" : "white" }}>
      <button onClick={toggle}>
        {isFullscreen ? "Exit Fullscreen" : "Enter Fullscreen"}
      </button>
      
      {error && <p>Failed to enter fullscreen!</p>}
    </div>
  );
}
```
