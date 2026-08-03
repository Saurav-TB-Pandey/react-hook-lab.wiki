# `useSharedState`

A powerful hook that replaces complex global state managers (like Redux or Zustand) for simple values, while *also* syncing the state across multiple browser tabs in real-time.

## Signature

```typescript
function useSharedState<T>(
  key: string,
  initialValue: T
): [T, (value: T | ((val: T) => T)) => void];
```

## Core Working

Under the hood, `useSharedState` leverages the browser's native `BroadcastChannel` API. 
1. When the component mounts, it initializes a local `useState` with the `initialValue` and creates a new `BroadcastChannel` keyed by the provided `key` string.
2. It sets up an `onmessage` event listener on the channel. If another tab or component broadcasts a new value on this channel, the hook updates its local React state to match.
3. When you call the `setState` function returned by the hook, it updates the local React state immediately and then broadcasts the new value over the `BroadcastChannel` so all other subscribed components stay in sync.

## Example Usage

```tsx
import { useSharedState } from "react-hook-lab";

// Component A (Maybe in a completely different browser tab!)
function ThemeToggle() {
  const [theme, setTheme] = useSharedState("global-theme", "light");
  return <button onClick={() => setTheme("dark")}>Set Dark</button>;
}

// Component B
function App() {
  const [theme] = useSharedState("global-theme", "light");
  return <div className={`app ${theme}`}>...</div>;
}
```
