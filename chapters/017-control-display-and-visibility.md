# Chapter 017: Control Display and Visibility

## What you will learn

You will change how elements participate in layout, show or hide content at breakpoints, distinguish `display: none` from `visibility: hidden`, and use visually hidden text for assistive technology without removing it from the page's accessible name.

## 1. Display changes layout participation

The CSS `display` property determines how an element participates in layout. Bootstrap display utilities provide common values:

```html
<span class="d-block">This inline element is displayed as a block.</span>
<div class="d-inline">This block behaves like inline content.</div>
<div class="d-inline-block">Inline placement with block sizing behavior.</div>
<div class="d-flex">The children use flex layout.</div>
<div class="d-grid">The children use grid layout.</div>
```

Use these utilities when a simple display change is all the layout needs. Chapter 018 covers flex in more detail.

## 2. Hide an element with `d-none`

The `d-none` utility sets an element to `display: none`:

```html
<div class="d-none">This element is not displayed.</div>
```

The element does not take up space in the page layout. In typical browser accessibility behavior, the hidden content is also not available to assistive technology while it is not displayed.

Use this when content should be absent from the interface in the current state. Do not use it just to visually conceal text that must remain available to screen reader users.

## 3. Show and hide content at breakpoints

Combine display utilities to show content at selected widths:

```html
<div class="d-none d-md-block">
  Visible from the medium breakpoint and wider
</div>
```

The base state is hidden. The `d-md-block` class changes the display from `md` upward.

Hide at wider widths:

```html
<div class="d-block d-lg-none">
  Visible below the large breakpoint
</div>
```

The base state is block. The `d-lg-none` class hides it at the large breakpoint and wider.

Other display values can be used:

```html
<nav class="d-none d-md-flex">Navigation links</nav>
<div class="d-block d-xl-grid">A grid at extra-large widths</div>
```

Make sure the visible and hidden states are intentional and do not create duplicate content or controls.

## 4. `d-none` removes layout space

Because `display: none` removes an element from layout, surrounding content moves as if it were not there:

```html
<div class="d-none">Hidden notice</div>
<p>The paragraph follows immediately.</p>
```

This is appropriate when the element is not part of the current layout. It can be confusing if the element is toggled frequently without updating related state or focus.

## 5. `invisible` hides but keeps layout space

The visibility utility hides the element visually while leaving its layout space in place:

```html
<div class="invisible">Hidden but space remains</div>
<p>This paragraph keeps the same position.</p>
```

The hidden element still reserves its dimensions. This can be useful when a layout must not shift as an item appears and disappears. It is not the same as hiding an element from assistive technology in every context. If content should be completely unavailable, use the appropriate hidden-state behavior and update accessibility state.

Compare the two:

```text
d-none:     element disappears and following content moves into its place
invisible:  element is not visible but its former space remains
```

## 6. Visually hidden text

The `visually-hidden` utility hides text visually while keeping it available to assistive technologies. It can add context to an icon-only control:

```html
<button class="btn btn-primary" type="button">
  <span class="visually-hidden">Search</span>
  <svg aria-hidden="true" viewBox="0 0 16 16" width="16" height="16">
    <circle cx="7" cy="7" r="5" fill="none" stroke="currentColor" />
    <path d="m11 11 4 4" stroke="currentColor" />
  </svg>
</button>
```

The hidden text provides an accessible name. The decorative icon is hidden from assistive technology because the button already has a text name.

Prefer visible text when the design allows it. Icon-only controls need accessible names, and visually hidden text is one way to provide them.

## 7. Visually hidden focusable content

Some links can be hidden until they receive keyboard focus, such as a skip link:

```html
<a class="visually-hidden-focusable" href="#main-content">Skip to main content</a>

<main id="main-content" tabindex="-1">
  <h1>Course content</h1>
</main>
```

The link becomes visible when focused so keyboard users can find and activate it. A skip link should move focus or navigation to the main content. Verify the behavior in the actual page.

## 8. Do not hide essential information on a screen size

Responsive hiding can remove important information from some users. For example, hiding navigation links on mobile without providing a menu control leaves the user with no way to navigate.

Before hiding an element, ask:

- Is this content truly unnecessary at this viewport size?
- Is there an alternate way to reach the same information or action?
- Does hiding it also remove it from the accessibility tree?
- If it is revealed by interaction, is the control keyboard operable and correctly labeled?
- Does focus remain in a sensible place when content hides?

Prefer rearranging content over removing it when possible.

## 9. Use responsive display for layout changes

Example: stack a title and actions by default, then place them in a row on wider screens:

```html
<div class="d-flex flex-column flex-md-row align-items-md-center gap-3">
  <h1 class="mb-0">Projects</h1>
  <a class="btn btn-primary" href="new-project.html">New project</a>
</div>
```

This does not hide content. It changes the flex direction. That is often preferable to showing separate mobile and desktop versions of the same element.

## 10. Use visibility to avoid layout shifts

Suppose a status label appears after an action, but the row should keep the same height:

```html
<div class="d-flex align-items-center gap-2">
  <button class="btn btn-primary" type="button">Save</button>
  <span class="invisible">Saved</span>
</div>
```

This reserves space, but it also leaves hidden text in the document. For a real dynamic message, update the content and appropriate accessible status behavior when the save finishes. Do not use invisible placeholder text as a substitute for a real state update.

## 11. Common display and visibility mistakes

### Hiding mobile navigation without replacing it

If desktop links disappear on a phone, provide a usable navigation control or a different navigation arrangement.

### Confusing `invisible` with `d-none`

One retains layout space and the other removes it. Choose according to the desired layout and accessibility state.

### Using `visually-hidden` for a long paragraph

Visually hidden content is appropriate for short assistive context, not a place to hide essential instructions from sighted users.

### Creating duplicate mobile and desktop controls

Two copies can create duplicate keyboard stops and inconsistent state. Use a responsive layout when the content can be rearranged.

### Hiding a focused element

If a focused control becomes hidden after an action, move focus to a sensible visible location and communicate the state change.

## 12. Exercises with solutions

### Exercise 1: Remove layout space

Which utility hides an element and removes it from layout: `invisible` or `d-none`?

**Solution:** `d-none` removes it from layout. `invisible` hides it but retains its space.

### Exercise 2: Show a desktop-only panel

Write classes for an element hidden by default and displayed as a block from the large breakpoint upward.

**Solution:**

```html
<aside class="d-none d-lg-block">Additional desktop content</aside>
```

### Exercise 3: Name an icon-only button

How can you give an icon-only search button an accessible name without visible button text?

**Solution:** Add a short `visually-hidden` text label inside the button, or use an appropriate accessible label attribute. The decorative icon can be hidden from assistive technology.

### Exercise 4: Choose rearrangement or hiding

A heading and a button do not fit side by side on a phone. Should you hide the button or stack the items?

**Solution:** Usually stack them or allow them to wrap. Hiding the action would remove an important capability on the narrow screen.

### Exercise 5: Preserve space

You want an element hidden but want following content to keep its position. Which visibility utility is a possible choice?

**Solution:** `invisible` hides the element while retaining its layout space. Check whether its accessibility behavior matches the intended state.

## 13. Solved coding challenge: responsive heading and accessible skip link

### Challenge

Create a skip link that becomes visible on keyboard focus, then add a page heading and action button. Stack the heading and button on narrow screens and align them in a row at medium widths. Do not duplicate the button for different screen sizes.

### Solution

```html
<a class="visually-hidden-focusable" href="#main-content">Skip to main content</a>

<header class="container py-3">
  <div class="d-flex flex-column flex-md-row align-items-md-center justify-content-md-between gap-3">
    <a href="index.html" class="fw-bold text-decoration-none">Study Notes</a>
    <a class="btn btn-primary" href="new-lesson.html">Create lesson</a>
  </div>
</header>

<main class="container py-4" id="main-content" tabindex="-1">
  <h1>Lessons</h1>
  <p>Choose a topic and practice its examples.</p>
</main>
```

The skip link is visually hidden until focused. The header content stacks on narrow screens and uses a row at `md` and wider. The action exists only once, so there are no duplicate controls or state to synchronize.

### How to verify it

- Press Tab from the browser address area and confirm the skip link becomes visible.
- Activate it and confirm navigation reaches the main content.
- Confirm the header stacks at narrow widths and forms a row at wider widths.
- Confirm the action button is available at every width.

## Chapter checkpoint

You are ready for Chapter 018 if you can explain the layout difference between `d-none` and `invisible`, create a responsive display change, and give an icon-only control an accessible name.

## Quick recap

- Display utilities change how an element participates in layout.
- `d-none` removes an element from layout; `invisible` keeps its space.
- Responsive display variants show or hide elements at breakpoint widths.
- `visually-hidden` can provide concise assistive context while remaining visually hidden.
- Use `visually-hidden-focusable` for content such as a skip link that appears on focus.
- Rearrange important content instead of hiding it when a responsive layout can solve the problem.

## References

- [Bootstrap display utilities](https://getbootstrap.com/docs/5.3/utilities/display/)
