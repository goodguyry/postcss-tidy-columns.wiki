- IE Scrollbar Fix
- Redeclare Declarations Across Specs
- Breakpoints Caveats
- Offsetting an nth child

## Accounting for scrollbars in IE

In order to make `vw` set the correct width in IE, you'll need to set scrollbars to autohide:

```scss
body {
  -ms-overflow-style: -ms-autohiding-scrollbar;
}
```

## Spec changes

If the grid spec changes between small and large screens
* Either:
  1. Use a breakpoint configuration and set the `siteMax` in the large breakpoint
  2. Use the `tidy-span` and `tidy-offset` _functions_ for smaller screens

If the same width or offset is used across configured breakpoints
* Either:
  1. Append the declaration with `!tidy`
  2. Redeclare the values in the breakpoint at which the grid spec changes

**Note**: When compiling from Sass, you're required to escape the `!` in the `!tidy` rule: `\!tidy`

See the [Scoped-Settings](Scoped-Settings) page for more.

## Compiling from Sass

Escape `\!tidy`

### Breakpoints Caveats

- Each `breakpoints` key must be based on a `min-width` breakpoint.
- The `breakpoints` keys must all use the same units.
- The `@media` declarations in the CSS must use the same units as those declared in `breakpoints`.
- If there is more than one match from the CSS, the plugin will fall back to the root options.
  - For example, in the above configuration, a media query with `(min-width: 48rem) and (max-width: 90rem)` would match two breakpoint configs and thus use neither.

### Offsetting an `nth-child`

Offsetting an element other than the first in the row requires the previous sibling have a `gap` margin applied in order to maintain alignment.

```scss
@tidy gap 1rem;

.item {
  tidy-span: 3;
}

.item:first-child {
  /* without this, the nth-child would be 1rem too far left */
  margin-right: tidy-var(gap);
}

.item:nth-child(2) {
  tidy-offset-left: 2;
}
```

