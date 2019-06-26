## Spec changes
If the grid spec changes between small and large screens
* Either:
  1. Use the `tidy-span` and `tidy-offset` _functions_ for smaller screens
  2. Use a breakpoint configuration and set the `siteMax` in the large breakpoint
* If the same layout/width is used for both small and large screens, be sure to redeclare the values using `tidy-span` and `tidy-offset-*` _properties_ in the breakpoint at which the grid spec changes

See the [Scoped-Settings](../Scoped-Settings) page for more.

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
