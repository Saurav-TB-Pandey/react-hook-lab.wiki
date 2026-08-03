# `useMicrophone`

Request microphone permissions and capture a live audio stream from the user's device.

## Signature

```typescript
function useMicrophone(options?: MediaStreamConstraints): {
  stream: MediaStream | null;
  start: () => Promise<void>;
  stop: () => void;
  error: Error | null;
};
```

## Core Working

1. **Device Access:** When `start()` is invoked, the hook uses `navigator.mediaDevices.getUserMedia({ audio: true, ...options })` to prompt the user for microphone access.
2. **Stream Management:** Upon success, the resulting audio `MediaStream` is saved to React state. You can pass this stream to a `MediaRecorder`, a Web Audio API `AudioContext`, or an `<audio>` element for playback/processing.
3. **Hardware Cleanup:** When `stop()` is called, or the component unmounts, it safely halts all audio tracks (`stream.getTracks().forEach(t => t.stop())`), instantly releasing the microphone hardware back to the OS.

## Example Usage

```tsx
import { useMicrophone } from "react-hook-lab";

function AudioMonitor() {
  const { stream, start, stop, error } = useMicrophone();
  
  return (
    <div>
      <p>Microphone is {stream ? "Live 🎤" : "Off 🔇"}</p>
      
      {!stream ? (
        <button onClick={start}>Start Mic</button>
      ) : (
        <button onClick={stop}>Stop Mic</button>
      )}
      
      {error && <p>Error: {error.message}</p>}
    </div>
  );
}
```
