# `useLocation`

Track the user's geographical location using the browser's Geolocation API.

## Signature

```typescript
function useLocation(options?: PositionOptions): {
  location: GeolocationPosition | null;
  error: GeolocationPositionError | null;
  loading: boolean;
};
```

## Core Working

1. **API Invocation:** On mount, it verifies if `navigator.geolocation` exists. If so, it calls `navigator.geolocation.getCurrentPosition(...)` to retrieve the initial location coordinates.
2. **Continuous Tracking:** It then immediately sets up `navigator.geolocation.watchPosition(...)`. As the user moves (or their device connects to a more accurate GPS satellite), the browser continuously streams new coordinates.
3. **State Management:** Every time `watchPosition` fires, the hook updates the `location` state with the latest `GeolocationPosition` object (containing `coords.latitude`, `coords.longitude`, `coords.accuracy`, etc.).
4. **Cleanup:** On unmount, it calls `navigator.geolocation.clearWatch(id)` to prevent memory leaks and stop draining the device battery.

## Example Usage

```tsx
import { useLocation } from "react-hook-lab";

function MapView() {
  const { location, error, loading } = useLocation({ enableHighAccuracy: true });
  
  if (loading) return <p>Locating you...</p>;
  if (error) return <p>Error: {error.message}</p>;
  
  return (
    <div>
      <p>Latitude: {location?.coords.latitude}</p>
      <p>Longitude: {location?.coords.longitude}</p>
      <p>Accuracy: Within {location?.coords.accuracy} meters</p>
    </div>
  );
}
```
