# Chapter 016: Use Borders, Rounded Corners, and Shadows

## What you will learn

You will use border utilities to define edges, choose corner rounding, apply shadows to create subtle depth, and keep decoration from replacing structure, contrast, or keyboard focus indicators.

## 1. Use a border to define an edge

Bootstrap border utilities can add or remove borders and can target individual sides:

```html
<div class="border p-3">Border on all sides</div>
<div class="border-top p-3">Border on the top side</div>
<div class="border-bottom p-3">Border on the bottom side</div>
```

A border can separate a card from its background, divide a list, or mark the edge of a panel. Use it where the boundary helps people understand the layout.

Remove a border when a component should have a flush edge:

```html
<div class="border-0">No border</div>
```

If a border is removed from an interactive element, confirm that keyboard focus remains clearly visible.

## 2. Change border color

Theme border utilities can emphasize a state or a section:

```html
<div class="border border-primary p-3">Primary border</div>
<div class="border border-success p-3">Success border</div>
<div class="border border-danger p-3">Error-related border</div>
```

Do not use border color as the only indicator of a status. Pair it with a clear label or message. The exact colors depend on the loaded theme.

## 3. Control border width

Border width utilities can select from the supported width scale:

```html
<div class="border border-1 p-3">Thin border</div>
<div class="border border-3 p-3">Thicker border</div>
```

The exact scale values and available classes depend on the framework version and configuration. A thick border draws attention. Use it selectively so it does not compete with headings and primary actions.

## 4. Round corners

Rounded utilities control the border radius:

```html
<div class="rounded p-3 border">Standard rounded corners</div>
<div class="rounded-3 p-3 border">Larger corner rounding</div>
<div class="rounded-0 p-3 border">Square corners</div>
```

Other common patterns include rounded top corners, bottom corners, circles, and pills:

```html
<img class="rounded-circle" src="assets/images/avatar.jpg" alt="Portrait of Mina Patel">
<span class="badge rounded-pill text-bg-primary">New</span>
```

A circle requires the image or element dimensions to be square for the result to be circular. A wide image with `rounded-circle` becomes an oval.

## 5. Add subtle shadows

Shadows can suggest that an element sits above the background:

```html
<article class="card shadow-sm">
  <div class="card-body">A card with a subtle shadow</div>
</article>
```

Common shadow levels include small, regular, and large. The names and exact rendering can vary by version or theme. A small shadow is often enough for a card or popover.

Remove a shadow if it is unnecessary:

```html
<div class="shadow-none">No shadow</div>
```

Shadows should not be the only way to communicate that a control is interactive or that one area is important. Use text, structure, and focus states too.

## 6. Combine edge, radius, and shadow styles

```html
<article class="card border rounded-3 shadow-sm">
  <div class="card-body p-4">
    <h2 class="h5">Practice session</h2>
    <p class="mb-0">Review the grid examples and solve the exercises.</p>
  </div>
</article>
```

The border gives a clear edge. The radius softens the corners. The small shadow adds a modest lift from the page background. The card body adds internal spacing.

Avoid stacking every decorative effect on every element. For example, a prominent border, large shadow, strong background, and bright color may make a small content panel look more important than the main page title.

## 7. Use borders as separators

A bottom border can separate repeated list items:

```html
<ul class="list-group list-group-flush">
  <li class="list-group-item border-bottom">Read the lesson</li>
  <li class="list-group-item border-bottom">Try the exercise</li>
  <li class="list-group-item border-0">Check the solution</li>
</ul>
```

Use semantic list markup for a list. The border is a visual separator, while the list structure communicates that the items are related.

## 8. Respect focus indicators

Interactive elements need a visible keyboard focus state. Do not remove outlines or shadows without replacing them with a clear alternative:

```css
.custom-link:focus-visible {
  outline: 3px solid #174ea6;
  outline-offset: 3px;
}
```

This example creates a visible outline when the element receives keyboard focus. Check that the outline has contrast against nearby colors and is not clipped by a parent with hidden overflow.

Avoid treating a border as a universal focus indicator. Some components change border color on focus, but the indicator still needs to be visually obvious.

## 9. Use a consistent visual system

Pick a small number of border, radius, and shadow patterns for the interface:

- A thin border for ordinary panels.
- A modest radius for cards and controls.
- A small shadow for a surface that needs slight emphasis.
- A stronger shadow only for a floating menu or dialog when appropriate.

Consistency helps users understand which elements belong together. Keep the patterns in reusable component classes if they appear throughout the project.

## 10. Common mistakes

### Adding a shadow to every element

Too many shadows make the page visually noisy. Reserve depth for components that need it.

### Using a colored border as the only validation cue

Add an error message and connect it to the related field.

### Expecting a non-square image to become a circle

Use equal width and height, or crop the image to a square before applying a circular radius.

### Removing the focus outline

Keep a clear keyboard focus style. Decoration should not make controls harder to locate.

### Mixing many corner styles

Use a deliberate radius scale so cards, buttons, and inputs feel consistent.

## 11. Exercises with solutions

### Exercise 1: Add a separator

Which utility can add a bottom border to a list row?

**Solution:** Use `border-bottom` on the row element.

### Exercise 2: Make a badge pill-shaped

Which class can round a badge into a pill?

**Solution:** Add `rounded-pill` to the badge.

### Exercise 3: Make an avatar circular

What condition should the image dimensions meet before `rounded-circle` gives a true circle?

**Solution:** The image should be square, or be cropped to a square, so its width and height are equal.

### Exercise 4: Choose a shadow level

A simple card needs a slight separation from a light background. Should you start with a large or subtle shadow?

**Solution:** Start with a subtle shadow and verify it is still visible. Use a larger shadow only when the design needs stronger depth.

### Exercise 5: Keyboard focus

Why should a developer avoid removing an element's focus outline without adding another indicator?

**Solution:** Keyboard users need to see which control currently has focus. Removing the indicator can make navigation difficult or impossible.

## 12. Solved coding challenge: consistent lesson card

### Challenge

Create a lesson card with a thin border, rounded corners, subtle shadow, heading, status badge, and link. Keep status understandable through text and preserve a visible keyboard focus indicator for the link.

### Solution

```html
<article class="card border rounded-3 shadow-sm">
  <div class="card-body p-4">
    <div class="d-flex align-items-center justify-content-between gap-2 mb-3">
      <h2 class="h5 mb-0">Responsive layout</h2>
      <span class="badge text-bg-success">Complete</span>
    </div>
    <p>Practice choosing columns for narrow and wide screens.</p>
    <a class="lesson-link" href="responsive-layout.html">Review this lesson</a>
  </div>
</article>
```

```css
.lesson-link:focus-visible {
  outline: 3px solid #174ea6;
  outline-offset: 3px;
}
```

The card has a consistent edge, radius, and modest shadow. The badge includes the word "Complete," so its meaning does not depend only on green. The link has a visible keyboard focus style.

### How to verify it

- Tab to the link and confirm the outline is easy to see.
- Confirm the card edge is visible without an overly strong shadow.
- Resize the page and ensure the heading and badge can wrap without overlap.
- Check that text remains readable against the card background.

## Chapter checkpoint

You are ready for Chapter 017 if you can choose between a border, rounded corner, and shadow utility and explain why keyboard focus must remain visible.

## Quick recap

- Borders define edges and separate groups.
- Radius utilities change corners; circular images need square dimensions.
- Subtle shadows can add depth but should not be used everywhere.
- Color and border alone should not communicate important status.
- Keep visible keyboard focus indicators on interactive elements.
- Use a small, consistent set of decoration patterns.

## References

- [Bootstrap borders](https://getbootstrap.com/docs/5.3/utilities/borders/)
