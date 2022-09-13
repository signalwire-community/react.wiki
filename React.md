# React

Documentation for the [@signalwire-community/react](https://www.npmjs.com/package/@signalwire-community/react) package.

## Hooks

<!-- Sort in alphanumeric order -->

### useLayouts

Given an active RoomSession, maintains a list of all video layouts, the current layout, and a function to change between them.

```js
import { useLayouts } from "@signalwire-community/react";

function App({ roomSession }) {
  const { layouts, setLayout, currentLayout } = useLayouts(roomSession);

  setLayout({ name: layouts[0] })
}
```

### useMembers

...

## Components

...