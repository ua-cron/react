# Quartz/Unix Cron Component - React

> **This project is no longer maintained.**

[React](https://reactjs.org/) cron widget built from the ground up using only [Bootstrap 4](https://getbootstrap.com/) CSS.


## Getting Started

This is an open source project that builds a cron builder component for React applications.
It supports Quartz/Unix cron string formats for both input and output.
Inspired by this [non-react](https://www.freeformatter.com/cron-expression-generator-quartz.html) implementation.

## Installation
You can use either the npm or yarn command-line tool to install packages.
```
npm install --save @sbzen/re-cron
```

## Display the cron component
Import and add the cron component into your jsx/tsx.

```tsx
import React, { useState } from 'react';
import { ReQuartzCron } from '@sbzen/re-cron';

const App = () => {
  const [value, setValue] = useState('2,0,4,3,1 0/1 3/2 ? * 4/5 *');

  return (
    <ReQuartzCron
      value={value}
      onChange={setValue}/>
  );
};
export default App;
```

## Docs

- [English documentation](docs/en/README.md)
- [Ukrainian documentation](docs/ua/README.md)

## Compatibility
The only two required dependencies are React and cron-core.
The Bootstrap CSS is optional as you can use this component with your own styling.
Here is the versions compatibility list:

| Re Cron          |    React    |  Bootstrap CSS |
| -------------    | ------------- | -------------- |
| 0.0.1            | 16.x.x         | 4.x.x          |
| 2.0.0            | 17.x.x         | 4.x.x          |
