# `useWidth`

A simple, performant hook to track the global inner window width dynamically. It safely handles server-side rendering (SSR) and automatically debounces window resize events to prevent your React app from lagging during manual window resizing.

## Usage Examples

### Basic
Dynamically conditionally rendering a Mobile or Desktop navigation component.

```tsx
import { useWidth } from "react-hook-lab";

function AppNavigation() {
  const width = useWidth();
  
  // Conditionally render entirely different component trees based on width
  const isMobile = width < 768;

  return (
    <nav>
      {isMobile ? <HamburgerMenu /> : <FullDesktopMenu />}
    </nav>
  );
}
```

### Common
Adjusting complex layout props (like grid columns or chart data points) that CSS media queries cannot easily handle.

```tsx
import { useWidth } from "react-hook-lab";
import { DataGrid } from "./components";

function DashboardData() {
  const width = useWidth();

  let columns = 1;
  if (width >= 768) columns = 2;
  if (width >= 1024) columns = 4;

  return <DataGrid columns={columns} data={[]} />;
}
```

### Advanced
Handling the SSR / hydration phase explicitly. The first render (on the server and on the client) returns `0`, so a component that would otherwise flash the mobile layout on desktop can render a neutral placeholder until the real width is known, and derive breakpoints with `useMemo`.

```tsx
import { useMemo } from "react";
import { useWidth } from "react-hook-lab";

const BREAKPOINTS = { sm: 640, md: 768, lg: 1024, xl: 1280 } as const;
type Breakpoint = "xs" | keyof typeof BREAKPOINTS;

function ResponsiveChart({ points }: { points: number[] }) {
  const width = useWidth();

  // 0 means "not measured yet" (server render or the first client render).
  const isMeasured = width > 0;

  const breakpoint = useMemo<Breakpoint>(() => {
    if (width >= BREAKPOINTS.xl) return "xl";
    if (width >= BREAKPOINTS.lg) return "lg";
    if (width >= BREAKPOINTS.md) return "md";
    if (width >= BREAKPOINTS.sm) return "sm";
    return "xs";
  }, [width]);

  if (!isMeasured) {
    // Same markup on server and client: no hydration mismatch, no layout flash.
    return <div className="chart-skeleton" aria-busy="true" />;
  }

  // Show fewer data points on small screens.
  const maxPoints = breakpoint === "xs" ? 12 : breakpoint === "sm" ? 24 : points.length;
  return <LineChart data={points.slice(-maxPoints)} compact={breakpoint === "xs"} />;
}
```

> [!TIP]
> For purely visual changes, CSS media queries are still cheaper. Reach for `useWidth` when the JavaScript logic itself depends on the viewport (data density, different component trees, canvas sizes).

## API Reference

### Parameters

This hook takes no parameters.

### Return Type

Returns a `number` representing the current `window.innerWidth` in pixels.

> [!NOTE]
> The first render returns `0` on both the server and the client, so hydration always matches. The real width is set immediately after mount.

## Core Working

The first render returns `0`. Immediately after mount, `useWidth` reads `window.innerWidth` and updates state once (no debounce for this first read).
It then attaches a `"resize"` event listener to the global `window` object. However, native resize events can fire dozens of times per second, which would absolutely tank React's render performance.

To prevent jank, this hook utilizes a built-in `setTimeout` debounce mechanism (150ms). When the user is dragging the edge of their browser window, the hook waits until they pause for at least 150 milliseconds before it actually triggers a React state update and re-renders your components. The listener and any pending timer are removed on unmount.
