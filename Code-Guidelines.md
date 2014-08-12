## CSS/Sass 
### Syntax Standards
#### Rule Sets
- Use real tabs (4 spaces).
- Each rule set separated by one blank line.
- One blank line before nested rule sets.
- Individual selectors on their own line.
- One space before opening brace of declaration blocks.
- Closing brace on new line.
- When a rule set contains only one declaration, it's okay to remove line breaks for readability, faster editing, and better error detection. Any rule set with multiple declarations should be split to separate lines.

#### Declaration Blocks
- One space after `:` for each declaration.
- Each declaration is on its own line.
- All declarations end with a semi–colon, including the last one.
- Comma separated property values include a space after each comma, except for `rgb()`, `rgba()`, `hsl()`, `hsla()`, or `rect()`. 
- Always double quotes `"`.
- Don't prefix property values with a leading zero (`.5` instead of `0.5`).
- Lowercase all hex values and use shorthand (`#fff`) when available.
- Don't specify units for zero values (`margin: 0` instead of `margin: 0px`).
- When using vendor prefixed properties, indent each property so that the declaration's value lines up vertically.

### Declaration Order
Write declarations in the following order:

1. **Positioning** (`position`, `top`, `right`, `display`, `float`, `z-index`, etc). Positioning comes first because it can remove an element from the normal flow of the document and override box model styles.
2. **Box Model** (`margin`, `width`, `height`, `padding`, etc). The box model is next because it is dictates an element's placement and dimensions. Everything else (below) takes place inside the element and/or doesn't impact these first two sections, so they come last.
3. **Typography** (`font`, `line-height`, `color`, `text-align`, etc). 
4. **Visual** (`background-color`, `border`, etc).
5. **Misc** (`opacity`, `cursor`, etc).
6. **Nested rule sets**.

### Misc Guidelines
- Place media queries in their respective selector rule sets (which is possible with Sass). Don't bundle them all in a separate stylesheet or at the end of the document.
- Only use shorthand editing when you need to explicitly set all the available values. 
- Only use nesting when necessary.
- The more comments, the better. In Sass, use double slashes `//` instead of slash and star `/* */`.