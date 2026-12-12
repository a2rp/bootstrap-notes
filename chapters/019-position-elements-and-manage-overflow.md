# Chapter 019: Position Elements and Manage Overflow

## What you will learn

You will use Bootstrap position utilities, understand the difference between normal flow and positioned elements, place a badge over an icon, create a sticky section heading, and manage overflowing content without hiding important information.

## 1. Normal flow comes first

By default, elements participate in normal document flow. Block elements stack, inline content flows within lines, and the next element follows the previous one. This behavior is usually the easiest to maintain across screen sizes.

Position utilities change how an element is placed. Use them only when normal flow, grid, or flex layout cannot express the relationship clearly.

## 2. Positioning types

Common CSS position values are:

| Value | Beginner meaning |
| --- | --- |
| `static` | Normal flow, the default. |
| `relative` | Remains in flow and can become the reference for positioned children. |
| `absolute` | Removed from normal flow and positioned relative to a positioned ancestor. |
| `fixed` | Positioned relative to the viewport and stays there while the page scrolls. |
| `sticky` | Behaves like normal flow until a scroll threshold, then sticks within its scrolling context. |

Bootstrap provides utilities for these common values:

```html
<div class="position-static">Static</div>
<div class="position-relative">Relative</div>
<div class="position-absolute">Absolute</div>
<div class="position-fixed">Fixed</div>
<div class="position-sticky">Sticky</div>
```

Choosing the position value is only one part of the layout. Offsets, parent positioning, stacking, and overflow also affect the result.

## 3. Position a badge over an image

An absolutely positioned child is often placed inside a relatively positioned parent:

```html
<div class="position-relative d-inline-block">
  <img class="rounded" src="assets/images/avatar.jpg" alt="Portrait of Mina Patel" width="96" height="96">
  <span class="position-absolute top-0 start-100 translate-middle badge rounded-pill text-bg-danger">
    3
    <span class="visually-hidden">unread notifications</span>
  </span>
</div>
```

The parent uses `position-relative` so the badge is positioned relative to the image wrapper instead of an unrelated ancestor. The badge uses absolute positioning and edge utilities. The transform utility moves it half of its own size beyond the chosen point.

The visible number is not enough to explain the badge to every user, so the example includes visually hidden context.

## 4. Use offsets with a positioned element

Position utilities can set an element near an edge:

```html
<div class="position-relative">
  <span class="position-absolute top-0 start-0">Upper start</span>
  <span class="position-absolute top-0 end-0">Upper end</span>
  <span class="position-absolute bottom-0 start-0">Lower start</span>
  <span class="position-absolute bottom-0 end-0">Lower end</span>
</div>
```

The parent needs a height or content region large enough for the positions to be visible. Logical `start` and `end` directions adapt to right-to-left layouts.

Example with a defined component region:

```html
<div class="position-relative border rounded p-5">
  <p class="mb-0">Status panel content</p>
  <span class="position-absolute top-0 end-0 badge text-bg-success m-2">Ready</span>
</div>
```

The panel's padding gives the content room, and the status badge is placed in the upper end corner.

## 5. Keep a header fixed to the viewport

Fixed positioning removes the element from normal flow and anchors it to the viewport. A fixed header can cover content unless the page reserves space for it.

```html
<header class="position-fixed top-0 start-0 end-0 bg-white border-bottom">
  <div class="container py-2">Fixed site header</div>
</header>
```

Because the header is out of flow, add enough top padding to the page content or use a layout pattern that prevents the first content from sitting underneath it:

```html
<main class="container pt-5">
  <h1>Page title</h1>
</main>
```

The exact offset should account for the header's actual height. Test at zoomed text sizes and narrow widths because the header can become taller.

## 6. Use sticky positioning for local context

Sticky positioning can keep a small navigation or section label visible while the user scrolls:

```html
<nav class="position-sticky top-0 bg-white border-bottom p-2" aria-label="Lesson sections">
  <a href="#setup">Setup</a>
  <a href="#practice">Practice</a>
</nav>
```

Sticky positioning needs an offset such as `top-0` to know when to stick. It remains constrained by its containing block and can be affected by scrolling ancestors and overflow settings.

Do not make a large panel sticky if it blocks much of the page on small screens. Sticky elements should not cover focused controls or headings.

## 7. Manage stacking with z-index utilities

When positioned elements overlap, their stacking order determines which appears above the other. Bootstrap provides z-index utilities for common layering needs, but the full CSS stacking context rules still apply.

Common z-index levels are intended for interface layers such as sticky elements, fixed navigation, and overlays. Avoid assigning arbitrary high values to everything. A child cannot always escape its parent's stacking context merely by using a very large z-index.

If an element appears behind another, inspect:

- Whether each element is positioned or participates in a stacking context.
- Whether a parent has a transform, opacity, or other property that creates a stacking context.
- Whether a parent clips descendants with overflow.
- Whether a modal or overlay should be above the current layer.

## 8. Choose overflow behavior

Overflow utilities determine what happens when content exceeds an element's box:

```html
<div class="overflow-auto">Scroll only when needed</div>
<div class="overflow-hidden">Clip content beyond the box</div>
<div class="overflow-visible">Allow content to extend outside</div>
<div class="overflow-scroll">Always show a scrolling area where supported</div>
```

Apply overflow to a region with a deliberate size constraint. On a content-driven element with no size limit, overflow classes may have no visible effect.

For a wide table, a horizontal scrolling wrapper is often better than making the whole page scroll sideways. For code examples, a scrollable code region may preserve line formatting while keeping the rest of the page within the viewport.

## 9. Do not clip important content

`overflow-hidden` can cut off text, focus indicators, menus, and shadows. Use it only when clipping is intentional, such as a thumbnail crop or a decorative shape.

Example of a deliberate image crop:

```html
<div class="overflow-hidden rounded-3">
  <img class="w-100" src="assets/images/workspace.jpg" alt="A learner's study desk">
</div>
```

If the image is cropped to a fixed height, pair it with an appropriate `object-fit` style and ensure the crop does not remove important image information.

## 10. Responsive positioning choices

Absolute and fixed positioning can be useful, but it is easy to make them overlap content at a narrow width. A responsive layout can change how an element is positioned:

```html
<div class="position-relative position-md-static">
  <div class="position-absolute top-0 end-0 position-md-static">
    Optional status
  </div>
</div>
```

Before using a responsive position override, test whether flex or grid can solve the problem more simply. A status label in a flex row is often easier to keep readable than an absolutely placed label.

## 11. Common position and overflow mistakes

### Absolute child has the wrong reference point

Add `position-relative` to the intended parent. Otherwise, the child may position itself relative to another ancestor or the initial containing block.

### Fixed header covers page content

Remember that a fixed element leaves normal flow. Reserve space or use a sticky pattern that remains in flow.

### Sticky item never sticks

Check that an offset is defined, that the parent is tall enough, and that a scrolling ancestor or overflow setting is not changing the sticky context.

### Menus are clipped

An ancestor with `overflow-hidden` can clip a dropdown or popover. Inspect parent overflow and stacking contexts.

### Using huge z-index values everywhere

Create a simple layer plan and set values only where needed. Stacking contexts can limit the effect of a large value.

## 12. Exercises with solutions

### Exercise 1: Choose a parent position

An absolute badge should stay near the corner of an image. What position should the image wrapper usually have?

**Solution:** `position-relative`, so the badge is positioned against the wrapper.

### Exercise 2: Reserve space for a fixed header

Why can the first heading appear behind a fixed header?

**Solution:** A fixed element is removed from normal flow, so the content does not automatically move down. Add enough space or use a different positioning pattern.

### Exercise 3: Fix an invisible sticky item

Name two checks when a sticky navigation bar does not stick.

**Solution:** Ensure it has an offset such as `top-0`, and check the height and overflow behavior of its containing and scrolling ancestors.

### Exercise 4: Handle a wide table

Should a wide table usually make the whole page scroll horizontally, or should its own region handle the horizontal scroll?

**Solution:** Prefer a responsive table wrapper so scrolling is localized to the table region.

### Exercise 5: Diagnose a clipped dropdown

A dropdown opens but its bottom is cut off. What kind of ancestor style should you inspect?

**Solution:** Inspect ancestor overflow values, especially `overflow-hidden`, and check the stacking context and z-index relationships.

## 13. Solved coding challenge: notification badge without overlap

### Challenge

Create a profile image with a notification count in its upper-right corner. Make the image wrapper the positioning reference, give the count a useful accessible description, and avoid clipping the badge.

### Solution

```html
<a class="d-inline-block position-relative text-decoration-none" href="notifications.html">
  <img
    class="rounded-circle"
    src="assets/images/avatar.jpg"
    alt="Notifications for Mina Patel"
    width="56"
    height="56">
  <span class="position-absolute top-0 start-100 translate-middle badge rounded-pill text-bg-danger">
    3
    <span class="visually-hidden">unread notifications</span>
  </span>
</a>
```

The anchor is the positioning reference and remains a navigation link. The badge is absolutely positioned over its corner. There is no overflow clipping on the parent. The image alternative identifies whose notifications are being opened, and the visually hidden text explains the count.

### How to verify it

- The badge remains attached to the image at different widths.
- It is not clipped by the link or another parent.
- The link has a useful accessible name.
- The badge does not obscure the person's face or important image content.

## Chapter checkpoint

You are ready for Chapter 020 if you can explain the difference between fixed and sticky positioning, identify the intended containing block for an absolute child, and choose when overflow should be scrollable or clipped.

## Quick recap

- Prefer normal flow, flex, or grid before positioning elements manually.
- A relative parent is a common reference for an absolute child.
- Fixed elements leave normal flow; sticky elements remain constrained by their scroll context.
- Z-index works within stacking contexts and should be planned rather than guessed.
- Overflow can create scrolling or clip content, focus rings, and menus.
- Test positioned layouts at narrow widths and with keyboard focus.

## References

- [Bootstrap position utilities](https://getbootstrap.com/docs/5.3/utilities/position/)
