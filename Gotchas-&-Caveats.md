## Spec changes
If the grid spec changes between small and large screens
* Use the `tidy-span` and `tidy-offset` _functions_ for smaller screens
* If the same layout/width is used for both small and large screens, be sure to redeclare the values using `tidy-span` and `tidy-offset-*` _properties_ in the breakpoint at which the grid spec changes

See the [Scoped-Settings](../Scoped-Settings) page for more.

## Offsetting an `nth-child`
Offsetting an element other than the first in the row requires the previous sibling have a `gap` margin applied in order to maintain alignment.

```css
@tidy gap 1rem;

.item {
	tidy-span: 3;
}

.item:first-child {
	/* without this, the nth-child would be 1rem too far left */
	margin-right: 1rem;
}

.item:nth-child(2) {
	tidy-offset-left: 2;
}
```

## Plugin order
Be sure to place `postcss-tidy-columns` after plugins that transform mixins and/or nested selectors.

`Mixins > Nested > Tidy Columns`