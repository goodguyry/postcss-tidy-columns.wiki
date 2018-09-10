## Breaking out of a CSS Grid Layout child

When using CSS Grid Layout, only the direct descendants of the grid container have access to the grid. As such, it can be complicated to maintain alignment when using a negative offset to break-out a grid item's child. Use a negative `tidy-offset` value to accomplish this.

> In the following example, the `.breakout` element is moved one column to the left, but will maintain alignment with the grid container (effectively mimicking `grid-column: 2 / span 3`).

```css
@tidy columns 12;
@tidy gap 1.25rem;
@tidy edge 1rem;

.container {
	display: grid;
	grid-template-columns: repeat(12, 1fr);
	grid-gap: 1.25rem;
	width: calc(100vw - (1rem * 2));
}

.grid-item {
	grid-column: 3 / span 6;
}

.grid-item .breakout {
	/*
	 * This could also be written as: 
	 * tidy-column: -1 / span 3; 
	 */
	tidy-span: 3;
	tidy-offset-left: -1;
}
```

## Spanning or offsetting only a portion of a column

Here's another thing CSS Grid Layout can't do.

> In the following example, the element spans three and a half columns and is offset by one and a half columns.

```css
.container {
	tidy-span: 3.5;
	tidy-offset: 1.5;
}
```
