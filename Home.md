## Getting Started With PostCSS Tidy Columns

Demo page: https://goodguyry.github.io/postcss-tidy-columns/

### Install

```shell
npm install postcss-tidy-columns
```

### Grid Setup

There are two ways to define the Tidy grid values:

**Option 1.** Pass grid settings in JavaScript via the plugin options

```js
/* postcss.config.js */

const tidyColumns = require('postcss-tidy-columns');

plugins: [
  tidyColumns({
    columns: 8,
    gap: '0.625rem',
    edge: '1.25rem',
    breakpoints: {
      '64rem': {
        columns: 12,
        siteMax: '90rem',
        gap: '1.25rem',
        edge: '1.5rem',
      },
    },
  }),
];
```

**Option 2.** Declare `@tidy` rules in your CSS/Sass file.

```scss
/* index.css */

@tidy columns 12;
@tidy siteMax 90rem;
@tidy gap 1.25rem;
@tidy edge 1.5rem;
```

**Note**: Passing JS values directly to the plugin allows for declaring 
breakpoint configurations.

#### Finding the config values

##### Zeplin
1. Click outside the design, in the art board area.
2. Notice the Grid section in the sidebar.
3. The `columns` value is the _# of Columns_.
4. The `gap` value is the dark colored portion of the Grid (`20px` in the screenshot below).
5. The `edge` value is the actual width of the design minus the _Total Width_ value here, divided by two. Or by simply measuring with a tool like [PixelSnap](https://getpixelsnap.com/) or [Linear](https://linear.theuxshop.com/).
6. The `siteMax` value is the `edge` value multiplied by 2 plus the _Total Width_ field (or simply the full-width of the design).


![Zeplin Grid UI](images/zeplin-grid.png)

##### Invision
1. Click outside the design, in the art board area.
2. Notice the Grid section in the sidebar.
3. The `columns` value is in the _Columns_ field.
4. The `gap` value is in the _Gutter width_ field.
5. The `edge` value is calculated by subtracting the  _Offset_ value from the _Total Width_ value, then subtracting the result from the _Width_ value (at the top of the sidebar). Or by simply measuring with a tool like [PixelSnap](https://getpixelsnap.com/) or [Linear](https://linear.theuxshop.com/).
6. The `siteMax` value is the _Width_ value (at the top of the sidebar).

![Invision Grid UI](images/invision-grid.png)

##### Sketch

In the View toolbar drop down, notice the _Layout Settings..._ option.

![Sketch View dropdown](images/sketch-view.png)

That option opens the Layout settings.
1. The `columns` value is the _Number of Columns_ field.
2. The `gap` value is the _Gutter Width_ field.
3. The `edge` value is the `Offset` field.
4. The `siteMax` value is the _Offset_ field multiplied by 2 plus the _Total Width_ field (or simply the full-width of the design).

![Sketch Layout settings](images/sketch-layout.png)
