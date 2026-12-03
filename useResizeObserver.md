# `useResizeObserver`

A highly optimized hook that leverages the native browser `ResizeObserver` API to detect when a specific DOM element changes its dimensions. Unlike standard window resize listeners, this hook detects size changes triggered by dynamic content, CSS animations, or Flexbox/Grid layout shifts.

> [!TIP]
> If you only need the raw `width` and `height`, consider using the simpler [`useElementSize`](useElementSize) hook instead. `useResizeObserver` is for advanced use cases where you need the full `ResizeObserverEntry` object.

## Usage Examples

### Basic
Listening to a `div` element's resize events and rendering its exact width and height.

```tsx
import { useRef } from "react";
import { useResizeObserver } from "react-hook-lab";

function ResizableBox() {
  const boxRef = useRef<HTMLDivElement>(null);
  
  // Instantly tracks dimensions, even if resized via CSS resize: "both"
  const { width, height } = useResizeObserver(boxRef);

  return (
    <div 
      ref={boxRef} 
      style={{ resize: 'both', overflow: 'auto', border: '1px solid black' }}
    >
      <p>I am {width}px by {height}px.</p>
    </div>
  );
}
```

### Common
Accessing the underlying `ResizeObserverEntry` to get advanced layout metrics.

```tsx
import { useRef } from "react";
import { useResizeObserver } from "react-hook-lab";

function AdvancedMetrics() {
  const containerRef = useRef<HTMLDivElement>(null);
  
  // Extracts the raw entry object provided by the browser API
  const { entry } = useResizeObserver(containerRef);

  return (
    <div ref={containerRef}>
      <pre>
        {JSON.stringify({
          x: entry?.contentRect.x,
          y: entry?.contentRect.y,
          top: entry?.contentRect.top,
          left: entry?.contentRect.left,
        }, null, 2)}
      </pre>
    </div>
  );
}
```

### Advanced
Changing the observer's `box` tracking mode (e.g., tracking the `border-box` instead of the `content-box`).

```tsx
import { useRef } from "react";
import { useResizeObserver } from "react-hook-lab";

function BorderBoxTracker() {
  const boxRef = useRef<HTMLDivElement>(null);
  
  // Tells the browser to track the outer dimensions including padding and borders
  const { width } = useResizeObserver(boxRef, { box: "border-box" });

  return (
    <div 
      ref={boxRef} 
      style={{ padding: "50px", border: "10px solid red", width: "50%" }}
    >
      Border-box Width: {width}px
    </div>
  );
}
```

## API Reference

### Parameters

- `ref`
  - Type: `RefObject<HTMLElement>`
  - Description: The React ref attached to the DOM element you want to measure.
- `options` (Optional)
  - Type: `UseResizeObserverOptions`
  - Description: Configures the internal `ResizeObserver`.

```typescript
export interface UseResizeObserverOptions {
  // "content-box" (default), "border-box", or "device-pixel-content-box"
  box?: ResizeObserverBoxOptions; 
}
```

### Return Object

Returns an object of type `UseResizeObserverReturn` containing:

- `width` (`number`): The latest `contentRect.width`, initially zero.
- `height` (`number`): The latest `contentRect.height`, initially zero. Both dimensions come from the content rectangle regardless of the selected observed box.
- `size` (`{ width: number; height: number }`): A convenient grouped object of the dimensions.
- `entry` (`ResizeObserverEntry | undefined`): The raw object emitted by the browser, containing deep metrics like `contentRect` and `devicePixelContentBoxSize`.

## Core Working

When initialized, `useResizeObserver` constructs a native `new ResizeObserver()` tied directly to your `ref.current`. 

The observer callback stores the latest raw entry and compares `contentRect.width` and `contentRect.height` with the previous size. It reuses the size object when dimensions match, but updating the raw entry can still cause a render. The observer disconnects on effect cleanup. SSR and the first client render return zero dimensions with an undefined entry.
