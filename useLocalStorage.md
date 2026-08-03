# `useLocalStorage`

Synchronize state with `localStorage`. Safely handles JSON serialization, parsing, and server-side rendering hydration.

## Signature

```typescript
function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T | ((val: T) => T)) => void];
```

## Core Working

1. **Initialization**: The hook lazy-initializes its `useState`. It reads from `window.localStorage.getItem(key)`. If a value exists, it runs `JSON.parse`. If not, or if an error occurs (e.g. invalid JSON or SSR environment without `window`), it falls back to the `initialValue`.
2. **State Updates**: When the setter function is called, it updates the local React state. Then, it uses `JSON.stringify` to save the new value into `localStorage`.
3. **Cross-Tab Sync**: It listens to the window `storage` event. If another tab changes the specific `localStorage` key, the hook catches the event and updates the local state, ensuring your application remains in sync across tabs.

## Example Usage

```tsx
import { useLocalStorage } from "react-hook-lab";

function Settings() {
  const [config, setConfig] = useLocalStorage("user-settings", { notifications: true });
  
  return (
    <button onClick={() => setConfig({ notifications: !config.notifications })}>
      Toggle Alerts
    </button>
  );
}
```
