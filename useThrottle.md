# `useThrottle`

Throttles a state value so that it updates at most once every specified number of milliseconds. Useful for handling rapid events like scrolling, resizing, or continuous dragging.

## Usage Examples

### Basic (Minimum Parameters)
The simplest possible implementation.

```tsx
import { useState, useEffect } from 'react';
import { useThrottle } from 'react-hook-lab';

function BasicThrottle() {
  const [scrollY, setScrollY] = useState(0);
  const throttledScroll = useThrottle(scrollY);

  useEffect(() => {
    const handleScroll = () => setScrollY(window.scrollY);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  return <div>Throttled Scroll Position (max every 300ms): {throttledScroll}px</div>;
}
```

### Common (Standard Usage)
Customizing the delay for a continuous input slider.

```tsx
import { useState, useEffect } from 'react';
import { useThrottle } from 'react-hook-lab';

function ColorSlider() {
  const [hue, setHue] = useState(0);
  const throttledHue = useThrottle(hue, 100); // Update max 10 times a second

  useEffect(() => {
    // Expensive DOM or canvas operation using throttledHue
    document.body.style.backgroundColor = `hsl(${throttledHue}, 100%, 50%)`;
  }, [throttledHue]);

  return (
    <input 
      type="range" min="0" max="360" 
      value={hue} 
      onChange={e => setHue(Number(e.target.value))} 
    />
  );
}
```

### Advanced (All Parameters)
An exhaustive example configuring `leading` and `trailing` execution options.

```tsx
import { useState } from 'react';
import { useThrottle } from 'react-hook-lab';

function AdvancedThrottle() {
  const [mousePos, setMousePos] = useState({ x: 0, y: 0 });
  
  const throttledPos = useThrottle(
    mousePos, 
    500, 
    {
      leading: false, // Disables the explicit first-effect branch; see the timing limitation below
      trailing: true  // DO update one final time after movement stops to catch the final resting position
    }
  );

  return (
    <div 
      onMouseMove={e => setMousePos({ x: e.clientX, y: e.clientY })}
      style={{ height: '300px', background: '#eee' }}
    >
      <p>Raw: {mousePos.x}, {mousePos.y}</p>
      <p>Throttled: {throttledPos.x}, {throttledPos.y}</p>
    </div>
  );
}
```

## API Reference

### Parameters

- `value` **(Required)**
  - Type: `T`
  - Description: The rapid-changing value to throttle.
- `delay`
  - Type: `number`
  - Default: `300`
  - Description: The throttle window in milliseconds. The value will update maximally once per window.
- `options`
  - Type: `UseThrottleOptions`
  - Default: `{}`
  - Description: Configuration object.
    - `leading`: (`boolean`, default: `true`) Selects the explicit first-effect update branch. The initial value is always returned immediately; false does not defer the first effect when its elapsed-time window has already expired.
    - `trailing`: (`boolean`, default: `true`) If true, the value updates one final time after the delay window ends to ensure it captures the absolute latest state.

### Return Object

Returns `T`:
- The throttled value.
