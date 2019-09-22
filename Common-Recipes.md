## Container w/ Bleed
Used to ensure a `background-color` extends to the edges of an element by adding in the `edge` value on each side, then replacing them with padding.

> In this example, the container should be 10 columns wide, with a background color that should bleed to the edge of the container.

```scss
.container-with-bleed {
  box-sizing: border-box;
  margin-right: auto;
  margin-left: auto;
  /* Extend the `span` values by 2x the `edge` value */
  width: calc(tidy-span(10) + tidy-var(edge) * 2);
  max-width: calc(tidy-span-full(10) + tidy-var(edge) * 2);
  /* Use padding to bring the inner width back to alignment with the grid */
  padding-left: tidy-var(edge);
  padding-right: tidy-var(edge);
}
```

## Full-width Container
Creates a fluid, full-width container.

```scss
.container {
  margin-right: auto;
  margin-left: auto;
  tidy-span: tidy-var(columns);
}

@media (min-width: 1024px) {
  .container {
    tidy-span: tidy-var(columns);
  }
}
```

## Full-bleed image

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
