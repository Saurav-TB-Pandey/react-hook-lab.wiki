# `useFileSystem`

The `useFileSystem` hook provides a powerful "local-first" abstraction over the modern **File System Access API**. It allows your React application to prompt the user to open a file from their local hard drive, read its content, and continually save edits back to that exact file without prompting them to re-download a new copy every time.

> [!WARNING]  
> **Browser Compatibility:** The File System Access API is currently only supported in Chromium-based browsers (Chrome, Edge, Opera, Brave). Firefox and Safari do not support it due to differing security models. This hook exposes an `isSupported` flag so you can gracefully degrade your UI.
> 
> **Security Requirement:** This API only works in a Secure Context (HTTPS or `localhost`).

## Usage Examples

### Basic
Open a text file and display its contents.

```tsx
import { useFileSystem } from 'react-hook-lab';

function FileViewer() {
  const { isSupported, file, content, open } = useFileSystem();

  if (!isSupported) {
    return <p>Your browser does not support the File System Access API.</p>;
  }

  return (
    <div>
      <button onClick={() => open()}>Open File</button>
      {file && <h3>{file.name}</h3>}
      <pre>{content}</pre>
    </div>
  );
}
```

### Common
A basic Markdown/Text editor that reads from and writes back to the same file on the user's hard drive. The editor keeps its own draft in `useState` and passes it to `save()`.

```tsx
import { useEffect, useState } from 'react';
import { useFileSystem } from 'react-hook-lab';

function LocalTextEditor() {
  const { isSupported, status, file, content, error, open, save, saveAs } = useFileSystem({
    accept: { 'text/plain': ['.txt', '.md'] },
    description: "Text Files"
  });

  // Local draft, re-synced whenever a file is opened.
  const [draft, setDraft] = useState("");
  useEffect(() => {
    setDraft(content ?? "");
  }, [content]);

  // Graceful degradation for unsupported browsers
  if (!isSupported) {
    return <div>Your browser does not support the File System Access API.</div>;
  }

  return (
    <div>
      <div className="toolbar">
        <button onClick={() => open()} disabled={status === "picking"}>
          Open File
        </button>

        {/* If a file is open, save() overwrites it. If no file is open, save() delegates to saveAs()! */}
        <button onClick={() => save(draft)} disabled={status === "saving"}>
          Save
        </button>

        <button onClick={() => saveAs(draft, { suggestedName: "copy.txt" })}>
          Save As...
        </button>
      </div>

      {error && <p style={{ color: "red" }}>Error: {error.message}</p>}
      {status === "reading" && <p>Loading file...</p>}

      {file && (
        <h3>Editing: {file.name} (Last modified: {new Date(file.lastModified).toLocaleString()})</h3>
      )}
      <textarea value={draft} onChange={(e) => setDraft(e.target.value)} rows={20} cols={80} />
    </div>
  );
}
```

### Advanced
Saving binary data (`Blob`), autosaving with a debounce, handling the SSR first render, and resetting the session.

```tsx
import { useEffect, useState } from 'react';
import { useFileSystem, useDebounce } from 'react-hook-lab';

function AutosavingNotes() {
  const { isSupported, status, handle, content, error, open, save, saveAs, reset } = useFileSystem({
    accept: { 'text/markdown': ['.md'] },
    description: "Markdown Notes"
  });

  const [draft, setDraft] = useState("");
  useEffect(() => setDraft(content ?? ""), [content]);

  // Autosave 1s after the user stops typing, but only once a file handle exists
  // (otherwise save() would open a "Save As" dialog on every pause).
  // `trim: false` keeps trailing spaces/newlines (useDebounce trims strings by default).
  const debouncedDraft = useDebounce(draft, 1000, { trim: false });
  useEffect(() => {
    if (handle && debouncedDraft !== content) {
      void save(debouncedDraft);
    }
  }, [debouncedDraft, handle, content, save]);

  const exportImage = async (canvas: HTMLCanvasElement) => {
    const blob = await new Promise<Blob | null>((resolve) => canvas.toBlob(resolve, "image/png"));
    if (blob) {
      // Blobs are written as-is; `content` is only updated for string writes.
      await saveAs(blob, { suggestedName: "sketch.png", accept: { "image/png": [".png"] }, description: "PNG Image" });
    }
  };

  // `isSupported` is false on the server and on the first client render (hydration-safe),
  // then becomes true after mount in supporting browsers.
  if (!isSupported) return <p>Open this page in Chrome or Edge to edit local files.</p>;

  return (
    <div>
      <button onClick={() => open()}>Open</button>
      <button onClick={reset} disabled={!handle}>Close File</button>
      <span>{status === "saving" ? "Saving..." : handle ? "All changes saved" : "No file open"}</span>
      {error && <p role="alert">{error.message}</p>}
      <textarea value={draft} onChange={(e) => setDraft(e.target.value)} disabled={!handle} />
      <canvas id="sketch" />
      <button onClick={() => exportImage(document.getElementById("sketch") as HTMLCanvasElement)}>
        Export Sketch
      </button>
    </div>
  );
}
```

## API Reference

### Parameters

- `defaultOptions` (Optional)
  - Type: `UseFileSystemOptions`
  - Description: Default picker options. You can also override them per call via `open(options)`, `save(content, options)`, or `saveAs(content, options)`.
    - `accept: Record<string, string[]>`: A map of MIME types to an array of extensions to filter the file picker. Example: `{ 'image/png': ['.png'], 'text/html': ['.html', '.htm'] }`. If omitted, the picker shows all files.
    - `description: string`: A human-readable description for the file types (e.g., `"Images"` or `"Text Files"`). Default: `"Files"`.
    - `suggestedName: string`: (Only applicable to `save`/`saveAs`) Suggests a default file name in the Save dialog. `save()` uses `"untitled"` when no file is open and no name is given.

### Return Object (`UseFileSystemReturn`)

- `isSupported: boolean`: `true` if `window.showOpenFilePicker` exists in the current environment. It is `false` on the first render (server and client) and is detected right after mount, so hydration always matches.
- `status: "idle" | "picking" | "reading" | "saving" | "error"`: The current status of the file operation.
- `file: File | null`: The standard HTML5 `File` object containing metadata like `name`, `size`, and `lastModified`.
- `handle: FileSystemFileHandle | null`: The underlying handle to the file.
- `content: string | null`: The text content of the file (read automatically when opened). Updated after `save`/`saveAs` with a string; left unchanged when writing a `Blob`.
- `error: Error | null`: The last error encountered. User cancellations (`AbortError`) are caught silently and do not trigger an error state. Calling an action when the API is unsupported sets an error instead of throwing.
- `open: (options?: UseFileSystemOptions) => Promise<void>`: Opens the native file picker to read a single file.
- `save: (newContent: string | Blob, options?: UseFileSystemSaveAsOptions) => Promise<void>`: Silently overwrites the currently opened file with `newContent`. If no file is currently open, it automatically delegates to `saveAs()` to prompt the user to create a new file.
- `saveAs: (newContent: string | Blob, options?: UseFileSystemSaveAsOptions) => Promise<void>`: Prompts the user to pick a new save location and writes the content to it, updating the active `handle`.
- `reset: () => void`: Clears the currently opened file and resets the state to idle.

## Core Working

`useFileSystem` wraps `window.showOpenFilePicker` and `window.showSaveFilePicker`.

1. **Feature detection**: `isSupported` starts as `false` and is detected in an effect after mount, so the server render and the first client render always match.
2. **Opening**: `open()` sets `status` to `"picking"`, shows the picker (single file), then `"reading"` while it calls `handle.getFile()` and `file.text()`. The handle, `File`, and text are stored together and `status` returns to `"idle"`.
3. **Saving**: `save()` reuses the stored `FileSystemFileHandle`, so after the user grants access once, later saves write straight to disk without another dialog. It opens a writable stream with `createWritable()`, writes the content, closes the stream, and refreshes the `File` metadata. Without an open handle it falls back to `saveAs()`.
4. **Errors**: A cancelled picker throws `AbortError`, which is treated as a no-op (`status` back to `"idle"`). Any other failure is stored in `error` with `status: "error"`.
