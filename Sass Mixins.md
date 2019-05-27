## Apply the same `tidy-` property across breakpoints

One may find that an element spans the same number of columns across breakpoints.
The following mixin will take `@content` and apply it across breakpoints.

```scss
/**
 * Ensures a tidy-columns property applies to all screen sizes.
 */
@mixin keep-tidy {
  @content;

  // Update to match the breakpoint in your config.
  @media (min-width: 1024px) {
    @content;
  }
}
```

## Content-width container

This mixin uses the `tidy-keep` mixin (above) to maintain a content-width 
container. The trick here is using `tidy-var(columns)`, which will use the
`columns` option from the appropriate config, without needing to explicitly 
specify the value.

```scss
/**
 * Content-width container.
 */
@mixin container {
  @include keep-tidy {
    tidy-span: tidy-var(columns);
  }
  margin-left: auto;
  margin-right: auto;
}
```
