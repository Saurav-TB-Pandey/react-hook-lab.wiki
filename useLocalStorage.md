# `useLocalStorage`

Synchronizes state with `localStorage` so it persists across browser reloads. Automatically parses JSON and updates state when storage events fire from other tabs.

## Usage Examples

### Basic (Minimum Parameters)
The simplest possible implementation, passing a key and an initial fallback value.

```tsx
import { useLocalStorage } from 'react-hook-lab';

function BasicTheme() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Toggle {theme}
    </button>
  );
}
```

### Common (Standard Usage)
Storing complex objects. The hook automatically handles `JSON.stringify` and `JSON.parse`.

```tsx
import { useLocalStorage } from 'react-hook-lab';

function UserSettings() {
  const [settings, setSettings] = useLocalStorage('user_settings', { notifications: true, autoSave: false });

  const toggleNotifications = () => {
    setSettings({ ...settings, notifications: !settings.notifications });
  };

  return (
    <div>
      <label>
        <input type="checkbox" checked={settings.notifications} onChange={toggleNotifications} />
        Enable Notifications
      </label>
    </div>
  );
}
```

### Advanced (All Parameters)
An exhaustive example demonstrating cross-tab synchronization. (Note: Because this hook listens to the `storage` event, if you change `activeTab` in one browser window, it will instantly update in another).

```tsx
import { useLocalStorage } from 'react-hook-lab';

function MultiWindowSync() {
  const [activeTab, setActiveTab] = useLocalStorage('active_dashboard_tab', 0);

  return (
    <div>
      <p>Open this page in two browser tabs. Clicking below syncs them instantly.</p>
      <button onClick={() => setActiveTab(0)} style={{ fontWeight: activeTab === 0 ? 'bold' : 'normal' }}>Tab 1</button>
      <button onClick={() => setActiveTab(1)} style={{ fontWeight: activeTab === 1 ? 'bold' : 'normal' }}>Tab 2</button>
    </div>
  );
}
```

## API Reference

### Parameters

- `key` **(Required)**
  - Type: `string`
  - Description: The exact string key used to save and retrieve the value from `window.localStorage`.
- `initialValue` **(Required)**
  - Type: `T`
  - Description: The fallback value to return and save if the `key` does not already exist in `localStorage`, or if `localStorage` is disabled.

### Return Object

Returns `readonly [T, (newValue: T) => void]`:

- `value`: The parsed value from localStorage, or the `initialValue`. On the very first render this is always `initialValue` (see the note below).
- `setStoredValue`: A state setter function that updates the React state AND synchronously writes the stringified value back to `localStorage`.

## Core Working

`useLocalStorage` keeps a normal React `useState` value and mirrors it into `window.localStorage`.

1. **Hydration-safe initial render**: The first render (on the server *and* on the client) returns `initialValue`. Right after mount, an effect reads `localStorage.getItem(key)`, safely runs `JSON.parse()`, and updates state. If the key is missing or the JSON is invalid, the value stays `initialValue`.
2. **Stable defaults**: `initialValue` is held in a ref, so passing an inline object or array (e.g. `useLocalStorage("list", [])`) is safe and never causes extra effect runs or render loops.
3. **Writes**: `setStoredValue` supports functional updates and writes `JSON.stringify(next)` to storage. Quota and private-mode errors are caught silently.
4. **Cross-tab sync**: A `storage` event listener updates state when another tab changes the same key. Events from `sessionStorage` are ignored, and `localStorage.clear()` in another tab resets the value to `initialValue`.

> [!NOTE]
> **Hydration-safe first render:** The first render always returns `initialValue`, even if a value is already stored. After mount the hook reads the real browser value and re-renders once. This keeps server and client markup identical and avoids React hydration mismatches.
