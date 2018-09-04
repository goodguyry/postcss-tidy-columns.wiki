## Getting Started With PostCSS Tidy Columns

### Install

```shell
npm install postcss-tidy-columns
```

### Grid Setup

Either pass grid settings in JavaScript via the plugin options or in your CSS/Sass file using custom `@tidy` at-rules.

```js
/* postcss.config.js */

const tidyColumns = require('postcss-tidy-columns');

plugins: [
	tidyColumns({
		columns: 12,
		siteMax: '90rem',
		gap: '1.25rem',
		edge: '1.5rem',
    }),
],
```

```css
/* index.css */

@tidy columns 12;
@tidy siteMax 90rem;
@tidy gap 1.25rem;
@tidy edge 1.5rem;
```
