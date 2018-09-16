## Container w/ Bleed
Used to ensure a `background-color` extends to the edges of an element.

```css
/* Assumes an `edge` value of 1.25rem */
.container-with-bleed {
	margin-right: auto;
	margin-left: auto;
	/* Extend the `span` values by 2x the `edge` value */
	width: calc(tidy-span(10) + 1.25rem * 2);
	max-width: calc(tidy-span-full(10) + 1.25rem * 2);
	/* Use padding to bring the inner width back to alignment with the grid */
	padding-left: 1.25rem;
	padding-right: 1.25rem;
}
```

## Full-width Container
Creates a fluid, full-width container.

```css
/* Assumes `columns` value of 12 */
.container {
	margin-right: auto;
	margin-left: auto;
	width: tidy-span(12);
	max-width: tidy-span-full(12);
}
```

## Full-bleed image

> In this example, the content spans full-width, minus edge spacing, on small and medium screens; for large screens, the content spans six columns with a four-column left-offset.
>
> The image is given a negative left-offset to pull it out of its container, with the `edge` value added in order to align properly with the edge of the site. The image's max-width is also increased by the 2x the edge value to keep it full-bleed.

```css
@tidy columns 12;
@tidy gap 1rem;
@tidy edge 1.25rem;
@tdy site-max 80rem;

.content {
	margin-left: auto;
	margin-right: auto;
	width: calc(100vw - 1.25rem * 2);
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
	margin-left: -1.25rem /* edge value */
}

@media (min-width: 64rem) {
	img {
		/* pull it to the left 4 columns + the `edge` value */
		margin-left: calc(tidy-offset(-4) - 1.25rem);
		max-width: calc(tidy-span-full(12) + 1.25rem * 2);
	}
}
```