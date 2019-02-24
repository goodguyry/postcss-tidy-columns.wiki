## Using `tidy-span()` functions

The span value is set in column/gap pairs in which the number of gaps if one fewer than the number of columns (n columns + n-1 gaps). For instance, an span value of `2` will be equal to two columns and one gap.

As such, the span value is only really useful with `width` and `max-width` properties.

### Fluid vs. static values

Unlike the `tidy-span` _property_, the `tidy-span()` functions only output one value:
* `tidy-span()` outputs the fluid value
* `tidy-span-full()` outputs the static value

Be sure to use the function most appropriate for your use-case.

### Use-case: Increase or decrease the span value

Sometimes designers just do what they want, regardless of the grid specs they're using. In such cases, use the `tidy-span()` function inside a `calc()` function to increase or decrease the span value.

> In the following example, the span value is increased by `2rem`.

```scss
.container {
	width: calc(tidy-span(2) + 2rem);
	max-width: calc(tidy-span-full(2) + 2rem);
}
```
