# Параметри відображення

[Огляд](../README.md)

Кілька props для керуванням відображення елементів.

- [Керування вкладками](#tabs-managing)
- [Видимість вкладок](#tabs-visibility)

<a id="tabs-managing"></a>

## Керування вкладками

Використовуй `tabs` prop щоб передати вкладки які хочеш відобразити. Порядок вкладок залежить від вказаного тобою порядку.

**Доступні quartz значення:** `Tab.SECONDS, Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH, Tab.YEAR`

**Доступні unix значення:** `Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH`

```tsx
import React from 'react';
import { ReQuartzCron, Tab } from '@sbzen/re-cron';

const App = () => (
  <ReQuartzCron tabs={[Tab.MINUTES, Tab.HOURS]}/>

);
export default App;
```

<a id="tabs-visibility"></a>

## Видимість вкладок

Використовуй `hideTabs` prop щоб сховати вкладки.

```tsx
import React, { useState, Fragment } from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => {
  const [tabsVisibility, setTabsVisibility] = useState(true);

  return (
    <Fragment>
      <button
        className="btn btn-primary"
        type="button"
        onClick={() => setTabsVisibility(!tabsVisibility)}>
        Toggle
      </button>

      <ReQuartzCron hideTabs={tabsVisibility}/>
    </Fragment>
  );
};
export default App;
```
