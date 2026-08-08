# `useClickOutside`

Trigger a callback function whenever the user clicks or taps outside of a specified DOM element (or an array of elements). Excellent for closing modals, dropdowns, and flyout menus.

## Signature

```typescript
import { useClickOutside } from "react-hook-lab";

type EventType = "mousedown" | "mouseup" | "touchstart" | "touchend" | "pointerdown" | "pointerup" | "click";

interface UseClickOutsideOptions {
  enabled?: boolean;
  events?: EventType[];
}

function useClickOutside<T extends HTMLElement>(
  ref: React.RefObject<T> | React.RefObject<T>[],
  handler: (event: Event) => void,
  options?: UseClickOutsideOptions
): void;
```

## Parameters

- **`ref`** (`RefObject<T> | RefObject<T>[]`): The React ref(s) attached to the element(s) you want to detect clicks outside of. You can pass a single ref or an array of refs.
- **`handler`** (`(event: Event) => void`): The callback function to fire when a click outside is detected.
- **`options`** (`UseClickOutsideOptions`, optional): Configuration options for the hook.
  - **`enabled`** (`boolean`, default: `true`): Whether the outside click detection is active. Useful for disabling detection when a modal/dropdown is already closed to optimize performance.
  - **`events`** (`EventType[]`, default: `["mousedown", "touchstart"]`): An array of DOM event names to listen for.

## Return Value

This hook does not return anything (`void`).

## Examples

### 1. Basic Example (Minimum Parameters)
The simplest usage involves passing a single ref and a handler.

```tsx
import { useState, useRef } from "react";
import { useClickOutside } from "react-hook-lab";

function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  const ref = useRef<HTMLDivElement>(null);
  
  // Closes the dropdown when the user clicks anywhere else on the screen
  useClickOutside(ref, () => setIsOpen(false));
  
  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
      {isOpen && (
        <ul className="menu" ref={ref}>
          <li>Option 1</li>
          <li>Option 2</li>
        </ul>
      )}
    </div>
  );
}
```

### 2. Conditionally Enabled (Common Usage)
You can optimize performance by only enabling the hook when the dropdown or modal is actually open.

```tsx
import { useState, useRef } from "react";
import { useClickOutside } from "react-hook-lab";

function Modal() {
  const [isOpen, setIsOpen] = useState(false);
  const modalRef = useRef<HTMLDivElement>(null);

  useClickOutside(
    modalRef, 
    () => setIsOpen(false),
    { enabled: isOpen } // Only listen for clicks when modal is open
  );

  return (
    <>
      <button onClick={() => setIsOpen(true)}>Open Modal</button>
      {isOpen && (
        <div className="overlay">
          <div className="modal" ref={modalRef}>
            <h2>Modal Title</h2>
            <p>Clicking outside this box will close it.</p>
          </div>
        </div>
      )}
    </>
  );
}
```

### 3. Multiple Refs & Custom Events (All Parameters)
You can pass an array of refs if you want to ignore clicks on multiple distinct elements, and you can specify exact event types to listen for.

```tsx
import { useState, useRef } from "react";
import { useClickOutside } from "react-hook-lab";

function ComplexMenu() {
  const [isOpen, setIsOpen] = useState(false);
  const menuRef = useRef<HTMLDivElement>(null);
  const buttonRef = useRef<HTMLButtonElement>(null);

  // Ignore clicks if they hit the menu OR the toggle button
  useClickOutside(
    [menuRef, buttonRef], 
    (event) => {
      console.log("Clicked outside both the button and the menu!", event);
      setIsOpen(false);
    },
    { 
      enabled: isOpen,
      events: ["mouseup", "touchend"] // Listen to custom event types
    }
  );

  return (
    <div>
      <button ref={buttonRef} onClick={() => setIsOpen(!isOpen)}>
        Toggle Menu
      </button>
      {isOpen && (
        <div ref={menuRef} className="menu-container">
          <p>This is the menu content.</p>
        </div>
      )}
    </div>
  );
}
```
