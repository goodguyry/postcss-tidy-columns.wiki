Many times it's necesary to configure different grid settings across screen-sizes. There are two ways to accomplish this with Tidy Columns: using `options.breakpoints` in the plugin configuration, or using `@tidy` at-rules in the CSS.

## Using `options.breakpoints`

Use the `breakpoints` array to configure a grid spec that changes across breakpoints.

The root configuration will merge into the breakpoint configurations, with each breakpoint's configuration overriding any changed options. Each breakpoint configuration will also cascade through to the next larger breakpoint configuration.

> In the following example, the configuration options will apply based on the CSS declaration's `@media` parent, or lack thereof.
>
> If a CSS declaration is within a `@media` block of at least `'48rem'` up to `'63.9999rem'`, the first `breakpoints` object will be used, which will use the root options but change the grid `column` count to `12` and increase the `gap` to `'1rem'`.
>
> If a CSS declaration is within a `'64rem'` or larger `@media` block, the second `breakpoints` object will be used, which uses the values from the root and first `breakpoints` object, but increases the `edge` value to `'1.25rem'` and sets the `siteMax` to `'90rem'`.

```js
require('postcss-tidy-columns')({
	columns: 9,
	edge: '1rem',
	gap: '0.625rem',
	breakpoints: [
		{
			breakpoint: '48rem',
			columns: 12,
			gap: '1rem'
		},
		{
			breakpoint: '64rem',
			edge: '1.25rem',
			siteMax: '90rem'
		}
	]
});
```

**Caveats**

- Each `breakpoint` property value must be based on a `min-width` breakpoint.
- The `breakpoint` property values must all use the same units as the other breakpoint property values.
- The `@media` declarations in the CSS must use the same units as those declared in the `breakpoint` properties.
- If there is more than one match from the CSS, the plugin will fall back to the root options.
	- For example, in the above configuration, a media query with `(min-width: 48rem) and (max-width: 90rem)` would match two breakpoint configs and thus use neither.

## Using `@tidy` at-rules

Declaring `@tidy` at-rules inside a rule block will scope those settings to that rule only.

**Tip**: When declaring an offset value in a rule with scoped settings, use the `tidy-offset()` function. See _Use-case: Tidy value will be overridden_ on the [Using `tidy-offset()` functions](Offset-Functions) page for more.

> In the following example, the site uses different grid specs for small screens than it does for larger screens. On small screens, the element will span eight columns and be offset by one column; on large screens, it will span four columns and maintain the one-column offset.

```scss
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
