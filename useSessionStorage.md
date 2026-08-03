# `useSessionStorage`

Synchronize state with `sessionStorage`. Survives page reloads but clears when the browser tab is closed.

## Signature

```typescript
function useSessionStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T | ((val: T) => T)) => void];
```

## Core Working

1. **Initialization**: Similar to `useLocalStorage`, it initializes by reading from `window.sessionStorage.getItem(key)` inside a lazy state initializer. If parsing fails or the window is undefined, it uses `initialValue`.
2. **Persistence**: When the returned setter is invoked, it writes the new JSON-stringified value to `sessionStorage` alongside updating the internal React state.
3. **Isolation**: Unlike `localStorage`, `sessionStorage` is isolated per tab. Therefore, cross-tab synchronization is usually not applicable, but it perfectly persists data across page reloads in the *same* tab.

## Example Usage

```tsx
import { useSessionStorage } from "react-hook-lab";

function FormCache() {
  const [name, setName] = useSessionStorage("draft-name", "");
  
  return (
    <input 
      value={name} 
      onChange={(e) => setName(e.target.value)} 
      placeholder="Your draft survives reloads!"
    />
  );
}
```
