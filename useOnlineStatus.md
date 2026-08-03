# `useOnlineStatus`

Detect whether the browser currently has an active network connection, and dynamically update your component if the user loses or regains internet access.

## Signature

```typescript
function useOnlineStatus(): boolean;
```

## Core Working

1. **Initialization:** On the very first render in the browser, it initializes the state using `navigator.onLine`. On the server (SSR), it safely defaults to `true` to prevent hydration mismatches.
2. **Event Listeners:** It attaches two event listeners to the global `window` object:
   - `window.addEventListener('online', ...)`
   - `window.addEventListener('offline', ...)`
3. **Reactivity:** When the browser detects a network change and fires these events, the hook catches them, updates the boolean React state, and triggers a re-render so your UI can display "You are offline" banners.
4. **Cleanup:** Removes the listeners when the component unmounts.

## Example Usage

```tsx
import { useOnlineStatus } from "react-hook-lab";

function Status() {
  const isOnline = useOnlineStatus();
  
  if (isOnline) {
    return <div>🟢 You are online</div>;
  } else {
    return <div>🔴 You are offline. Please check your connection.</div>;
  }
}
```
