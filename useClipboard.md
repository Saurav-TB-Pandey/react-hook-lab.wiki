# `useClipboard`

Read and write text to the user's clipboard effortlessly, with a built-in temporary `copied` state (great for showing "Copied!" checkmarks).

## Signature

```typescript
function useClipboard(timeoutMs?: number): {
  copy: (text: string) => Promise<boolean>;
  copied: boolean;
  error: Error | null;
};
```

## Core Working

1. **API Access:** It uses the modern `navigator.clipboard.writeText` API to securely write data to the user's system clipboard. 
2. **State Management:** When `copy(text)` is called successfully, it sets the internal `copied` state to `true`.
3. **Timeout Reset:** If `timeoutMs` is provided (e.g. `2000`), it uses a `setTimeout` to automatically reset the `copied` state back to `false` after 2 seconds. This is extremely useful for UI feedback.
4. **Error Handling:** If the browser denies clipboard permissions or the API is unavailable (e.g., non-HTTPS contexts), it catches the error and populates the `error` state.

## Example Usage

```tsx
import { useClipboard } from "react-hook-lab";

function CopyButton() {
  const { copy, copied, error } = useClipboard(2000); // 'copied' resets after 2s
  
  return (
    <div>
      <button onClick={() => copy("Text to copy!")}>
        {copied ? "✅ Copied!" : "📋 Copy"}
      </button>
      {error && <p style={{ color: "red" }}>Failed to copy!</p>}
    </div>
  );
}
```
