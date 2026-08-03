# `useTimezone`

Safely access the user's local timezone. Guarantees safe Server-Side Rendering (SSR) hydration by returning `null` on the server and only resolving in the client browser.

## Signature

```typescript
function useTimezone(): string | null;
```

## Core Working

1. **SSR Protection:** Attempting to read browser APIs (like `Intl`) on the server causes hydration mismatches because the server's timezone often differs from the user's browser timezone. 
2. **Initialization:** The hook initializes with a state of `null`. 
3. **Client Resolution:** In a `useEffect` (which only runs on the client after the first paint), it uses the native browser API `Intl.DateTimeFormat().resolvedOptions().timeZone` to accurately determine the user's timezone string (e.g., `"America/New_York"`), and updates the state.

## Example Usage

```tsx
import { useTimezone } from "react-hook-lab";

function Welcome() {
  const timezone = useTimezone();
  
  return <div>Your timezone is: {timezone || 'Loading...'}</div>;
}
```
