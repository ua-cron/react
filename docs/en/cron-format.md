# Cron Format

[Overview](./README.md)

This library supports quartz and unix cron expressions.

- [Quartz cron](#quartz-cron)
- [Unix cron](#unix-cron)

Quartz fields are seconds, minutes, hours, day of month, month, day of week, and an optional year. Unix fields are minutes, hours, day of month, month, and day of week.

<a id="quartz-cron"></a>

## Quartz cron

There is ReQuartzCron component to work with quartz cron format.

```tsx
import React, { useState } from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => {
  const [value, setValue] = useState('0 22 * ? */3 MON *');

  return (
    <ReQuartzCron
      value={value}
      onChange={setValue}/>
  );
};
export default App;
```

<a id="unix-cron"></a>

## Unix cron

There is ReUnixCron component to work with unix cron format.

```tsx
import React, { useState } from 'react';
import { ReUnixCron } from '@sbzen/re-cron';

const App = () => {
  const [value, setValue] = useState('5 0 * JAN *');

  return (
    <ReUnixCron
      value={value}
      onChange={setValue}/>
  );
};
export default App;
```
