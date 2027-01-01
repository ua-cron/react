# Початок роботи

[Огляд](./README.md)

Re-Cron — компоненти React для створення та редагування cron-виразів у форматах Quartz і Unix.

## Встановлення

```bash
npm install @sbzen/re-cron
# або
yarn add @sbzen/re-cron
```

Для стандартного оформлення підключи CSS із Bootstrap 4.

## Додай компонент до проєкту

```tsx
import React from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => (
  <ReQuartzCron/>

);
export default App;
```

Для Unix використовуй `ReUnixCron`. `ReCron` — псевдонім `ReQuartzCron`.

## Наступні кроки

- [Використання та демо](usage-demo.md)
- [API документація](api-reference.md)
