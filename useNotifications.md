# `useNotifications`

Easily request permission and send native desktop/mobile push notifications directly from the browser.

## Signature

```typescript
function useNotifications(): {
  permission: NotificationPermission;
  requestPermission: () => Promise<NotificationPermission>;
  notify: (title: string, options?: NotificationOptions) => void;
  error: Error | null;
};
```

## Core Working

1. **Permission Tracking:** Initializes state by reading `Notification.permission` (e.g., `"default"`, `"granted"`, `"denied"`).
2. **Requesting Access:** The `requestPermission` function wraps `Notification.requestPermission()` in a Promise. When invoked, the browser prompts the user. The hook captures the result and updates the React state so your UI can react (e.g. hiding the "Enable Notifications" button).
3. **Firing Notifications:** The `notify` function checks if permission is `"granted"`. If so, it invokes `new Notification(title, options)`. 
4. **SSR Safety:** The hook verifies that `window` and `Notification` exist on the global object before attempting any operations, safely returning inactive states during Server-Side Rendering.

## Example Usage

```tsx
import { useNotifications } from "react-hook-lab";

function AlertManager() {
  const { permission, requestPermission, notify } = useNotifications();
  
  if (permission !== "granted") {
    return <button onClick={requestPermission}>Enable Notifications</button>;
  }

  return (
    <button onClick={() => notify("Task Complete!", { body: "Your file is ready." })}>
      Send Test Notification
    </button>
  );
}
```
