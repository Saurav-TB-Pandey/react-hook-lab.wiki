# `useToggle`

Toggle between two generic values of any type (not just booleans).

## Signature

```typescript
function useToggle<T, U>(
  defaultValue: T,
  reverseValue: U
): {
  value: T | U;
  toggle: () => void;
  set: (value: T | U) => void;
};
```

## Core Working

1. Initializes a standard `useState` holding the `defaultValue`.
2. Provides a `toggle` method which checks the current state. If the current state strictly equals the `defaultValue`, it switches it to the `reverseValue`, and vice versa. 
3. Provides a stable `set` method if you need to manually force the state to one of the two values.
4. Useful for things like theme switching (`"light"` vs `"dark"`) or layouts (`"grid"` vs `"list"`).

## Example Usage

```tsx
import { useToggle } from "react-hook-lab";

function Mode() {
  const { value: mode, toggle: toggleMode } = useToggle("light", "dark");
  
  return (
    <div className={`theme-${mode}`}>
      <button onClick={toggleMode}>
        Switch to {mode === "light" ? "Dark" : "Light"} Mode
      </button>
    </div>
  );
}
```
