# Використання та демо

[Огляд](./README.md)

- [Unix формат](#unix)
- [Елемент форми](#form-control)
- [Активна вкладка](#active-tab)
- [Вимкнений стан](#disabled-state)
- [Керування роками](#years)
- [Керування вкладками](#tabs)
- [Видимість вкладок](#hide-tabs)
- [Як перекласти cron компонент?](#localization)
- [Виділення єлементів](#highlight-elements)
- [Вертикальні вкладки](#vertical-tabs)

<a id="unix"></a>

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

<a id="form-control"></a>

## Елемент форми

Компонент працює як звичайний елемент форми.

```tsx
import React, { useState, Fragment } from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => {
  const [cronValue, setCronValue] = useState('0,1,2 2/4 6/2 ? 2-7 SUN,MON 2019/1');

  return (
    <Fragment>
      <div className="py-2">
        <b>Cron Value: </b>
        <code>{cronValue}</code>
      </div>

      <ReQuartzCron
        value={cronValue}
        onChange={setCronValue}/>
    </Fragment>
  );
};
export default App;
```

<a id="active-tab"></a>

## Активна вкладка

Використовуй `activeTab` prop щоб вручну активувати потрібну вкладку. `onTabChange` prop дозволяє прослуховувати активацію вкладок. Unix cron працює тільки з наступними вкладками: `Tab.MINUTES`, `Tab.HOURS`, `Tab.MONTH`, `Tab.DAY`.

```tsx
import React, { useState } from 'react';
import { Tab, ReQuartzCron } from '@sbzen/re-cron';

const App = () => {
  const [activeTab, setActiveTab] = useState(Tab.MINUTES);

  return (
    <ReQuartzCron activeTab={activeTab} onTabChange={setActiveTab}/>

  );
};
export default App;
```

<a id="disabled-state"></a>

## Вимкнений стан

Використовуй `disabled` prop щоб контролювати стан компонента.

```tsx
import React, { useState, Fragment } from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => {
  const [disabled, setDisabled] = useState(false);

  return (
    <Fragment>
      <b>Disabled: </b>
      <code>{disabled ? 'true' : 'false'}</code>
      <br/>
      <button
        type="button"
        className="btn btn-sm btn-secondary"
        onClick={() => setDisabled(!disabled)}>
        Toggle state
      </button>

      <ReQuartzCron disabled={disabled}/>
    </Fragment>
  );
};
export default App;
```

<a id="years"></a>

## Керування роками

Використовуй `renderYearsFrom` та `renderYearsTo` props щоб встановити рік початку та кінцевий рік. `renderYearsFrom` візьме 2019 та `renderYearsTo` візьме 2098 як значення по замовчуванню.

Unix cron не працює з роками.

```tsx
import React from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => (
  <ReQuartzCron
    renderYearsFrom={2020}
    renderYearsTo={2119}/>
);
export default App;
```

<a id="tabs"></a>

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

<a id="hide-tabs"></a>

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

<a id="localization"></a>

## Як перекласти cron компонент?

Передай об'єкт перекладу в `localization` prop щоб перекласти тексти. Дивись приклад перекладу вкладки "Seconds" українською мовою.

```tsx
import React from 'react';
import { ReQuartzCron, CronLocalization } from '@sbzen/re-cron';

const localization: CronLocalization = {
  tabs: {
    seconds: 'Секунди'
  },
  quartz: {
    second: {
      every: {
        label: 'Кожна секунда'
      },
      increment: {
        label1: 'Кожні',
        label2: 'секунди, починаючи з секунди'
      },
      and: {
        label: 'Конкретна секунда (виберіть одну або кілька)'
      },
      range: {
        label1: 'Щосекунди між секундою',
        label2: 'і секундою'
      }
    }
  }
};

const App = () => (
  <ReQuartzCron localization={localization}/>

);
export default App;
```

<a id="highlight-elements"></a>

## Виділення єлементів

Давай виділемо "Specific second" секцію та опції "1" та "20"

```tsx
// App.tsx
import React from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

import './styles.scss';

const App = () => (
  <div className="my-cron">
    <ReQuartzCron/>
  </div>
);
export default App;
```

```scss
// styles.scss
.my-cron [tab-name="SECONDS"] {
  .c-and {
    border: 1px solid #ccc;
    padding: 1rem;
    border-radius: 5px;

    &-item[item-value="1"],
    &-item[item-value="20"] {
      .c-and-item-check {
        background-color: red;
        border-radius: 5px;
        color: #fff;
        padding-left: 1.5rem;
      }
    }
  }
}
```

<a id="vertical-tabs"></a>

## Вертикальні вкладки

Давай зробимо вертикальні вкладки

```tsx
// App.tsx
import React from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

import './styles.scss';

const App = () => (
  <div className="my-vertical-cron">
    <ReQuartzCron/>
  </div>
);
export default App;
```

```scss
// styles.scss
.my-vertical-cron .c-host {
  display: flex;
  flex-direction: row;

  .c-tabs {
    flex-direction: column;
    border: 0;
    border-right: 1px solid #ccc;

    .c-tab {
      text-align: left;
      border: 0;
      border-radius: 0;
    }
  }

  .c-tab-content {
    padding-top: .5rem;
    padding-left: 1rem;
  }
}
```
