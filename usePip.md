# `usePip`

Portal React components into an always-on-top Document Picture-in-Picture window seamlessly.

## Signature

```typescript
function usePip(): {
  isSupported: boolean;
  isOpen: boolean;
  openPip: (options?: UsePipOptions) => Promise<Window | undefined>;
  closePip: () => void;
  Pip: React.FC<UsePipOptions & { children: React.ReactNode }>;
};

interface UsePipOptions {
  width?: number;
  height?: number;
}
```

## Core Working

1. **API Abstraction:** The hook leverages the experimental `documentPictureInPicture` API, abstracting away the complex logic of opening a window, copying styles, and handling `pagehide` events.
2. **Style Synchronization:** When the PIP window opens, the hook automatically traverses the main document's stylesheets and copies them to the PIP window so that your React components look identical. It includes a fallback mechanism for cross-origin styles via `<link>` tags.
3. **Portal Rendering:** The `Pip` component uses `createPortal` to seamlessly render its children into the PIP document body, maintaining all React context and state synchronization with the main window.
4. **Automated Cleanup:** It tracks the instance that opened the PIP window and safely closes it on unmount, preventing orphaned PIP windows when the component leaves the DOM.

## Examples

### 1. Basic (Minimum Parameters)
The simplest way to use `usePip`. No dimensions are specified, so the browser opens the PIP window with default dimensions.

```tsx
import { usePip } from "react-hook-lab";

function BasicPIP() {
  const { isSupported, isOpen, openPip, closePip, Pip } = usePip();

  if (!isSupported) return <p>Not supported</p>;

  return (
    <div>
      <button onClick={() => isOpen ? closePip() : openPip()}>
        {isOpen ? 'Close' : 'Open'}
      </button>
      
      <Pip>
        <h1>Hello World!</h1>
      </Pip>
    </div>
  );
}
```

### 2. Intermediate (Custom Sizing & State Sync)
Passing custom `width` and `height`, and displaying real-time state from the main window inside the PIP window to show how React context and state synchronization works effortlessly.

```tsx
import { useState } from "react";
import { usePip } from "react-hook-lab";

function IntermediatePIP() {
  const { isSupported, isOpen, openPip, closePip, Pip } = usePip();
  const [count, setCount] = useState(0);

  if (!isSupported) return null;

  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Increment: {count}</button>
      <button onClick={() => isOpen ? closePip() : openPip()}>
        Toggle PIP
      </button>
      
      <Pip width={400} height={300}>
        <div style={{ padding: '20px', background: '#333', color: '#fff' }}>
          <h2>Live Counter in PIP</h2>
          <p>The count is: {count}</p>
        </div>
      </Pip>
    </div>
  );
}
```

### 3. Detailed (Controls Inside PIP & Callbacks)
A comprehensive example where the PIP window contains interactive controls that can close the PIP window from the inside, or trigger complex callbacks in the main app.

```tsx
import { useState } from "react";
import { usePip } from "react-hook-lab";

function AdvancedPIP() {
  const { isSupported, isOpen, openPip, closePip, Pip } = usePip();
  const [logs, setLogs] = useState<string[]>([]);

  if (!isSupported) return <p>Picture-in-Picture not supported!</p>;

  const handlePipAction = () => {
    setLogs(prev => [...prev, `Action triggered from PIP at ${new Date().toLocaleTimeString()}`]);
  };

  return (
    <div style={{ display: "flex", gap: "20px" }}>
      <div>
        <h3>Main App</h3>
        <button onClick={() => isOpen ? closePip() : openPip({ width: 600, height: 400 })}>
          {isOpen ? 'Close PIP' : 'Open Advanced PIP'}
        </button>
        <ul>
          {logs.map((log, i) => <li key={i}>{log}</li>)}
        </ul>
      </div>
      
      <Pip width={600} height={400}>
        <div style={{ padding: '20px', background: '#00cc66', color: '#000', height: '100vh' }}>
          <h2>Advanced PIP Dashboard</h2>
          <p>I have my own interactive controls!</p>
          <button onClick={handlePipAction}>Trigger Main App Action</button>
          <button onClick={closePip} style={{ marginLeft: '10px' }}>Close Me</button>
        </div>
      </Pip>
    </div>
  );
}
```
