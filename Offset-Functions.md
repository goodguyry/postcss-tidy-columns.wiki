## Using `tidy-offset()` functions

The offset value is set in column/gap pairs. For instance, an offset value of `2` will be equal to two columns and two gaps.

### Fluid vs. static values

Unlike the `tidy-offset-[left|right]` _properties_, the `tidy-offset()` functions only output one value:
* `tidy-offset()` outputs the fluid value
* `tidy-offset-full()` outputs the static value

Be sure to use the function most appropriate for your use-case. Typically, this means using `tidy-offset-full()` for the breakpoint at which the site becomes static width.

### Use-case: Tidy value will be overridden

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

### Use-case: Use the Tidy offset value in non-margin properties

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

### Use-case: Increase or decrease the offset value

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
