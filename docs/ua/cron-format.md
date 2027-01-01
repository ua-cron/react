# Cron формат

[Огляд](./README.md)

Ця бібліотека підтримує quartz та unix cron формати.

- [Quartz формат](#quartz-cron)
- [Unix формат](#unix-cron)

Поля Quartz: секунди, хвилини, години, день місяця, місяць, день тижня, необов’язковий рік. Поля Unix: хвилини, години, день місяця, місяць, день тижня.

<a id="quartz-cron"></a>

## Quartz формат

Для роботи з quartz cron форматом використовуй ReQuartzCron компонент.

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

## Unix формат

Для роботи з unix cron форматом використовуй ReUnixCron компонент.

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
