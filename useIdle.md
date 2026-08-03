# `useIdle`

Detect when a user has gone "idle" or "AFK" (Away From Keyboard) due to inactivity on the page.

## Signature

```typescript
function useIdle(timeoutMs?: number): boolean;
```

## Core Working

1. **Activity Listeners:** The hook attaches a series of global event listeners to the `window` object covering all types of user interaction: `mousemove`, `mousedown`, `resize`, `keydown`, `touchstart`, and `wheel`.
2. **Timer Reset:** When any of these events fire, a `resetTimer` function is called. This function clears the previous timeout and creates a new one using `setTimeout` for `timeoutMs` (defaults to a few minutes).
3. **Idle State:** If the user stops interacting with the page, no events fire. The timeout is allowed to complete. Once the timeout completes, it sets the `isIdle` state to `true`.
4. **Wake Up:** The moment the user moves their mouse or types again, the `resetTimer` function runs, immediately setting `isIdle` back to `false` and restarting the countdown.

## Example Usage

```tsx
import { useIdle } from "react-hook-lab";

function AutoLogout() {
  // Returns true if no interaction for 60 seconds
  const isIdle = useIdle(60000); 
  
  return (
    <div>
      {isIdle ? (
        <div className="warning">
          Are you still there? You will be logged out soon.
        </div>
      ) : (
        <p>User is active.</p>
      )}
    </div>
  );
}
```
