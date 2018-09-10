## Scoped Settings

Declaring `@tidy` at-rules inside a rule block will scope those settings to that rule only. This allows different grid specs to be declared across screen sizes.

*Tip*: When declaring an offset value in a rule with scoped settings, use the `tidy-offset()` function. See _Use-case: Tidy value will be overridden_ on the [Using `tidy-offset()` functions](Offset-Functions.md) page for more.

> In the following example, the site uses different grid specs for small screen than it does for larger screens. On small screens, the element will span eight columns and be offset by one column; on large screens, it will span four columns and maintain the one-column offset.

```css
@tidy columns 12;
@tidy gap 0.625rem;
@tidy edge 0.625rem;
@tidy site-max 75rem;

.container {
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
