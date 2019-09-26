- Common Recipes
  - Prevent Unwanted Media Queries
  - Use the tidy-offset value in non-margin properties
  - Increase or decrease the tidy-columns value
  - Scope Settings to a Rule
  - Use Configuration Values in Declarations
- Use-Cases
  - Full-width Container
  - Container w/ Bleed
  - Full-width Image
  - Break Out of CSS Grid

## Common Recipes

### Prevent Unwanted Media Queries

The `tidy-offset-[left|right]` _properties_ output a media query, which can complicate things if you plan to override the offset value.

The `tidy-offset()` _functions_ output only the `calc()` value, which makes them useful for values you need to later override.

> In the following example, the container will be offset three column/gap pairs for small screens, with no offset for medium and larger screens. Using the `tidy-offset()` function means there will be no media query output to interfere with the cascade.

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

### Use the tidy-offset value in non-margin properties

The `tidy-offset()` functions are great for use in margin, padding, or positioning properties to maintain alignment.

The caveat being that, because the `tidy-offset()` functions only output the fluid value, it's necessary to declare the static offset value at the site's full-width.

> In the following example, the element will be positioned two column/gap pairs from the right edge, with padding equal to one column/gap pair.

```scss
.container {
  padding: 0 tidy-offset(1);
  position: absolute;
  right: tidy-offset(2);
  top: 0;
}

/* Site becomes static width at 90rem */
@media (min-width: 90rem) {
  .container {
    padding: 0 tidy-offset-full(1);
    right: tidy-offset-full(2);
  }
}
```

### Increase or decrease the tidy-columns value

Sometimes designers just do what they want, regardless of the grid specs they're using. In such cases, use the `tidy-offset()` function inside a `calc()` function to increase or decrease the offset value.

> In the following example, the offset value is increased by `2rem`.

```scss
.container {
  margin-left: calc(tidy-offset(2) + 2rem);
}

/* Site becomes static width at 90rem */
@media (min-width: 90rem) {
  .container {
    margin-left: calc(tidy-offset-full(2) + 2rem);
  }
}
```

### Scope Settings to a Rule

Many times it's necesary to configure different Layout settings across screen-sizes. There are two ways to accomplish this with Tidy Columns: declaring `breakpoints` in the plugin configuration, or using `@tidy` at-rules in the CSS.

Declaring `@tidy` at-rules inside a rule block will scope those settings to that rule only.

**Tip**: When declaring an offset value in a rule with scoped settings, use the `tidy-offset()` function. See _Use-case: Tidy value will be overridden_ on the [Using `tidy-offset()` functions](Offset-Functions) page for more.

> In the following example, the site uses different Layout specs for small screens than it does for larger screens, with the `@tidy` rules within the block overriding those declared globally.

```scss
/* Global settings */
@tidy columns 12;
@tidy gap 0.625rem;
@tidy edge 0.625rem;
@tidy site-max 75rem;

.container {
  /* Scoped to this rule only */
  @tidy gap 1rem;
  @tidy edge 1.25rem;
  tidy-span: 8;
  margin-left: tidy-offset(1);
}

@media (min-width: 64rem) {
  .container {
    tidy-column: 1 / span 4;
  }
}
```

### Use Configuration Values in Declarations

Configuration values can be used in declarations by passing an option name to the `tidy-var()` function.

```css
div {
  width: calc(100vw - tidy-var(edge) * 2); /* width: calc(100vw - 1.25rem * 2) */
  padding: 0 tidy-var(gap); /* padding: 0 1rem; */
}
```

## Use-Cases

### Full-width Container
Creates a fluid, full-width container.

```scss
.container {
  margin-right: auto;
  margin-left: auto;
  tidy-span: tidy-var(columns) !tidy;
}
```

### Container w/ Background Bleed
Extends the width of a container by adding in the `edge` value on each side, then replacing them with padding.

> In this example, the container should be 10 columns wide, with a background color that should bleed to the edge of the container.

```scss
.container-with-bleed {
  box-sizing: border-box;
  margin-right: auto;
  margin-left: auto;
  /* Add the edges back, multiplied by 2x to account for both sides */
  width: calc(tidy-span(10) + tidy-var(edge) * 2);
  max-width: calc(tidy-span-full(10) + tidy-var(edge) * 2);
  /* Use padding to bring the inner width back to alignment with the grid */
  padding-left: tidy-var(edge);
  padding-right: tidy-var(edge);
}
```

### Full-width image

> In this example, the content spans full-width, minus edge spacing, on small and medium screens; for large screens, the content spans six columns with a four-column left-offset.
>
> The image is given a negative left-offset to pull it out of its container, with the `edge` value added in order to align properly with the edge of the site. The image's max-width is also increased by the 2x the edge value to keep it full-bleed.

```scss
@tidy columns 12;
@tidy gap 1rem;
@tidy edge 1.25rem;
@tdy site-max 80rem;

.content {
  margin-left: auto;
  margin-right: auto;
  width: calc(100vw - tidy-var(edge) * 2);
}

@media (min-width: 1024px) {
  .content {
    tidy-span: 6;
    tidy-offset-left: 4;
  }
}

.img {
  position: relative;
  width: 100vw;
  margin-left: -tidy-var(edge) /* negated edge value */
}

@media (min-width: 64rem) {
  img {
    /* pull it to the left 4 columns + the `edge` value */
    margin-left: calc(tidy-offset(-4) - tidy-var(edge));
    max-width: calc(tidy-span-full(12) + tidy-var(edge) * 2);
  }
}
```

### Breaking out of a CSS Grid Layout child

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
