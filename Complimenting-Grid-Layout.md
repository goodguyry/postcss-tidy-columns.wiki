## Breaking out of a CSS Grid Layout child

When using CSS Grid Layout, only the direct descendants of the grid container have access to the grid. As such, it can be complicated to maintain alignment with the outside grid items.

> In the following example, the `.breakout` element spans three columns of the grid container's grid, and is moved one column to the left of its parent element, but will maintain alignment with the outside grid items (effectively mimicking `grid-column: 2 / span 3`).

```scss
@tidy columns 12;
@tidy gap 1.25rem;
@tidy edge 1rem;

.container {
  display: grid;
  grid-template-columns: repeat(tidy-var(columns), 1fr);
  grid-gap: tidy-var(gap);
  width: calc(100vw - (tidy-var(edge) * 2));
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

```scss
.container {
  tidy-span: 3.5;
  tidy-offset: 1.5;
}
```
