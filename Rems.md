Pear utilizes rems instead of pixels everywhere, except for a few cases where pixels are necessary or better for some unique reason like:

- Borders & border radiuses
- Box shadow measurements
- Max/min height/width

### Why Rems?

- All the benefits of using ems instead of pixels (browser consistency, retina displays, etc), but rems are based on the font size of `html`, so no more em compound calculations – it's all the same.
- It has some nice benefits like when your typography sizes are in rems, you just have to change the font size of `html` to scale up for desktop screen sizes. This also shows that the design of the site (if you're using rems everywhere else) is tied to the typography, which equals some gnarly synergy.
- It works on all modern browsers (with Pear, we're not worried about supporting IE8 and below).
- It doesn't really matter from a coding standpoint whether you use rems or pixels. They both work the same. You might feel more comfortable sizing in px because you've done it longer, but that doesn't make it more intuitive. You're picking a value that looks right on the screen. What does it matter if it's 1.35 or 17?

### Some of Our Standards for Using Rems

- Use up to three decimal places. Most browsers only calculate that far, and the fourth decimal and beyond basically have no impact. No rounding the last decimal.
- Don't prefix property values with a leading zero (`.5rem` instead of `0.5rem`).