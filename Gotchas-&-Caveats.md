## Accounting for scrollbars in IE

In order to make `vw` set the correct width in IE, you'll need to set scrollbars to autohide:

```scss
body {
  -ms-overflow-style: -ms-autohiding-scrollbar;
}
```

## Spec changes
If the grid spec changes between small and large screens
* Either:
  1. Use a breakpoint configuration and set the `siteMax` in the large breakpoint
  2. Use the `tidy-span` and `tidy-offset` _functions_ for smaller screens

If the same width or offset is used across configured breakpoints
* Either:
  1. Append the declaration with `!tidy`
  2. Redeclare the values in the breakpoint at which the grid spec changes

**Note**: When compiling from Sass, you're required to escape the `!` in the `!tidy` rule: `\!tidy`

See the [Scoped-Settings](Scoped-Settings) page for more.

## Offsetting an `nth-child`
Offsetting an element other than the first in the row requires the previous sibling have a `gap` margin applied in order to maintain alignment.

```scss
@tidy gap 1rem;

.item {
  tidy-span: 3;
}

.item:first-child {
  /* without this, the nth-child would be 1rem too far left */
  margin-right: tidy-var(gap);
}

.item:nth-child(2) {
  tidy-offset-left: 2;
}
```

## Plugin order
Be sure to place `postcss-tidy-columns` after plugins that transform mixins and/or nested selectors.

`Mixins > Nested > Tidy Columns`
