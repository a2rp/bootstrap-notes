# Chapter 012: Style Text and Typography

## What you will learn

You will use Bootstrap typography utilities to create a clear text hierarchy, style headings and lead paragraphs, control alignment and wrapping, format lists, and keep content readable across screen sizes.

## 1. Typography is more than font size

Typography is the way text is arranged and presented. It includes:

- Font family and weight.
- Size and line height.
- Letter spacing and capitalization.
- Alignment and wrapping.
- Spacing around headings and paragraphs.
- Contrast between text and its background.

A page with clear typography lets people scan headings, read paragraphs, and identify actions. Bootstrap provides useful defaults and utilities, but you still choose the content hierarchy and check readability.

## 2. Use heading elements for structure

Use heading tags to express document structure:

```html
<h1>Course dashboard</h1>
<h2>Recent lessons</h2>
<h3>Responsive grid</h3>
```

The `h1` is the main page heading. The `h2` names a main section. The `h3` names a subsection within that section. The heading level should reflect the content hierarchy, not just a desired font size.

Bootstrap applies default styles to headings. When a heading needs a particular appearance without changing its semantic level, use display or heading utility classes rather than choosing an incorrect heading tag.

## 3. Use display headings for prominent titles

Display classes provide larger, more prominent heading styles:

```html
<h1 class="display-1">Learn by building</h1>
<h2 class="display-4">Responsive layouts</h2>
```

The heading elements still define their semantic levels. The display class changes their appearance. Very large text can wrap awkwardly on narrow screens, so test the title at different widths and keep it concise.

For a smaller visual heading while keeping a semantic heading level:

```html
<h2 class="h5">Related lessons</h2>
```

Use heading utility classes when the document outline matters more than the default visual size.

## 4. Emphasize an introductory paragraph

The `lead` class makes an introductory paragraph stand out from the surrounding body text:

```html
<p class="lead">
  Learn how responsive grids help content fit different screens.
</p>
```

Use it for a short introduction or summary, not for every paragraph. If all text is emphasized, there is no visual hierarchy.

## 5. Control font size, weight, and style

Typography utilities can adjust appearance without changing the semantic element:

```html
<p class="fs-1">Very large text</p>
<p class="fs-5">Smaller text</p>
<p class="fw-bold">Bold text</p>
<p class="fw-semibold">Semibold text</p>
<p class="fst-italic">Italic text</p>
```

The size scale is configured by the framework. Do not use a tiny size for important information just to fit more content into a card. Text must remain comfortable to read.

Use semantic emphasis where meaning requires it:

```html
<p><strong>Important:</strong> Save your work before leaving.</p>
<p>The term <em>responsive</em> describes a layout that adapts.</p>
```

Bold or italic presentation alone does not always communicate the meaning of strong or emphasized content to assistive technology. Choose semantic elements when the emphasis is part of the message.

## 6. Align text

Text alignment utilities include start, center, and end alignment:

```html
<p class="text-start">Start aligned</p>
<p class="text-center">Centered</p>
<p class="text-end">End aligned</p>
```

Start and end alignments follow the text direction. This is more adaptable than fixed left and right alignment.

Alignment can change at a breakpoint:

```html
<h1 class="text-center text-md-start">Course overview</h1>
```

The title is centered in the base layout and start-aligned from `md` upward. Do not center long paragraphs by default. Left or start-aligned body text is usually easier to read because each line begins in a predictable place.

## 7. Control capitalization

Text transform utilities change how letters are displayed:

```html
<p class="text-lowercase">THIS APPEARS IN LOWERCASE.</p>
<p class="text-uppercase">This appears in uppercase.</p>
<p class="text-capitalize">This appears capitalized by word.</p>
```

These utilities alter presentation, not the underlying text content. Important names and acronyms should be written correctly in the source. Do not rely on capitalization styling to repair incorrectly authored content.

## 8. Improve line height and text wrapping

Line-height utilities adjust the vertical space between lines:

```html
<p class="lh-base">A comfortable line height supports longer reading.</p>
<p class="lh-sm">A denser line height may suit a short label.</p>
<p class="lh-lg">A looser line height can help a large text block.</p>
```

Choose line height based on readability. Dense text with very little line spacing is difficult to follow. Very loose line spacing can make related lines feel disconnected.

Text wrapping utilities can help handle long content:

```html
<div class="text-break">A-very-long-unbroken-identifier-that-might-overflow</div>
```

Use word-breaking only when long tokens can reasonably occur, such as a generated identifier. For normal prose, keep natural wrapping and avoid forcing every word to break.

## 9. Truncate text carefully

The `text-truncate` utility can visually shorten a single line when the container has a constrained width:

```html
<p class="text-truncate" style="max-width: 18rem;">
  This lesson title is long enough to demonstrate a single-line truncation.
</p>
```

Truncation can hide important information. If used, provide another way to read the full value, such as a detail page or a clearly labeled disclosure. Do not rely on a hover-only tooltip as the only way to access essential text.

For multi-line descriptions, it is usually better to show a useful excerpt and provide a link to the complete content.

## 10. Style links and muted text

Bootstrap provides text color and link utilities. Use color to support meaning, but do not make color the only difference between a link and surrounding text.

```html
<p class="text-muted">Updated yesterday</p>
<a class="link-primary" href="lesson.html">Open lesson</a>
```

Links should have meaningful text. Avoid vague labels such as "click here" when a specific label can explain the destination.

Muted text can be useful for secondary information, but ensure it still has enough contrast. A lighter gray that looks subtle may be difficult to read.

## 11. Format lists and inline text

Use list elements for actual lists:

```html
<ul class="list-unstyled">
  <li>Plan the content</li>
  <li>Build the layout</li>
  <li>Test the result</li>
</ul>
```

`list-unstyled` removes the default marker and left padding. If removing markers, ensure the list still reads like a set of related items.

Inline list example:

```html
<ul class="list-inline">
  <li class="list-inline-item">HTML</li>
  <li class="list-inline-item">CSS</li>
  <li class="list-inline-item">Bootstrap</li>
</ul>
```

Use an inline list for compact, related labels such as topic tags. Do not use it for primary navigation unless the navigation is correctly wrapped and labeled as such.

## 12. Responsive text choices

Typography should fit the available width. Use responsive text alignment when appropriate, but avoid changing font sizes at many breakpoints without testing.

Example:

```html
<section class="text-center text-lg-start">
  <h1 class="display-5">Build your next page</h1>
  <p class="lead">Start with clear content and a simple layout.</p>
</section>
```

The text is centered on narrow screens and start-aligned on large screens. The heading can wrap naturally. If it becomes too large, choose a smaller display class or use a project-specific responsive type rule.

## 13. Common typography mistakes

### Using heading levels for appearance

Do not skip heading levels just to get a smaller or larger size. Use the correct heading structure and a visual utility.

### Centering long paragraphs

Centered text is harder to scan across multiple lines. Reserve centering for short headings, captions, or concise promotional copy when it fits the design.

### Making secondary text too faint

Muted colors still need adequate contrast. Check text readability against the actual background.

### Using all caps for long text

Uppercase text can be harder to read in long passages. Keep it for short labels when it supports the design.

### Truncating meaningful content

If a title or message is cut off, users may lose context. Show the complete value where possible or make the full text available through an accessible interaction.

## 14. Exercises with solutions

### Exercise 1: Choose a heading structure

A page has a title, a "Lessons" section, and a "Grid" lesson subsection. What is a sensible heading hierarchy?

**Solution:** Use `h1` for the page title, `h2` for "Lessons," and `h3` for the "Grid" subsection, assuming no higher-level section changes that structure.

### Exercise 2: Style without changing semantics

You need a smaller-looking section title, but it is still a second-level heading. What should you do?

**Solution:** Keep the `h2` element and apply an appropriate heading utility class such as `h5` for its visual size.

### Exercise 3: Responsive alignment

Write classes for a heading that is centered by default and start-aligned from the large breakpoint upward.

**Solution:**

```html
<h1 class="text-center text-lg-start">Learning plan</h1>
```

### Exercise 4: Spot the readability issue

A long article paragraph uses `text-center` and a very small font. Name two improvements.

**Solution:** Use start alignment for long body text and a comfortable readable font size. Also check line height and contrast.

### Exercise 5: Use truncation responsibly

A long project title is truncated on a card. What must be considered?

**Solution:** The full title must remain available in a usable way. Do not rely only on hover to reveal it, and make sure keyboard and touch users can access the complete title.

## 15. Solved coding challenge: readable lesson introduction

### Challenge

Create an introduction section with a small category label, a primary heading, a lead paragraph, an updated date, and a three-item inline technology list. Center the content on narrow screens and start-align it on large screens.

### Solution

```html
<section class="container py-5 text-center text-lg-start" aria-labelledby="intro-title">
  <p class="text-primary text-uppercase fw-semibold mb-2">Getting started</p>
  <h1 id="intro-title" class="display-5">Build a page that adapts</h1>
  <p class="lead">
    Practice the structure and layout choices that keep content usable on every screen.
  </p>
  <p class="small text-muted">Updated 8 December 2026</p>
  <ul class="list-inline">
    <li class="list-inline-item">HTML</li>
    <li class="list-inline-item">CSS</li>
    <li class="list-inline-item">Responsive layout</li>
  </ul>
</section>
```

The section has an accessible heading association. The category label is short, so uppercase styling is reasonable. The lead paragraph introduces the page. The date is visually secondary but remains readable. The list groups related topics in a compact format.

### How to verify it

- The heading is the page's primary `h1`.
- The long paragraph is readable and not unnecessarily centered on wide screens.
- The category label does not carry meaning through color alone.
- The updated date remains legible against the page background.
- The inline list wraps gracefully on a narrow viewport.

## Chapter checkpoint

You are ready for Chapter 013 if you can distinguish semantic heading level from visual size, explain when text alignment should change, and identify when truncation or muted text harms readability.

## Quick recap

- Typography sets hierarchy and readability, not just font size.
- Use heading elements for document structure and utilities for appearance.
- `lead`, display, weight, alignment, and spacing utilities help create a clear text hierarchy.
- Use logical start and end alignment for direction-aware layouts.
- Preserve contrast and make truncated information available in full.
- Use list elements for lists and test text wrapping at narrow widths.

## References

- [Bootstrap typography](https://getbootstrap.com/docs/5.3/content/typography/)
