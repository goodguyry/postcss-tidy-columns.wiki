- Prevent Unwanted Media Queries
- Using CSS Custom Properties
- Control Output with Tidy Functions
- Redeclare Declarations Across Specs with !tidy

### Prevent Unwanted Media Queries

The `tidy-offset-[left|right]` properties output a media query, which can complicate things if you plan to override the offset value.

One option is to only declare the `siteMax` within the `breakpoints` object.

```javascript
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
});
```

Another option is to use the `tidy-offset()` _functions_, which output only the `calc()` value. This makes them great for values you need to later override.

```scss
.container {
  margin-left: tidy-offset(3);
}

@media (min-width: 64rem) {
  .container {
    margin-left: 0;
  }
}
```

## Using CSS Custom Properties (modern browsers)

CSS Custom Properties are especially useful if you're needing to define multiple grid specs, or to easily override the option values, and are supported in `@tidy` rules with the following caveats:

1. Due to the nature of CSS Custom Properties, particularly the inability to use them in media query parmeters, a CSS Custom Property used as the `@tidy site-max` value will throw an error.

> In this example, the grid specs for small screens differs from that of the larger screen grid. Also, the `.three-col` element's number of columns is different. See the [Scoped Settings](Scoped-Settings) page for more.

```scss
:root {
  --columns: 12;
  --gap: 0.625rem;
  --edge: 0.625rem;
}

@media (min-width: 64rem) {
  :root {
    --gap: 1rem;
    --edge: 1.25rem;
  }
}

@tidy columns var(--columns);
@tidy gap var(--gap);
@tidy edge var(--edge);
@tidy site-max 75rem;

.container {
  tidy-span: 5;
}

@media (min-width: 64rem) {
  .container {
    tidy-column: 1 / span 4;
  }
}

.three-col {
  --columns: 3;
  tidy-span: 2;
}
```

## Control Output with Tidy Functions

In order to maintain complete control, use only the offset and span _functions_. They can be used in any property you see fit, and won't output anything unexpected, like additional properties and media queries.

Read more about these functions here:
* [Span Functions](Span-Functions)
* [Offset Functions](Offset-Functions)

It's also arguably easier to read and follow:

```scss
.container {
  width: tidy-span(4);
  max-width: tidy-span-full(4);
  margin-left: tidy-offset(2);
  padding: 0 tidy-offset(1);
}

@media (min-width: 90rem) {
  .container {
    margin-left: tidy-offset-full(2);
    padding: 0 tidy-offset-full(1);
  }
}
```

## Redeclare Declarations Across Specs with !tidy

## Spanning or offsetting by negative and/or fractional values

All of the properties and functions provided by this plugin accept negative and decimal numbers.

> In the following example, the element spans three and a half columns and has a negative offset of half a column.

```scss
.container {
  tidy-span: 3.5;
  tidy-offset-left: -0.5;
}
```

## Spanning or offsetting only a portion of a column

Here's another thing CSS Grid Layout can't do.

> In the following example, the element spans three and a half columns and is offset by one and a half columns.

```scss
.container {
  tidy-span: 3.5;
  tidy-offset: 1.5;
}
```
