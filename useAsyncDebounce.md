# `useAsyncDebounce`

Debounces a synchronous or asynchronous callback and stores its latest accepted result. It returns result/loading/error state, not a promise. Loading begins when the timer fires; superseded results are ignored without aborting the underlying operation. SSR and first render use undefined result/error and loading false.

## Usage Examples

### Basic (Minimum Parameters)
The simplest possible implementation.

```tsx
import { useState } from 'react';
import { useAsyncDebounce } from 'react-hook-lab';

function BasicSearch() {
  const [query, setQuery] = useState('');
  
  const { result, loading } = useAsyncDebounce(async () => {
    return await fetch(`/api/search?q=${query}`).then(res => res.json());
  }, 300, [query]); // Re-run (debounced) whenever `query` changes

  return (
    <div>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      {loading ? <p>Loading...</p> : <p>Results: {result?.length}</p>}
    </div>
  );
}
```

### Common (Standard Usage)
Providing a custom delay to wait for the user to stop typing.

```tsx
import { useState } from 'react';
import { useAsyncDebounce } from 'react-hook-lab';

function AutoComplete() {
  const [query, setQuery] = useState('');

  const { result, loading, error } = useAsyncDebounce(async () => {
    if (!query) return [];
    const response = await fetch(`/api/search?q=${query}`);
    return await response.json();
  }, 500, [query]); // Wait 500ms after the last change to `query`

  return (
    <div>
      <input placeholder="Search..." value={query} onChange={e => setQuery(e.target.value)} />
      {loading && <span>Searching...</span>}
      {error && <span>Error!</span>}
      <ul>
        {result?.map(item => <li key={item.id}>{item.name}</li>)}
      </ul>
    </div>
  );
}
```

### Advanced (All Parameters)
An exhaustive example handling both synchronous and asynchronous debounced returns, and catching errors.

```tsx
import { useState } from 'react';
import { useAsyncDebounce } from 'react-hook-lab';

function AdvancedValidation() {
  const [username, setUsername] = useState('');

  const { result: isValid, loading, error } = useAsyncDebounce(async () => {
    if (username.length < 3) return false;
    
    // Asynchronous validation API call
    const res = await fetch(`/api/validate-username`, {
      method: 'POST',
      body: JSON.stringify({ username })
    });
    
    if (!res.ok) throw new Error("Validation server down");
    
    const data = await res.json();
    return data.available;
  }, 750, [username]);

  return (
    <div>
      <label>Choose Username:</label>
      <input value={username} onChange={e => setUsername(e.target.value)} />
      
      {loading && <div>Checking availability...</div>}
      {error && <div style={{color:'red'}}>{error.message}</div>}
      {!loading && !error && username.length >= 3 && (
        <div style={{color: isValid ? 'green' : 'red'}}>
          {isValid ? 'Available!' : 'Taken'}
        </div>
      )}
    </div>
  );
}
```

## API Reference

### Parameters

- `callback` **(Required)**
  - Type: `() => T | Promise<T>`
  - Description: The function (synchronous or asynchronous) to debounce. The latest version is always called, so inline arrow functions are safe; changing the callback does **not** by itself restart the debounce. Use `dependencies` for that.
- `delay`
  - Type: `number`
  - Default: `300`
  - Description: The debounce delay in milliseconds. The callback runs only after this much time has passed since the last change to `delay` or `dependencies`.
- `dependencies`
  - Type: `DependencyList`
  - Default: `[]`
  - Description: Values that restart the debounce when they change (like a `useEffect` dependency array). List every value the callback reads, such as the search `query`. When omitted, the callback runs once, `delay` ms after mount.

> [!WARNING]
> **Pass `dependencies` explicitly.** Earlier versions re-ran whenever the callback's identity changed. With an inline callback that meant a new run after every render, which could refetch endlessly and never clear `loading`. If you relied on a `useCallback`-wrapped callback to trigger re-runs, move its dependency list into the `dependencies` argument instead.

### Return Object

Returns `UseAsyncDebounceReturn<T>`:

- `result` (`T | undefined`): The resolved value returned by the `callback`.
- `loading` (`boolean`): True from the moment the debounced call starts until its promise settles.
- `error` (`unknown`): Any error from the callback, whether it throws synchronously or returns a rejected promise.

## Core Working

Each time `delay` or a value in `dependencies` changes, the hook clears its pending timer and starts a new one. When the timer fires, it sets `loading`, calls the latest callback through a ref, and stores the result or error. If the inputs change again (or the component unmounts) before that call finishes, its result is discarded, so a slow, outdated response can never overwrite a newer one. Timers are always cleared on unmount.
