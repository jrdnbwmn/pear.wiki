Pear comes with a few tools to help you create a vertical rhythm in your project.

### Why create a vertical rhythm?

- More beautiful, polished layouts.
- Better readability.
- Less cognitive load.
- Easier designing.
- Drop in and take out objects and not worry about how they look with other items.

### Recommendations
Here are some steps you could think about using to create your a vertical rhythm:

1. The first task is to choose your baseline. A good way to do this is to break down the line height of your base body copy `<p>` element into a smaller size (i.e. the default baseline in Pear is .333rem, which is broken down from the base line height of 1.666rem). You can also experiment to see how things look. Use variables/mixins/placeholders to create multiples of your this number in your Sass so you can easily change things.
2. Don’t worry about your font sizes or image sizes. They can be set to any number without breaking the rhythm and the heights of fluid images are sometimes unpredictable. The vertical rhythm remains unaffected if the vertical spacing defined by margins and padding remains in line with the baseline.
3. Make all line heights, paddings, and margins multiples of your baseline. So long as this is true, a consistent vertical rhythm is guaranteed – always. Things like borders and hr’s can slightly change the vertical rhythm but using box sizing may eliminate that problem, and we think it’s not big enough of a deal to spend time worrying about it.
4. Don’t be afraid of changing things like line heights for headings/subheads/blockquotes/footnotes/illustrations/captions and other intrusions into the text if they look terrible to your design eye. And feel free to use incremental leading or manually add padding to adjacent columns. Being too rigid in your baseline grid can sometimes lead to inflexibility and an uninteresting/lifeless design, particularly in text–heavy pages. Interruptions like that are OK as long as you resume the rhythm afterwards in the main text or elements of the page. However, keep in mind that if your baseline number is small enough, you can often find a very suitable height or margin based on the baseline.

Other thoughts:

- Keep in mind text is placed in the middle of the line height in CSS, as opposed to “sitting” on the bottom.
- Use [single–direction margins](http://csswizardry.com/2012/06/single-direction-margin-declarations/). This makes it very easy to find the margins you’re looking for and you can drop in or take out elements and know that they’ll fit to the vertical rhythm because all your spacing is the same everywhere. You may need to break this rule but double and triple check before you do – you almost always won’t have to.
- Remember baselines apply to the vertical rhythm but your baseline number can also be applied to horizontal spacing (like left and right margins) for perhaps an even more grid–like feel.