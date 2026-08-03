# `useInterval`

A declarative `setInterval` hook that safely handles cleanup and avoids React's notorious closure staleness issues.

## Signature

```typescript
function useInterval(callback: () => void, delay: number | null): void;
```

## Core Working

1. **Callback Ref Pattern:** Using `setInterval` inside a standard `useEffect` often captures stale state closures. To fix this, `useInterval` uses a `useRef` (`savedCallback`) to always store the *latest* render's callback function.
2. **Execution:** It runs a `useEffect` depending only on the `delay`. Inside, it starts the `setInterval` which invokes `savedCallback.current()`. This guarantees the interval always executes the most recent logic with the most recent state, without having to restart the interval timer.
3. **Pause/Play:** If `delay` is explicitly passed as `null`, the `useEffect` skips starting the interval, effectively pausing it. It automatically calls `clearInterval` on unmount.

## Example Usage

```tsx
import { useState } from "react";
import { useInterval } from "react-hook-lab";

function Clock() {
  const [time, setTime] = useState(0);
  
  // Pass 'null' as the delay to pause the interval!
  useInterval(() => {
    setTime((t) => t + 1);
  }, 1000);

  return <div>{time} seconds elapsed</div>;
}
```
