# `useResource`

The `useResource` hook is a powerful data-fetching and caching primitive built on top of `react-hook-lab`'s core primitives (`useSharedState`, `useIndexedDB`). It provides automatic background fetching, request deduplication, stale-while-revalidate caching, persistence, tab-synchronization, retries, and optimistic mutations.

> [!IMPORTANT]  
> If you plan to use `cache: "indexeddb"` for offline persistence, you **must** register your IndexedDB stores globally at the root of your application (e.g. in `App.tsx`) before the hook is called:
> ```tsx
> import { createIndexedDB } from 'react-hook-lab';
> 
> createIndexedDB({
>   dbName: 'my-app-cache',
>   version: 1,
>   stores: ['resources', 'statsStore'] // "resources" is the default persist.store
> });
> ```

## Usage Examples

### Basic
The bare minimum you need to use `useResource` is a unique `key` and an asynchronous `fetcher` function.

```tsx
import { useResource } from 'react-hook-lab';

function SimpleProfile({ userId }) {
  const { data, loading, error } = useResource({
    key: `user:${userId}`, // A unique identifier for the resource cache
    fetcher: async (signal) => {
      // The function responsible for actually fetching the data. 
      // The `signal` can be passed to fetch() to automatically abort obsolete requests.
      const res = await fetch(`/api/users/${userId}`, { signal });
      return res.json();
    }
  });

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error!</div>;
  return <div>{data?.name}</div>;
}
```

### Common
Most real-world applications will want to utilize background fetching, stale time, cross-tab caching, and optimistic updates.

```tsx
import { useResource } from 'react-hook-lab';

function UserProfile({ userId }) {
  const { data, loading, fetching, error, mutate, refresh, invalidate } = useResource({
    key: `user:${userId}`,
    fetcher: (signal) => fetch(`/api/users/${userId}`, { signal }).then(res => res.json()),
    
    // Cache Options
    staleTime: 5 * 60 * 1000, // (Optional) Consider data fresh for 5 minutes. No background fetches will trigger during this window.
    cache: "shared",          // (Optional) "memory" (default), "shared" (syncs across browser tabs), or "indexeddb" (persists to disk).
  });

  if (loading) return <div>Loading...</div>; // first load only; background refreshes keep showing data
  if (error) return <div>Error!</div>;

  return (
    <div>
      <h1>{data.name} {fetching && <small>(updating…)</small>}</h1>
      <button onClick={() => {
        // Update the cache instantly on the client side (optimistic update)
        mutate(current => ({ ...current, name: "New Name" }));
      }}>
        Optimistic Update
      </button>
      <button onClick={refresh}>Force Refresh</button>
      <button onClick={invalidate}>Mark Stale &amp; Refetch</button>
    </div>
  );
}
```

### Advanced
For maximum control, `useResource` exposes configuration for persistence, retries, lifecycle events, and fine-grained rendering control via `select`.

```tsx
import { useResource, deepEqual } from 'react-hook-lab';

function AdvancedDashboard() {
  const resource = useResource({
    key: "dashboard:stats",
    fetcher: fetchDashboardStats,
    
    // --- Core Options ---
    enabled: true,           // If false, pauses all automatic fetching.
    initialData: () => null, // Sync initial data (value or lazy function) to skip the first loading state.
    
    // --- Caching & Persistence ---
    cache: "indexeddb",      // Use the browser's IndexedDB for offline support.
    namespace: "my-app",     // Prefix the key internally to avoid collisions (default: "default").
    persist: {               // Persistence options for "shared" and "indexeddb".
      store: "statsStore",   // Which IndexedDB store to save to (requires createIndexedDB setup).
      exclude: ["secrets"],  // Keys to strip out of the persisted copy (live data keeps them).
    },
    
    // --- Timing ---
    staleTime: 60000,        // Time in ms before the data is considered stale.
    gcTime: 300000,          // Time in ms before an unused resource is garbage collected.
    
    // --- Error Handling ---
    retry: 3,                // Number of times to retry a failed fetch (or a function, see API).
    retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30000), // Exponential backoff.
    
    // --- Lifecycle Callbacks ---
    onSuccess: (data) => console.log("Fetched!", data),
    onError: (error) => console.error("Failed!", error),
    onMutate: (patch) => console.log("Optimistic update applied", patch),
    onRefresh: () => console.log("Manual refresh started"),
    onInvalidate: () => console.log("Cache marked as stale"),
    onRetry: (attempt) => console.warn(`Retrying (attempt ${attempt})`),
  });

  // --- Optimization ---
  // Only re-render when this slice changes (compared with deepEqual by default).
  const userStats = resource.select((data) => data?.userStats, deepEqual);

  return <div>{JSON.stringify(userStats)}</div>;
}
```

> [!WARNING]
> `refetchOnFocus`, `refetchOnReconnect`, `keepPreviousData`, and the top-level `selector` / `equalityFn` options exist in the `ResourceConfig` type but are **not implemented yet**; passing them has no effect. Use `resource.select(selector, equalityFn)` for render optimization.

## API Reference

### Parameters (`ResourceConfig<T>`)

- `key: string` **(Required)**: The unique cache key for the resource. Components using the same `namespace` + `key` share one cache entry and one in-flight request.
- `fetcher: (signal: AbortSignal) => Promise<T>` **(Required)**: The asynchronous function that fetches data. Pass `signal` to `fetch()` so cancelled requests are aborted.
- `enabled: boolean`: Set to `false` to disable automatic fetching (default: `true`).
- `initialData: T | (() => T)`: Data available before the first fetch completes.
- `cache: "memory" | "shared" | "indexeddb" | false`: Caching strategy (default: `"memory"`).
  - `"memory"` / `false`: Cached in memory for the current tab. Shared by all components using the same key, and garbage collected `gcTime` ms after the last one unmounts.
  - `"shared"`: Like `"memory"`, and also synchronized across browser tabs via `useSharedState` (`BroadcastChannel`).
  - `"indexeddb"`: Like `"memory"`, and also persisted across sessions in the browser's IndexedDB (and synced across tabs).
- `namespace: string`: Prefix for the internal cache key (default: `"default"`). The internal key is `` `${namespace}:${key}` ``.
- `persist`: Options for `"shared"` and `"indexeddb"` caching.
  - `store: string`: The IndexedDB object store to use (default: `"resources"`). You MUST register this store globally via `createIndexedDB`.
  - `exclude: (keyof T)[]`: Keys of properties in the data object to omit from the persisted copy.
- `staleTime: number`: Time in ms until the resource is considered stale and needs background fetching (default: `0`).
- `gcTime: number`: Time in ms to keep the resource in cache after the last subscriber unmounts (default: `300000`, 5 minutes). Capacity eviction may remove unused entries sooner when the registry exceeds its soft limit of 200 entries.
- `retry: number | ((error: unknown, attempt: number) => boolean)`: Retry strategy on failure (default: `0`).
- `retryDelay: number | ((attempt: number) => number)`: Delay before each retry in ms (default: exponential backoff `min(30000, 2^attempt * 1000)` plus up to 250 ms jitter).
- `onSuccess(data)`, `onError(error)`, `onMutate(patch)`, `onRefresh()`, `onInvalidate()`, `onRetry(attempt, error)`: Lifecycle callbacks.

### Return Object (`Resource<T>`)

- `data: T | undefined`: The fetched data.
- `error: Error | undefined`: Any error encountered during fetching.
- `status: "idle" | "loading" | "success" | "refreshing" | "error"`: The current state of the resource. `"loading"` is a fetch without data; `"refreshing"` is a background fetch while data is shown.
- `loading: boolean`: `true` only while `status` is `"loading"` (first load).
- `fetching: boolean`: `true` while `status` is `"loading"` or `"refreshing"`.
- `isStale: boolean`: `true` when the data is older than `staleTime` (or has never been fetched).
- `updatedAt: number | null`: Timestamp of the last successful fetch or `set()`.
- `createdAt: number | null`: Timestamp when the cache entry was created with `initialData`; `null` if no `initialData` was given.
- `retryCount: number`: Retries used by the current fetch.
- `refresh: () => Promise<void>`: Manually trigger a fetch (calls `onRefresh`).
- `mutate: (updater: (data: T | undefined) => T) => void`: Optimistically update the cached data. If called while a fetch is in-flight, the patch will be replayed over the incoming server data.
- `select: <R>(selector: (data: T | undefined) => R, equalityFn?: (a: R, b: R) => boolean) => R`: Optimize renders by selecting specific slices of data. If a component only reads values through `select`, it re-renders only when a selected slice changes (default comparison: `deepEqual`).
- `invalidate: () => void`: Mark the current data as stale and trigger an immediate fetch. Any request already in flight is cancelled first, so the resource can never get stuck in `"loading"`. Calls `onInvalidate` if provided.
- `reset: () => void`: Reset the in-memory state to `idle` with no data. Any request in flight is cancelled. The persisted copy (`"shared"` / `"indexeddb"`) is not removed; use `useResource.clear()` for that.
- `set: (value: T) => void`: Replace the data directly. Any request in flight is cancelled, so an older server response can never overwrite the value you set.

### Static Methods

- `useResource.clear(internalKey: string): void`: Cancels pending requests and retries, discards queued mutations, and clears the persisted copy while retaining mounted consumers' displayed data, data reference, timestamps, and settled success/error state. An aborted request settles to `success` if data exists or `idle` otherwise, with zero retries. Their controller stays registered so existing and new subscribers share its live data and subsequent updates. Only unused entries are removed. Pass the internal key, i.e. `"default:user:42"` for `key: "user:42"` with the default namespace. Persistence removal is asynchronous; failures appear in the resource's `error` and `status`.
- `useResource.clearAll()`: Runs `clear` for every cached resource.
- `useResource.compose(config)`: Alias of [`useResourceCompose`](useResourceCompose).

> [!IMPORTANT]
> **1.16.0 compatibility:** Clear preserves the data mounted consumers already display and keeps their controller shared with new consumers. Use `reset()` to explicitly empty live data. Clear does not itself fetch; call `refresh()` to reload immediately. Automatic stale-data fetching runs on mount/configuration effect changes; polling and focus/reconnect refetch are not implemented. `clearAll()` uses the same behavior for every registered key. Method signatures are unchanged.

## Core Working

1. **Shared controllers**: Each internal key (`namespace:key`) maps to one controller in a module-level registry. Every component using that key subscribes to the same controller, so requests are deduplicated: a component that mounts while a fetch is in flight piggybacks on it instead of starting another. When the last subscriber unmounts, the controller is garbage collected after `gcTime`. The registry has a soft limit of 200 entries. Capacity eviction runs after subscription effects settle and removes only controllers with no subscribers. Active controllers are protected, so more than 200 active keys are supported. Subscribing again cancels pending garbage collection.
2. **Stale-while-revalidate**: On mount, the hook fetches only if the data is stale (`updatedAt` older than `staleTime`). Existing data stays visible during a background fetch (`status: "refreshing"`).
3. **Cancellation**: Every fetch gets a generation number and an `AbortController`. A newer fetch, `set()`, `reset()`, `invalidate()`, or static `clear()` bumps the generation, aborts the old request, and cancels queued retries. Results from older generations are ignored. GC releases pending work only for an unused controller and checks its identity before removing its registry entry.
4. **Retries**: Failed fetches are retried with `retryDelay` backoff until the `retry` budget is used up. The budget applies to each fetch separately: after a fetch has used up its retries and failed, the next `refresh()`, `invalidate()`, or automatic fetch gets the full budget again.
5. **Optimistic Mutations**: When you call `mutate`, `useResource` immediately updates the UI. If a background fetch resolves *after* your mutation, `useResource` will replay your mutation patch on top of the newly fetched data, ensuring your local edits are not discarded by slightly stale server responses.
6. **Persistence & sync**: With `cache: "shared"` or `"indexeddb"`, every committed value is also written to `useSharedState` or `useIndexedDB`, and values arriving from other tabs (or from disk on startup) are adopted. Fields listed in `persist.exclude` are stripped only from the persisted copy. The live `data` in the tab that fetched keeps every field; the hook recognises its own stripped cache write and does not adopt it back as live state.
7. **Render optimization**: The returned object exposes state through getters. If a render reads only `select(...)` results, state changes that do not affect a selected slice are skipped.

> [!NOTE]
> **Server-Side Rendering (SSR):** `useResource` is SSR-safe. On the server, it avoids triggering fetches, disables persistence adapters (like `IndexedDB` or `BroadcastChannel`), and uses a throwaway per-render controller, so nothing is shared between requests and no memory leaks occur.

> [!NOTE]
> `useResource` builds on `useSharedState`, so it supports React 16.8+ via the same built-in `useSyncExternalStore` fallback.
