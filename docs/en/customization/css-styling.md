# CSS styling

[Overview](../README.md)

The components use Bootstrap 4 classes. You can apply your own styles in a separate stylesheet.

- [Some corrections](#some-corrections)
- [Whole redesign](#whole-redesign)

<a id="some-corrections"></a>

## Some corrections

Add rules for the component’s classes to your global `styles.scss` file.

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

<a id="whole-redesign"></a>

## Whole redesign

The template uses the bootstrap 4 css classes without any custom styling or overriding. To customize the ui by yourself you need to use the `cssClassPrefix` prop and pass the class prefix. The prefix will be used in css classes generating, for example you passed `cssClassPrefix="my-"` as a result the bootstrap class will be transformed from `form-group` to `my-form-group`.

```tsx
// App.tsx
import React from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

import './styles.scss';

const App = () => (
  <ReQuartzCron cssClassPrefix="my-"/>

);
export default App;
```

```scss
// styles.scss
$prefix: '.my';

#{$prefix}-row {
  overflow: hidden;

  #{$prefix}-col-1 {
    width: calc(100% / 12);
    float: left;
  }

  #{$prefix}-col-2 {
    width: calc(100% / 6);
    float: left;
  }
}

#{$prefix}-form-inline {
  display: flex;
  flex-direction: row;
}

#{$prefix}-form-control {
  margin: 0 .2rem;
}

#{$prefix}-form-check-label {
  padding-left: .4rem;
}
```
