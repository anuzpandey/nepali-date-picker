# Quick Start Guide

Get started with Nepali Date Picker in 5 minutes.

## Installation

```bash
npm install @anuz-pandey/nepali-date-picker
```

## Basic Usage

### HTML

```html
<div style="position: relative;">
  <input type="text" id="date-picker" placeholder="Select a date">
</div>

<script src="path/to/nepali-date-picker.bundle.js"></script>
```

### JavaScript

```javascript
// Initialize the date picker
new NepaliDatePicker('#date-picker');

// Listen for date selection
document.getElementById('date-picker').addEventListener('change', (e) => {
  console.log('Selected date:', e.target.value);
});
```

That's it! You now have a working date picker.

## Common Configuration Options

```javascript
new NepaliDatePicker('#date-picker', {
  format: 'YYYY-MM-DD',        // Date format
  locale: 'np',                 // Language: 'np' or 'en'
  theme: 'flat',                // Theme: 'flat', 'soft', 'bordered'
  darkMode: false,              // Dark mode
  closeOnDateSelect: true,      // Close after selection
});
```

## Working with Events

### Native Events

```javascript
const input = document.getElementById('date-picker');

// Input event (fires on selection)
input.addEventListener('input', (e) => {
  console.log('Input changed:', e.target.value);
});

// Change event (fires on selection)
input.addEventListener('change', (e) => {
  console.log('Date changed:', e.target.value);
});
```

### Custom Event

```javascript
const input = document.getElementById('date-picker');

input.addEventListener('nepali-date-change', (e) => {
  const { date, dateObject, mode } = e.detail;
  console.log('Date:', date);
  console.log('Parsed:', dateObject);  // { year, month, date }
  console.log('Mode:', mode);          // 'basic' or 'multiple'
});
```

## Multiple Date Selection

```javascript
new NepaliDatePicker('#date-picker', {
  mode: 'multiple',
  selectedDatesFormat: 'comma'  // 'array', 'comma', 'json', or function
});

const input = document.getElementById('date-picker');
input.addEventListener('nepali-date-change', (e) => {
  const { selectedDates } = e.detail;
  console.log('Selected dates:', selectedDates);  // ['2082-01-15', '2082-02-20']
});
```

## Disable Dates

```javascript
new NepaliDatePicker('#date-picker', {
  disableDates: ['2082-01-15', '2082-01-20'],
  disableBeforeToday: true,
  disableAfterToday: false
});
```

## Min/Max Date Constraints

```javascript
new NepaliDatePicker('#date-picker', {
  minDate: '2082-01-01',
  maxDate: '2082-12-30'
});
```

## Framework Integration

In Vue, React, Svelte or any component framework, wrap the picker in a small
component that owns its lifecycle:

1. **Mount:** construct against the element from a ref (no id or selector needed).
2. **Value in:** pass the bound value down with `setDate()`. Setting the date the
   picker already has does nothing, so it is safe to call on every update.
3. **Value out:** listen for `nepali-date-change` (or the native `change`) on that element.
4. **Unmount:** call `destroy()`. It removes the calendar and every listener the picker added.

The examples use an inline calendar inside a `<div>`. For a popup on an
`<input>`, drop `inline: true` and attach to the input instead.

### Vue.js

```vue
<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import NepaliDatePicker from '@anuz-pandey/nepali-date-picker'

const model = defineModel()            // BS 'YYYY-MM-DD', or null
const el = ref()
let picker

onMounted(() => {
  picker = new NepaliDatePicker(el.value, { inline: true, locale: 'en' })
  picker.setDate(model.value ?? null)
  el.value.addEventListener('nepali-date-change', () => {
    model.value = picker.getDate()
  })
})

watch(model, value => picker?.setDate(value ?? null))
onBeforeUnmount(() => picker?.destroy())
</script>

<template>
  <div ref="el"></div>
</template>
```

### React

```jsx
import { useEffect, useRef } from 'react'
import NepaliDatePicker from '@anuz-pandey/nepali-date-picker'

function NepaliCalendar({ value, onChange }) {
  const el = useRef(null)
  const picker = useRef(null)
  const onChangeRef = useRef(onChange)
  onChangeRef.current = onChange

  useEffect(() => {
    const node = el.current
    const p = new NepaliDatePicker(node, { inline: true, locale: 'en' })
    const handle = () => onChangeRef.current(p.getDate())
    node.addEventListener('nepali-date-change', handle)
    picker.current = p
    return () => {
      node.removeEventListener('nepali-date-change', handle)
      p.destroy()
    }
  }, [])

  useEffect(() => {
    picker.current.setDate(value ?? null)
  }, [value])

  return <div ref={el} />
}
```

Options are read when the picker is constructed. To change one that has no
setter (`darkMode`, `locale`, ...), `destroy()` and construct again. `setMinDate()`
and `setMaxDate()` update a live picker.

## Next Steps

- [Full API Reference](./API.md) - All configuration options
- [Examples](./EXAMPLES.md) - More usage examples
- [Features](./FEATURES.md) - Feature roadmap
