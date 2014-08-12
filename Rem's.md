Pear utilizes rem's instead of pixels everywhere, except for a few cases where pixels are necessary or better for some unique reason like:

- Borders & border radiuses
- Box shadow measurements
- Max/min height/width

## Why Rem's?

- All the benefits of using em's instead of pixels (browser consistency, retina displays, etc), but rem's are based on the font size of `html`, so no more em compound calculations – it's all the same.
- It works on all modern browsers (with Pear, we're not worried about supporting IE8 and below).
- It doesn't really matter from a coding standpoint whether you use rem's or pixels. They both work the same. You might feel more comfortable sizing in px because you've done it longer, but that doesn't make it more intuitive. You're picking a value that looks right on the screen. What does it matter if it's 1.35 or 17?