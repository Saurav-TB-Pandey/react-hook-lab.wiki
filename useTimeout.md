# `useTimeout`

A declarative `setTimeout` hook that safely handles cleanup and avoids React's closure staleness issues.

## Signature

```typescript
function useTimeout(callback: () => void, delay: number | null): void;
```

## Core Working

1. **Callback Ref Pattern:** Just like `useInterval`, it stores the provided callback in a `useRef` (`savedCallback`) during every render to ensure it never captures stale state.
2. **Execution:** A `useEffect` depending on `delay` sets the `setTimeout` to run `savedCallback.current()`.
3. **Safety:** It automatically calls `clearTimeout` on component unmount, preventing memory leaks or state updates on unmounted components.
4. **Pause:** Passing `null` as the delay will clear any existing timeout and prevent a new one from starting.

## Example Usage

```tsx
import { useState } from "react";
import { useTimeout } from "react-hook-lab";

function Notification() {
  const [show, setShow] = useState(true);
  
  useTimeout(() => setShow(false), 5000);
  
  if (!show) return null;
  return <div>This will disappear in 5 seconds!</div>;
}
```
