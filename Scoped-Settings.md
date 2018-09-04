## Recipe: Grid Specs Differ for Small and Large Screens

Declaring `@tidy` atrules inside a rule block will scope those settings to that rule only. This means we can easily specify different grid specs across screen sizes.

One caveat: When scoping `@tidy` settings based on screen size, be sure to re-declare the `tidy-*` property value in the media query or else the small-screen `calc()` functions will cascade through and space the columns incorrectly.

> In each of these examples, the small screen grid specifies `0.625rem` `gap` and `edge` values, while the `gap` and `edge` values change for the large screen grid.
>
> The `.container` element will span five columns on smaller screens, and on medium and larger screens will span four columns with a one-column left offset.

### CSS (modern browsers)

```css
:root {
	--columns: 12;
	--gap: 0.625rem;
	--edge: 0.625rem;
}

@media (min-width: 48rem) {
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

@media (min-width: 48rem) {
	.container {
		tidy-column: 1 / span 4;
	}
}
```

### Sass

```scss
@mixin tidy-small-screens {
	@tidy gap 1rem;
	@tidy edge 1.25rem;

	@content;
}

@tidy columns 12;
@tidy gap 0.625rem;
@tidy edge 0.625rem;
@tidy site-max 75rem;

.container {
	@include tidy-small-screens {
		tidy-span: 5;
	}

	@media (min-width: 48rem) {
		tidy-column: 1 / span 4;
	}
}
```

### CSS

```css
@tidy columns 12;
@tidy gap 0.625rem;
@tidy edge 0.625rem;
@tidy site-max 75rem;

.container {
	@tidy gap 1rem;
	@tidy edge 1.25rem;
	tidy-span: 5;
}

@media (min-width: 48rem) {
	.container {
		tidy-column: 1 / span 4;
	}
}
```
