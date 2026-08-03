# `useBoolean`

Easily manage boolean state with dedicated `setTrue`, `setFalse`, and `toggle` methods, without having to manually pass callback functions in your components.

## Signature

```typescript
function useBoolean(initialValue: boolean): {
  value: boolean;
  setValue: (value: boolean) => void;
  setTrue: () => void;
  setFalse: () => void;
  toggle: () => void;
};
```

## Core Working

Under the hood, `useBoolean` is a simple wrapper around React's `useState`. 
It holds a primitive boolean value in state, and provides stable, memoized functions (using `useCallback` or static references) for common boolean operations:
- `setTrue` always invokes `setState(true)`.
- `setFalse` always invokes `setState(false)`.
- `toggle` invokes `setState(prev => !prev)`.

Because these methods are wrapped in `useCallback` or guaranteed to be stable, you can safely pass them down to highly optimized child components without triggering unnecessary re-renders.

## Example Usage

```tsx
import { useBoolean } from "react-hook-lab";

function Modal() {
  const { value: isOpen, setTrue: open, setFalse: close, toggle } = useBoolean(false);
  
  return (
    <div>
      <button onClick={open}>Open Modal</button>
      <button onClick={toggle}>Toggle Modal</button>
      
      {isOpen && (
        <div className="modal">
          <p>Hello World</p>
          <button onClick={close}>Close</button>
        </div>
      )}
    </div>
  );
}
```
