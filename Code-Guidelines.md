Some rules Pear follows.

## HTML
### Syntax Standards
- Use soft tabs (4 spaces).
- Nested elements should be indented once.
- Always use double quotes `"` on everything.
- Don't include a trailing slash in self-closing elements—the [HTML5 spec](http://dev.w3.org/html5/spec-author-view/syntax.html#syntax-start-tag) says they're optional.
- Don’t omit optional closing tags (`</li>`, `</body>`, etc).
- Per HTML5 spec, there is no need to specify a `type` when including CSS and Javascript files because `text/css` and `text/javascript` are their respective defaults.

#### Attribute Order
Attributes should come in this order for easier reading:

1. class
2. id, name
3. data–\*, value
4. src, for, type, href
5. title, alt
6. aria–\*, role

### Guidelines
- Always include `alt` attributes for images.
- Whenever possible, avoid superfluous parent elements.

## CSS/Sass 
### Syntax Standards
#### Rule Sets
- Use soft tabs (4 spaces).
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

#### Declaration Order
Write declarations in the following order:

1. **Positioning** (`position`, `top`, `right`, `display`, `float`, `z-index`, etc). Positioning comes first because it can remove an element from the normal flow of the document and override box model styles.
2. **Box Model** (`margin`, `width`, `height`, `padding`, etc). The box model is next because it is dictates an element's placement and dimensions. Everything else (below) takes place inside the element and/or doesn't impact these first two sections, so they come last.
3. **Typography** (`font`, `line-height`, `color`, `text-align`, etc). 
4. **Visual** (`background-color`, `border`, etc).
5. **Misc** (`opacity`, `cursor`, etc).
6. **Nested rule sets**.

### Guidelines
- Place media queries in their respective selector rule sets (which is possible with Sass). Don't bundle them all in a separate stylesheet or at the end of the document.
- Only use shorthand editing when you need to explicitly set all the available values. 
- Only use nesting when necessary.
- The more comments, the better. In Sass, use double slashes `//` instead of slash and star `/* */`.

## Javascript
### Syntax Standards
- Use soft tabs (4 spaces).