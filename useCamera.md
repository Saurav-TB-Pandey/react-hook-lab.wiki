# `useCamera`

Request camera permissions and stream video directly to an HTML `<video>` element with zero configuration.

## Signature

```typescript
function useCamera(options?: MediaStreamConstraints): {
  ref: React.RefObject<HTMLVideoElement>;
  stream: MediaStream | null;
  start: () => Promise<void>;
  stop: () => void;
  error: Error | null;
};
```

## Core Working

1. **Device Access:** When `start()` is invoked, the hook calls `navigator.mediaDevices.getUserMedia({ video: true, ...options })`. This prompts the user for camera access.
2. **Stream Management:** If access is granted, it receives a `MediaStream`. It stores this stream in React state.
3. **DOM Attachment:** The hook utilizes a `useRef` that you attach to a `<video>` element in your JSX. The hook automatically detects the stream and assigns it to `ref.current.srcObject`, causing the video element to play the live camera feed.
4. **Cleanup:** When `stop()` is called, or when the component unmounts, the hook iterates through all `stream.getTracks()` and calls `.stop()` on each track. This turns off the hardware camera light and frees the device.

## Example Usage

```tsx
import { useCamera } from "react-hook-lab";

function Webcam() {
  const { ref, start, stop, stream, error } = useCamera();
  
  return (
    <div>
      <video ref={ref} autoPlay playsInline muted width="300" height="200" />
      <div>
        {!stream ? (
          <button onClick={start}>Turn on Camera</button>
        ) : (
          <button onClick={stop}>Turn off Camera</button>
        )}
      </div>
      {error && <p>Error: {error.message}</p>}
    </div>
  );
}
```
