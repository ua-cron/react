# Usage & Demo

[Overview](./README.md)

- [Unix cron](#unix)
- [Form control](#form-control)
- [Active tab](#active-tab)
- [Disabled state](#disabled-state)
- [Years managing](#years)
- [Tabs managing](#tabs)
- [Tabs visibility](#hide-tabs)
- [How to translate the cron component?](#localization)
- [Highlight elements](#highlight-elements)
- [Vertical tabs](#vertical-tabs)

<a id="unix"></a>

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

<a id="form-control"></a>

## Form control

The cron component works as a simple form control.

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

## Active tab

Use `activeTab` prop to manually activate tab you want. `onTabChange` prop allows you to listen tabs activation. Unix cron supports next tabs: `Tab.MINUTES`, `Tab.HOURS`, `Tab.MONTH`, `Tab.DAY`.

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

## Disabled state

Use `disabled` prop to control component's state.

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

## Years managing

Use `renderYearsFrom` and `renderYearsTo` props to specify start and end years. `renderYearsFrom` takes 2019 and `renderYearsTo` takes 2098 as values by default.

Unix cron doesn't support years.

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

## Tabs managing

Use `tabs` prop to pass tabs you want to show. The order of the tabs depends on the order of the tab list you specify.

**Available quartz values:** `Tab.SECONDS, Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH, Tab.YEAR`

**Available unix values:** `Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH`

```tsx
import React from 'react';
import { ReQuartzCron, Tab } from '@sbzen/re-cron';

const App = () => (
  <ReQuartzCron tabs={[Tab.MINUTES, Tab.HOURS]}/>

);
export default App;
```

<a id="hide-tabs"></a>

## Tabs visibility

Use `hideTabs` prop to hide tab buttons.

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

## How to translate the cron component?

Pass localization object to `localization` prop to have translated texts. See this example of the translation of the "Seconds" tab into Ukrainian.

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

## Highlight elements

Let's highlight "Specific second" section and options "1" and "20"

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

## Vertical tabs

Let's make a vertical tabs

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
