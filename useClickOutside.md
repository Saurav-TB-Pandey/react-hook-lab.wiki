# `useClickOutside`

Trigger a callback function whenever the user clicks or taps outside of a specified DOM element. Excellent for closing modals, dropdowns, and flyout menus.

## Signature

```typescript
function useClickOutside<T extends HTMLElement = HTMLElement>(
  callback: (event: MouseEvent | TouchEvent) => void
): React.RefObject<T>;
```

## Core Working

1. **Event Listeners:** The hook attaches global `mousedown` and `touchstart` event listeners directly to the `document`.
2. **Hit Detection:** When a click/tap occurs, the event listener checks if the target (`event.target`) is a child of the referenced element. It does this using the native `ref.current.contains(event.target)` DOM method.
3. **Callback Invocation:** If `contains()` returns `false` (meaning the click happened *outside* the referenced element), the hook invokes your provided `callback`.
4. **Callback Ref Safety:** It uses the "Callback Ref Pattern" (storing the callback in a `useRef`) so that the event listener doesn't need to be constantly removed and re-added every time your component re-renders with a newly created callback function.

## Example Usage

```tsx
import { useState } from "react";
import { useClickOutside } from "react-hook-lab";

function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  
  // Closes the dropdown when the user clicks anywhere else on the screen
  const ref = useClickOutside<HTMLDivElement>(() => setIsOpen(false));
  
  return (
    <div ref={ref}>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
      {isOpen && (
        <ul className="menu">
          <li>Option 1</li>
          <li>Option 2</li>
        </ul>
      )}
    </div>
  );
}
```
