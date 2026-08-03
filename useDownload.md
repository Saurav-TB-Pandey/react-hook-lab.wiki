# `useDownload`

Trigger a file download directly from the browser by passing data, Blobs, or objects.

## Signature

```typescript
function useDownload(): {
  download: (filename: string, data: string | Blob | object) => void;
  error: Error | null;
};
```

## Core Working

This hook abstracts the complex DOM-manipulation required to trigger client-side file downloads.
1. **Data Normalization:** When you call `download()`, the hook checks the data type. If it's a plain JSON object, it uses `JSON.stringify` and creates a `Blob` of type `application/json`. If it's a string, it creates a `text/plain` Blob.
2. **Object URL Creation:** It uses `URL.createObjectURL(blob)` to create a temporary, browser-internal URL pointing to the file data in memory.
3. **DOM Injection:** It dynamically creates an invisible `<a>` element, sets `href` to the Object URL, and sets the `download` attribute to your provided `filename`. 
4. **Trigger & Cleanup:** It appends the anchor to the document, simulates a `.click()`, removes the anchor, and immediately calls `URL.revokeObjectURL()` to free up browser memory.

## Example Usage

```tsx
import { useDownload } from "react-hook-lab";

function Exporter() {
  const { download, error } = useDownload();
  
  const handleExport = () => {
    const data = { name: "Alice", id: 123 };
    download("user_data.json", data);
  };

  return <button onClick={handleExport}>Download JSON</button>;
}
```
