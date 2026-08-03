# `useURL`

Parse the current browser URL into an easily accessible, reactive object including query parameters, hierarchical breadcrumbs, and path segments.

## Signature

```typescript
export interface UseURLReturn {
  href: string;
  protocol: string;
  host: string;
  hostname: string;
  port: string;
  pathname: string;
  hash: string;
  search: string;
  origin: string;
  query: Record<string, string | string[]>;
  segments: string[];
  filename: string | null;
  extension: string | null;
  parent: string;
  depth: number;
  breadcrumbs: { name: string; path: string }[];
}

function useURL(): UseURLReturn;
```

## Core Working

1. **URL Parsing:** On render, it reads `window.location.href` and passes it to the native `URL` constructor. It extracts the pathname, hash, and search parameters.
2. **Data Transformation:** 
   - It splits the `pathname` by `/` to generate `segments`.
   - It iterates over the segments to automatically generate `breadcrumbs` arrays (e.g. `[{ name: "Products", path: "/products" }]`).
   - It parses the query string into a simple JavaScript dictionary `Record<string, string>`.
3. **Reactivity & Monkey Patching:** Modern SPA routers (like React Router) use `history.pushState` to change the URL without reloading the page. Native browsers do NOT emit an event when `pushState` is called. To make `useURL` truly reactive without relying on a third-party router context, the hook safely "monkey patches" (wraps) the native `history.pushState` and `history.replaceState` functions. This allows it to detect navigation changes and update your component instantly. It also listens for `popstate` events for browser back/forward navigation.

## Example Usage

```tsx
import { useURL } from "react-hook-lab";

function PageInfo() {
  const { pathname, query, breadcrumbs, filename } = useURL();
  
  return (
    <div>
      <p>Current Path: {pathname}</p>
      
      {/* Access ?page=2 easily */}
      <p>Search Query Page: {query.page}</p>
      
      {/* Render breadcrumbs dynamically */}
      <nav>
        {breadcrumbs.map(b => (
          <span key={b.path}> / <a href={b.path}>{b.name}</a></span>
        ))}
      </nav>
      
      <p>Are we viewing a file? {filename || "No"}</p>
    </div>
  );
}
```
