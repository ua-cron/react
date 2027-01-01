# Visibility props

[Overview](../README.md)

There are several props to control elements visibility.

- [Tabs managing](#tabs-managing)
- [Tabs visibility](#tabs-visibility)

<a id="tabs-managing"></a>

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

<a id="tabs-visibility"></a>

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
