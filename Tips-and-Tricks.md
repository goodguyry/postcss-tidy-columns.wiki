## Accounting for scrollbars in IE

In order to make `vw` set the correct width in IE, you'll need to set scrollbars to autohide:

```scss
body {
  -ms-overflow-style: -ms-autohiding-scrollbar;
}
```

## Spanning or offsetting by negative and/or fractional values

All of the properties and functions provided by this plugin accept negative and decimal numbers.

> In the following example, the element spans three and a half columns and has a negative offset of half a column.

```scss
.container {
  tidy-span: 3.5;
  tidy-offset-left: -0.5;
}
```

## Using option values in declarations

Option values can be used in declarations by passing an option name to the `tidy-var()` function. Supported argument values are `siteMax`, `edge`, and `gap`.

```css
div {
  width: calc(100vw - tidy-var(edge) * 2); /* width: calc(100vw - 1.25rem * 2) */
  padding: 0 tidy-var(gap); /* padding: 0 1rem; */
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

## Maintain total control over the output values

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

## Omit the last value in shorthand properties (DEPRECATED)

> This applies to version 0.3.4 and below.

If you don't need to declare a right offset, you can use both of the shorthand properties without their last value.

This makes declaring a left offset much more succinct...

```scss
tidy-offset: 1;

/* The above is identical to: */
tidy-offset-left: 1;
```

and makes declaring a span with a left offset cleaner as well.

```scss
tidy-column: 1 / span 3;

/* The above is identical to: */
tidy-span: 3;
tidy-offset: 1;
```
