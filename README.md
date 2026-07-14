# @mustafa_ayoubi/use-search

A lightweight React hook that debounces a value — ideal for search inputs and other fast-changing state.

## Installation

```bash
npm install @mustafa_ayoubi/use-search
```

**Peer dependency:** React 18 or later.

```bash
npm install react react-dom
```

## Usage

```tsx
import { useState } from 'react';
import { useSearch } from '@mustafa_ayoubi/use-search';

function SearchBox() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useSearch(query, 500);

  // Use debouncedQuery for API calls, filtering, etc.
  // It updates 500ms after the user stops typing.

  return (
    <input
      type="search"
      value={query}
      onChange={(e) => setQuery(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

## API

### `useSearch<T>(value: T, delay?: number): T`

| Parameter | Type     | Default | Description                                      |
| --------- | -------- | ------- | ------------------------------------------------ |
| `value`   | `T`      | —       | The value to debounce                            |
| `delay`   | `number` | `500`   | Debounce delay in milliseconds                   |

**Returns:** The debounced value. It updates after `delay` ms have passed without `value` changing.

## Development

```bash
npm install
npm run build
```

## License

MIT
