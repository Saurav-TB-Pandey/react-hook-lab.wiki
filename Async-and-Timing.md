# ⏱️ Async & Timing Hooks

### `useAsync`
Manage complex asynchronous data fetching with a clean state object.
```tsx
import { useAsync } from "react-hook-lab";

function UserProfile({ userId }) {
  const { execute, data, loading, error } = useAsync(
    () => fetch(\`/api/users/\${userId}\`).then((res) => res.json()),
    [userId]
  );

  if (!data && !loading && !error) return <button onClick={execute}>Fetch User</button>;
  if (loading) return <div>Loading spinner...</div>;
  if (error) return <div>Error: {error.message}</div>;
  return <div>Welcome, {data?.name}</div>;
}
```

### `useAsyncDebounce`
Debounce an asynchronous callback. Useful for preventing spam API calls when a user types in an autocomplete search box.
```tsx
import { useAsyncDebounce } from "react-hook-lab";

function Search() {
  const { result, loading } = useAsyncDebounce(
    useCallback(async () => {
      return await api.get(\`/search?q=\${query}\`);
    }, [query]), 
    300 // Only fires 300ms after the last keystroke
  );
}
```

### `useDebounce`
Debounce a fast-changing state value. The debounced value will only reflect the latest value after the specified delay has passed.
```tsx
import { useState } from "react";
import { useDebounce } from "react-hook-lab";

function Input() {
  const [term, setTerm] = useState("");
  const debouncedTerm = useDebounce(term, 500);

  // 'debouncedTerm' only updates 500ms after the user stops typing
  return <input onChange={(e) => setTerm(e.target.value)} />;
}
```

### `useThrottle`
Throttle a state value so that it updates at most once every specified number of milliseconds.
```tsx
import { useState } from "react";
import { useThrottle } from "react-hook-lab";

function ScrollTracker() {
  const [scroll, setScroll] = useState(0);
  const throttledScroll = useThrottle(scroll, 200);
  // throttledScroll will update maximally once every 200ms regardless of how fast you scroll
}
```

### `useInterval`
A declarative `setInterval` hook that safely handles cleanup and React's closure staleness issues.
```tsx
import { useState } from "react";
import { useInterval } from "react-hook-lab";

function Clock() {
  const [time, setTime] = useState(0);
  // Pass 'null' as the delay to pause the interval!
  useInterval(() => setTime((t) => t + 1), 1000);
}
```

### `useTimeout`
A declarative `setTimeout` hook.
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

### `useTimezone`
Safely access the user's local timezone. Guarantees safe SSR hydration by returning `null` on the server and resolving in the client.
```tsx
import { useTimezone } from "react-hook-lab";

function Welcome() {
  const timezone = useTimezone();
  return <div>Your timezone is: {timezone || 'Loading...'}</div>;
}
```
