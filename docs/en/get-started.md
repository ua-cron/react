# Get Started

[Overview](./README.md)

Re-Cron provides React components for creating and editing Quartz and Unix cron expressions.

## Installation

```bash
npm install @sbzen/re-cron
# or
yarn add @sbzen/re-cron
```

Load Bootstrap 4 CSS to use the default styling.

## Display the cron component

```tsx
import React from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => (
  <ReQuartzCron/>

);
export default App;
```

Use `ReUnixCron` for Unix expressions. `ReCron` is an alias for `ReQuartzCron`.

## Next steps

- [Usage & Demo](usage-demo.md)
- [API reference](api-reference.md)
