# `useThrottle`

Throttle a state value so that it updates at most once every specified number of milliseconds.

## Signature

```typescript
function useThrottle<T>(value: T, delay: number): T;
```

## Core Working

Unlike debouncing (which waits for a pause), throttling ensures a steady rate of updates.
1. **Time Tracking:** It uses a `useRef` to store `lastExecuted`, representing the timestamp of the last time the value was updated.
2. **Update Logic:** In a `useEffect` watching the incoming `value`, it checks `Date.now() - lastExecuted.current`.
   - If the elapsed time is greater than or equal to `delay`, it immediately updates the internal state and records the new timestamp.
   - If the elapsed time is less than `delay`, it sets a `setTimeout` for the remaining time. 
3. **Cleanup:** The timeout is cleared on cleanup, ensuring only the most recent value within the throttle window is applied.

## Example Usage

```tsx
import { useState } from "react";
import { useThrottle } from "react-hook-lab";

function ScrollTracker() {
  const [scroll, setScroll] = useState(0);
  const throttledScroll = useThrottle(scroll, 200);
  
  // throttledScroll will update maximally once every 200ms regardless of how fast you scroll
  return <div>Throttled Scroll Y: {throttledScroll}</div>;
}
```
