# `useIndexedDB`

A powerful, high-performance React hook for safely persisting state asynchronously in the browser using IndexedDB. This hook provides the familiar ergonomics of `useState`, but stores values that outlive browser reloads and easily handles vast amounts of structured data like arrays, blobs, and dates without the blocking performance constraints of `localStorage`.

Features built-in:
* **Shared connection:** Opens lazily and creates missing registered stores during upgrades; reconfiguration or version changes close the connection so later operations can reopen it.
* **Familiar API:** Uses the tuple `[value, setValue]` identical to `useState` with a third `meta` parameter for IndexedDB state.
* **Auto-Sync:** Instantly synchronizes your hook state across components in the same tab and across all open browser tabs using the native `BroadcastChannel`.
* **Updater Pattern:** Supports robust updates via `setValue(prev => [...prev, newItem])`.
* **Zero serialization:** Native IndexedDB structured cloning preserves raw JS objects (no `JSON.stringify` needed!).

> [!IMPORTANT]
> **Global Configuration (Required):** Before calling `useIndexedDB` anywhere in your component tree, you must initialize the global database connection. The best place to do this is in your app's entry file (e.g. `index.tsx`, `App.tsx`, or `_app.tsx`).
>
> ```tsx
> import { createIndexedDB } from 'react-hook-lab';
>
> // Initialize the database once
> createIndexedDB({
>   dbName: 'my-app-database',
>   version: 1, // Bump this if you add new stores in the future
>   stores: ['settings', 'cache', 'users']
> });
> ```

## Usage Examples

### Basic
Persist a simple preference. IndexedDB is asynchronous, so the stored value arrives shortly after mount (`status` goes `"idle"` → `"loading"` → `"ready"`).

```tsx
import { useIndexedDB } from 'react-hook-lab';

function SettingsPanel() {
  const [theme, setTheme, { status }] = useIndexedDB('settings', 'theme-pref', 'light');

  // IndexedDB is asynchronous! Wait until the stored value has been read.
  if (status === 'idle' || status === 'loading') {
    return <p>Loading preferences...</p>;
  }

  return (
    <div>
      <p>Current theme: {theme}</p>
      <button onClick={() => setTheme('dark')}>Dark Mode</button>
      <button onClick={() => setTheme('light')}>Light Mode</button>
    </div>
  );
}
```

### Common
Use the updater pattern to append to a list, and `meta.remove()` to delete a record. Like React's `useState`, `setValue` accepts a function that receives the previous value, so you never work with a stale reference.

```tsx
import { useIndexedDB } from 'react-hook-lab';

function SearchHistory() {
  const [history, setHistory, { remove }] = useIndexedDB<string[]>('cache', 'search-history', []);

  // Add item without needing a stale reference to `history`
  const addSearch = (term: string) => {
    setHistory((prev) => [...prev.filter((t) => t !== term), term].slice(-20));
  };

  return (
    <div>
      <button onClick={() => addSearch(`query ${Date.now()}`)}>Search</button>
      {/* remove() deletes the DB record and resets the state to the initial value ([]) */}
      <button onClick={() => remove()}>Clear history</button>
      <ul>{history.map((t) => <li key={t}>{t}</li>)}</ul>
    </div>
  );
}
```

### Advanced
Store rich objects (Dates, Blobs) with a lazy initial value, handle errors, delete on logout, and defer the hook until the user is known with `enabled`.

```tsx
import { useIndexedDB } from 'react-hook-lab';

type Profile = { name: string; avatar: Blob | null; lastLogin: Date };

function ProfilePanel({ userId }: { userId: string | null }) {
  const [profile, setProfile, { status, error, remove }] = useIndexedDB<Profile | null>(
    'users',
    userId ?? 'anonymous',      // any IDBValidKey (string, number, Date, array)
    () => null,                 // lazy initial value
    { enabled: userId !== null } // no IndexedDB access until we know the user
  );

  // Quota exceeded, private mode restrictions, or a store missing from createIndexedDB
  if (status === 'error') {
    return <p role="alert">Offline storage unavailable: {error?.message}</p>;
  }

  const handleLogin = (name: string, avatar: Blob | null) => {
    // Dates and Blobs are stored as-is thanks to structured cloning.
    setProfile({ name, avatar, lastLogin: new Date() });
  };

  const handleLogout = async () => {
    await remove();
    // `profile` is now instantly `null` in every component and tab, and the DB record is deleted
  };

  return profile ? (
    <div>
      <p>{profile.name}, last login {profile.lastLogin.toLocaleString()}</p>
      <button onClick={handleLogout}>Log out</button>
    </div>
  ) : (
    <button onClick={() => handleLogin('Ada', null)}>Log in</button>
  );
}
```

> [!TIP]
> **Cross-Tab Sync (Magic! 🪄)** If a user changes their theme to `"dark"` in Tab A:
> 1. `setValue('dark')` updates Tab A instantly and writes to IndexedDB.
> 2. A broadcast message is fired.
> 3. Tab B instantly detects the broadcast and updates its local `theme` state to `"dark"`.
>
> You do not need to configure anything to enable this behavior; it works securely out of the box!

## API Reference

### `createIndexedDB(config)`

Registers the database used by every `useIndexedDB` call. The connection is opened lazily, the first time a hook needs it.

- `dbName: string` **(Required)**: Name of the IndexedDB database.
- `version?: number`: Schema version (default: `1`). Bump this whenever `stores` changes.
- `stores: string[]` **(Required)**: Object store names to create (out-of-line keys, no keyPath). Using a store that is not listed puts the hook into `status: "error"`.

### `useIndexedDB(storeName, key, initialValue, options?)` Parameters

- `storeName` **(Required)**
  - Type: `string`
  - Description: The object store to read from and write to. Must be registered in `createIndexedDB`.
- `key` **(Required)**
  - Type: `IDBValidKey` (`string | number | Date | ArrayBuffer | array`)
  - Description: The record key inside the store.
- `initialValue` **(Required)**
  - Type: `T | (() => T)`
  - Description: The value used before the stored record has loaded, when no record exists, and after `remove()`.
- `options` (Optional)
  - Type: `{ enabled?: boolean }`
  - Default: `{ enabled: true }`
  - Description: When `enabled` is `false`, the hook does not touch IndexedDB, returns `initialValue`, and `status` stays `"idle"`.

### Return Array

Returns `[value, setValue, meta]`:

- `value` (`T`): The current value.
- `setValue` (`(value: T | ((prev: T) => T)) => void`): Updates state immediately (optimistic), notifies other hook instances in the same tab, then writes to IndexedDB and broadcasts the change to other tabs.
- `meta.status` (`"idle" | "loading" | "ready" | "error"`): `"idle"` before the first read (or when disabled), `"loading"` while reading, `"ready"` once the value is loaded, `"error"` if opening, reading, or writing failed.
- `meta.error` (`Error | null`): The last error.
- `meta.remove` (`() => Promise<void>`): Deletes the record from IndexedDB and resets local state (in every component and tab) to `initialValue`.

## Core Working

1. **Single global connection**: `createIndexedDB` stores the configuration and closes the previous connection. The next operation opens the configured database, creating missing stores in `onupgradeneeded`. Hooks share the connection; failed opens can be retried. Reconfiguration alone does not rerun mounted read effects.
2. **Loading**: On mount (and whenever `storeName`, `key`, or enabled changes), the hook reads the record. Initial render uses `initialValue`; key changes currently retain the previous value until an existing record arrives. A missing record leaves that current value unchanged. Reads finishing after effect cleanup are ignored.
3. **Writes**: `setValue` resolves functional updaters against the latest value, updates state immediately, publishes the value to other hook instances in the same tab, then writes the record with `put()` and broadcasts it on a `BroadcastChannel` named after the database. Write failures surface as `status: "error"`.
4. **Cross-tab sync**: Each tab opens the `BroadcastChannel` as soon as a hook mounts, so even a tab that only reads values receives changes made in other tabs. Other tabs update their hook instances without re-reading the database, and a tab ignores its own broadcasts.

### Connection Handling

- **Schema upgrades in other tabs**: Each open connection listens for `versionchange`. When another tab (or a new `createIndexedDB` config) opens the database with a higher `version`, this tab closes its connection immediately so the upgrade is never blocked. The next read or write transparently reopens it.
- **Blocked opens**: If opening the database is blocked by an older connection in another tab, the hook waits (logging a console warning) instead of failing. The open completes as soon as the other connection closes.
- **Re-configuring**: Calling `createIndexedDB` again closes the previous connection before the new configuration takes effect.

> [!NOTE]
> **SSR**: IndexedDB does not exist on the server. During server rendering the hook returns `initialValue` with `status: "idle"`; nothing is read until the component mounts in the browser.
