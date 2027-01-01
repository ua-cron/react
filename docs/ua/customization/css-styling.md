# CSS стилізація

[Огляд](../README.md)

Компоненти використовують класи Bootstrap 4. Для власного оформлення можна підключити окрему таблицю стилів.

- [Деякі корекції](#some-corrections)
- [Повний редизайн](#whole-redesign)

<a id="some-corrections"></a>

## Деякі корекції

Додай власні правила для класів компонента у глобальний файл `styles.scss`.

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

<a id="whole-redesign"></a>

## Повний редизайн

Компонент використовує bootstrap 4 css classes без будь-яких додаткових стилів або замін. Щоб самостійно налаштувати інтерфейс використовуй `cssClassPrefix` prop та передай css class префікс. Префікс буде використаний при генерації css classes, наприклад ти передав `cssClassPrefix="my-"` та як результат bootstrap class буде трансформований з `form-group` в `my-form-group`.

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
