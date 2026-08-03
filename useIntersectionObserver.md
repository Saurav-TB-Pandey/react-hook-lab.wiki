# `useIntersectionObserver`

Detect when a specific DOM element enters or leaves the browser viewport (or a specified scrollable container). Perfect for lazy loading images, infinite scrolling, or triggering animations when the user scrolls down.

## Signature

```typescript
function useIntersectionObserver<T extends Element = HTMLDivElement>(
  options?: IntersectionObserverInit
): {
  ref: React.RefObject<T>;
  isIntersecting: boolean;
  entry: IntersectionObserverEntry | null;
};
```

## Core Working

1. **Observer Initialization:** When the component mounts and the ref attaches to a DOM node, the hook creates a new `IntersectionObserver` instance, passing it your provided options (like `rootMargin` and `threshold`).
2. **Observation:** It calls `observer.observe(ref.current)`. 
3. **Reactivity:** As the user scrolls, the observer triggers a callback whenever the element crosses the visibility threshold. The hook captures this `IntersectionObserverEntry` and updates the `isIntersecting` boolean state.
4. **Cleanup:** It calls `observer.disconnect()` when the component unmounts to prevent memory leaks.

## Example Usage

```tsx
import { useIntersectionObserver } from "react-hook-lab";

function LazyImage({ src, alt }) {
  // Trigger when 10% of the image placeholder is visible
  const { ref, isIntersecting } = useIntersectionObserver<HTMLImageElement>({
    threshold: 0.1,
  });

  return (
    <img 
      ref={ref}
      src={isIntersecting ? src : "placeholder-grey.png"} 
      alt={alt}
      style={{ minHeight: "200px" }}
    />
  );
}
```
