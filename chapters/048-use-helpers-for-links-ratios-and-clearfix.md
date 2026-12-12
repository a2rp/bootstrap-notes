# Chapter 048: Use Helpers for Links, Ratios, and Clearfix

## What you will learn

You will use Bootstrap helper classes to make a card area clickable, keep media at a fixed ratio, contain floated content, and visually hide text without removing it from assistive technology.

## 1. What helper classes do

Helpers are focused classes for common CSS patterns. They can save you from writing a small custom rule, but they do not replace semantic HTML or accessible names. Read a helper's effect carefully before applying it.

## 2. Make a card area clickable with a stretched link

```html
<article class="card position-relative">
  <div class="card-body">
    <h2 class="card-title">
      <a class="stretched-link" href="lesson-grid.html">Build a responsive grid</a>
    </h2>
    <p class="card-text">Learn how columns adapt to screen size.</p>
  </div>
</article>
```

The stretched link extends the clickable area beyond the anchor's text. The nearest positioned ancestor defines the area, which is why the card uses `position-relative`. Use one primary link per card. Avoid placing independent buttons or links in the stretched area because they can overlap and become hard to activate.

## 3. Keep media at a consistent ratio

The ratio helper maintains a chosen width-to-height proportion while content changes:

```html
<div class="ratio ratio-16x9">
  <iframe src="player.html" title="Course introduction"></iframe>
</div>
```

Other preset ratios or a custom ratio may be available in the installed Bootstrap release. Use the ratio that matches the media. Always provide a meaningful title for an embedded frame, and check that controls remain usable at small sizes.

For a custom ratio, set the supported ratio custom property on a wrapper:

```html
<div class="ratio" style="--bs-aspect-ratio: 60%;">
  <div class="bg-body-secondary">Content inside a custom 5:3 frame</div>
</div>
```

Here the height is 60 percent of the width, which makes a 5:3 shape. Prefer a named CSS class in a stylesheet when the custom ratio is reused.

## 4. Use clearfix for floated content

Clearfix contains floated children so the parent wraps around them:

```html
<div class="clearfix">
  <img class="float-start me-3" src="images/lesson.jpg" alt="A learner reading notes">
  <p>The paragraph flows beside the image and continues below it.</p>
</div>
```

Floats are mainly useful for wrapping text around small media. Use grid or flexbox for general page layout. A clearfix helper is unnecessary when the parent already establishes a layout that contains its children.

## 5. Visually hide text while keeping it accessible

Use visually hidden helpers for text that should be announced but not displayed visually, such as a label for an icon-only button:

```html
<button class="btn btn-primary" type="button">
  <span aria-hidden="true">+</span>
  <span class="visually-hidden">Add a lesson</span>
</button>
```

Do not use this helper to hide important visible instructions. For content hidden from all users, use an appropriate hidden state, and ensure it is revealed when needed.

## 6. Truncate overflowing text carefully

The `text-truncate` helper can shorten a long single-line label when the container has a constrained width and overflow behavior:

```html
<div class="text-truncate" style="max-width: 16rem;">
  A long course title that may not fit the card row
</div>
```

Truncation removes visible text. Do not make the full name unavailable. Provide a way to access the complete title, allow wrapping where possible, or use a layout that fits the text. Check keyboard and screen reader experience instead of assuming an ellipsis communicates the hidden words.

## 7. Use clear link colors and names

Bootstrap link helper classes can apply a color treatment to a link. The link still needs descriptive text and visible focus. Do not choose a link color that cannot be distinguished from surrounding text by color alone. Underlines or another visual cue can help.

## 8. Common mistakes

### Stretched link overlaps other controls

Use one primary link and keep independent actions outside the clickable area.

### Ratio wrapper has incorrect dimensions

Choose a ratio that fits the media and verify the embedded content does not overflow.

### Float used for page layout

Use grid or flexbox for layout. Floats are intended for text wrapping around content.

### Visually hidden text used for all instructions

Important instructions should be visible. Keep hidden text limited to supplementary accessible names or context.

### Truncated title has no full version

Let text wrap or provide access to the full value.

## 9. Exercises with solutions

### Exercise 1: Stretch a card link

What should the card's positioning context use for a stretched link?

**Solution:** A positioned ancestor such as `.position-relative`.

### Exercise 2: Select a video frame ratio

Which common helper ratio suits a widescreen video?

**Solution:** `ratio-16x9`.

### Exercise 3: Pick a layout technique

Should you use clearfix to create a two-column page layout?

**Solution:** No. Use the grid or flexbox. Clearfix contains floated children.

### Exercise 4: Label an icon button

How can text be available to screen readers but not displayed beside a plus icon?

**Solution:** Add a span with the `visually-hidden` class and descriptive text inside the button.

### Exercise 5: Handle truncated text

What should you do if an ellipsis hides part of an important title?

**Solution:** Let the title wrap, give the container more room, or provide a way to access the complete title.

## 10. Solved coding challenge: responsive media card

### Challenge

Create a card with a widescreen embedded lesson preview, a title link, and a short description. Keep the iframe titled and make sure the link does not cover its controls.

### Solution

```html
<article class="card">
  <div class="ratio ratio-16x9">
    <iframe src="lesson-preview.html" title="Preview: grid lesson"></iframe>
  </div>
  <div class="card-body">
    <h2 class="card-title">
      <a href="grid-lesson.html">Responsive grid lesson</a>
    </h2>
    <p class="card-text">Practice columns that adapt to the viewport.</p>
  </div>
</article>
```

The ratio wrapper constrains the preview, the iframe has a descriptive title, and the title remains a normal, clearly visible link. Keeping it separate from the embedded player prevents a stretched link from covering the player's controls.

### Verification checklist

- Resize the viewport and confirm the media keeps its ratio.
- Confirm the card link has a clear destination and visible focus.
- Ensure no separate control is covered by the stretched link.
- Confirm hidden text provides useful context and important content remains visible.

## Chapter checkpoint

You are ready to continue when you can choose the correct helper for a focused task and explain the semantic or accessibility requirement that remains.

## Quick recap

- Helpers apply focused layout or visibility behavior.
- Stretched links require a positioned ancestor and should not cover other actions.
- Ratio helpers keep media dimensions consistent.
- Clearfix contains floats, while grid and flexbox handle page layout.
- Preserve access to visually hidden or truncated information.

## References

- [Bootstrap helpers](https://getbootstrap.com/docs/5.3/helpers/clearfix/)
