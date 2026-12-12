# Chapter 025: Understand Reboot and Browser Consistency

## What you will learn

You will learn why browsers start with different default styles, what Bootstrap Reboot is for, how a predictable baseline helps the rest of the toolkit, and how to add your own styles without resetting everything again.

## 1. Browsers provide default styles

Browsers display HTML even when no stylesheet is loaded. A heading is large and bold, paragraphs have margins, lists have indentation, and buttons receive browser-specific styling.

These defaults are useful, but small differences between browsers can affect margins, form controls, fonts, and other details. A CSS reset or baseline stylesheet reduces unwanted variation so the project can build on a more consistent starting point.

## 2. What is Bootstrap Reboot?

Reboot is Bootstrap's baseline stylesheet. It normalizes selected browser defaults and establishes consistent behavior for common HTML elements. It is included with Bootstrap's full stylesheet and is also available as a Sass component in compatible versions.

It is not a complete design system by itself. It does not decide the page layout, create a brand, or style every component. It provides a foundation for Bootstrap's typography, layout, and component styles.

## 3. Examples of baseline behavior

Bootstrap's baseline styles include rules for common elements such as:

- Box sizing so element widths are easier to calculate.
- Body typography and background defaults.
- Heading and paragraph margins.
- Form control inheritance and alignment.
- Link appearance and focus behavior.
- Responsive image defaults when combined with image utilities.

The exact rules can differ between Bootstrap releases. Inspect the CSS package for the version used by a project when a detail matters.

## 4. Box sizing makes dimensions easier to reason about

With `content-box`, a declared width applies to the content area and padding and borders are added outside that width. With `border-box`, the declared width includes content, padding, and border.

Example:

```css
.box {
  width: 200px;
  padding: 20px;
  border: 2px solid;
}
```

Under `content-box`, the total outer width is 244 pixels: 200 + 40 padding + 4 border. Under `border-box`, the outer width remains 200 pixels and the content area becomes smaller.

Consistent box sizing makes grid and component dimensions more predictable. Bootstrap's baseline establishes a common sizing model for elements.

## 5. Reboot is not the same as removing all styles

A reset does not mean every element becomes visually identical or that all browser behavior is removed. Bootstrap Reboot preserves useful semantics and adds deliberate defaults. The goal is consistency, not stripping away the meaning of HTML.

For example, a heading remains a heading. A link remains a link. A form field remains an input. Their baseline appearance can be adjusted, but the semantic role is still defined by the HTML element.

## 6. Load the baseline once

If you load the full Bootstrap stylesheet, it already includes Reboot. Avoid importing or loading a separate copy of the same baseline unless you understand why the duplication is needed.

Duplicate resets can make the cascade difficult to reason about:

```text
Browser defaults
Custom reset
Bootstrap Reboot
Bootstrap component styles
Custom styles
```

If multiple baseline stylesheets are present, inspect which rule wins and remove unnecessary duplicates.

## 7. Add custom styles after the baseline

After loading Bootstrap CSS, add the project's custom stylesheet:

```html
<link rel="stylesheet" href="css/bootstrap.min.css">
<link rel="stylesheet" href="css/styles.css">
```

Use the project stylesheet for intentional changes:

```css
body {
  font-family: system-ui, sans-serif;
}

.course-page {
  background-color: #f6f8f7;
}
```

Avoid writing broad reset rules that undo the entire framework unless the project has a specific reason. Start from the baseline and customize only the elements that need a different result.

## 8. Inspect the actual computed style

If a margin or font looks different than expected:

1. Select the element in browser developer tools.
2. Inspect its computed styles.
3. Find the rule that sets the property.
4. Check whether it comes from the browser, Reboot, Bootstrap components, or custom CSS.
5. Decide whether the desired change belongs in a utility class or a scoped custom rule.

This is more reliable than adding repeated overrides without knowing which stylesheet is responsible.

## 9. Preserve native behavior where useful

CSS can change appearance, but controls still need to work as expected. A baseline stylesheet should not remove keyboard focus, form behavior, or meaningful link affordances.

When styling controls:

- Keep a visible focus indicator.
- Keep labels associated with form controls.
- Preserve the disabled state where applicable.
- Check text and background contrast.
- Test keyboard activation and navigation.

## 10. Reboot and custom component styles

Because Reboot normalizes common element defaults, component styles can be more consistent across pages. A project card can define its own design without depending on a browser's default article margin:

```html
<article class="card lesson-card">
  <div class="card-body">
    <h2 class="card-title">Getting started</h2>
    <p class="card-text">Practice a small layout example.</p>
  </div>
</article>
```

The component classes establish the card appearance. The HTML elements still provide the content structure.

## 11. Common baseline mistakes

### Assuming Reboot sets the whole design

Reboot provides a baseline, not a complete page layout or brand.

### Loading several resets

Multiple resets can create a confusing cascade. Load only the baseline the project intends to use.

### Reintroducing broad browser overrides

Rules such as `* { margin: 0; padding: 0; }` can remove useful spacing and make every component require manual work.

### Editing Reboot source directly

Keep project changes in custom CSS or Sass variables, not in an installed dependency file.

### Removing focus outlines

Keep an obvious focus indicator for keyboard users.

## 12. Exercises with solutions

### Exercise 1: Baseline or component?

Does Reboot create a complete navigation bar, or does it establish basic element styles?

**Solution:** Reboot establishes baseline styles. A navigation bar is a component with its own structure and styles.

### Exercise 2: Calculate the box

With `content-box`, an element has a 200 pixel content width, 10 pixels of padding on each side, and a 1 pixel border on each side. What is its outer width?

**Solution:** 200 + 20 padding + 2 border = 222 pixels.

### Exercise 3: Find the redundant stylesheet

The page loads the full Bootstrap stylesheet and a second copy of Reboot. What should you check?

**Solution:** Check whether the second baseline is needed. The full Bootstrap stylesheet already includes Reboot, so the duplicate can usually be removed.

### Exercise 4: Find the winning margin

A paragraph has unexpected spacing. What is the best first debugging step?

**Solution:** Inspect the paragraph's computed styles and identify which rule sets its margin before adding a new override.

### Exercise 5: Customize safely

Where should a project-specific body background rule live?

**Solution:** In the project's custom stylesheet or Sass source, not inside the installed framework file.

## 13. Solved coding challenge: consistent article panel

### Challenge

Create a semantic article panel with a heading, paragraph, and link. Use Bootstrap's baseline and component classes, then add one scoped project background rule without resetting all element styles.

### Solution

```html
<main class="container py-4 course-page">
  <article class="card lesson-panel">
    <div class="card-body">
      <h1 class="h3 card-title">Browser consistency</h1>
      <p class="card-text">A predictable baseline makes layout easier to build.</p>
      <a href="next.html">Continue learning</a>
    </div>
  </article>
</main>
```

```css
.course-page {
  min-height: 100vh;
  background-color: #f6f8f7;
}

.lesson-panel {
  max-width: 44rem;
  margin-inline: auto;
}
```

The page uses the framework baseline and card component. Custom CSS is scoped to the course page and lesson panel. It does not reset every element's margin or padding.

### How to verify it

- Confirm the full stylesheet is loaded only once.
- Confirm the article remains readable when the custom styles are disabled.
- Check that the link remains identifiable and keyboard focus is visible.
- Inspect the computed margins instead of adding broad overrides.

## Chapter checkpoint

You are ready for Chapter 026 if you can explain the role of a baseline stylesheet, calculate how box sizing affects width, and locate the winning CSS rule in developer tools.

## Quick recap

- Browsers have default styles that can differ.
- Bootstrap Reboot establishes a more consistent baseline for common HTML elements.
- Reboot is included in the full Bootstrap stylesheet and is not a complete design system.
- Box sizing affects how width, padding, and borders combine.
- Add project custom styles in your own stylesheet and inspect the cascade.
- Preserve native semantics, form behavior, and visible keyboard focus.

## References

- [Bootstrap Reboot](https://getbootstrap.com/docs/5.3/content/reboot/)
