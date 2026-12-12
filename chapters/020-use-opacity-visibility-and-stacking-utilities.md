# Chapter 020: Use Opacity, Visibility, and Stacking Utilities

## What you will learn

You will control element opacity, distinguish visibility from display, understand how stacking contexts limit `z-index`, and plan a simple layer order for menus, sticky headers, and overlays.

## 1. Opacity changes transparency

Opacity describes how see-through an element is. Bootstrap offers common opacity utilities:

```html
<div class="opacity-100">Fully visible</div>
<div class="opacity-75">Slightly transparent</div>
<div class="opacity-50">Half opacity</div>
<div class="opacity-25">More transparent</div>
<div class="opacity-0">Fully transparent</div>
```

Opacity affects the entire element and its descendants. A transparent parent also makes its text, icons, and buttons transparent.

Example:

```html
<div class="opacity-50 bg-primary text-white p-3">
  Both the background and the text become transparent.
</div>
```

That may reduce text contrast. If you only want a translucent background, change the background color itself with an alpha value instead of lowering the opacity of the entire element.

## 2. Use opacity for decoration, not essential text

Opacity can create a subtle inactive appearance or decorative overlay:

```html
<img class="opacity-75" src="assets/images/texture.jpg" alt="">
```

Do not make essential instructions or controls too faint. A disabled control should be clearly disabled through its actual disabled state and should still be distinguishable. Opacity alone does not prevent activation or change accessibility semantics.

For a disabled button, use the actual HTML state:

```html
<button class="btn btn-primary" type="button" disabled>
  Saving is unavailable
</button>
```

The disabled attribute changes behavior. A low-opacity class only changes appearance.

## 3. Opacity, visibility, and display are different

| Technique | Visual result | Layout space | Typical accessibility result |
| --- | --- | --- | --- |
| `opacity-0` | Fully transparent, but can still be seen by focus or hit testing | Remains | Usually still present and potentially interactive |
| `invisible` | Not visible | Remains | Hidden visually; behavior depends on visibility semantics |
| `d-none` | Not displayed | Removed | Typically removed from accessibility presentation |
| `visually-hidden` | Hidden visually but available to assistive tech | Does not take ordinary visual space | Intended to remain available to assistive tech |

Do not use these options interchangeably. Choose based on both layout and interaction behavior.

### Example: transparent but still interactive is confusing

```html
<button class="opacity-0" type="button">Invisible button</button>
```

The button may still occupy space and receive interaction even though a sighted user cannot see it. Avoid this pattern for ordinary controls.

## 4. Use visibility to preserve layout space

The `invisible` utility hides an element while keeping its layout space:

```html
<div class="d-flex align-items-center gap-2">
  <span class="badge text-bg-success">Saved</span>
  <span class="invisible">Status placeholder</span>
</div>
```

This can prevent a small layout shift, but dynamic status messages should be updated deliberately. Do not leave invisible text that creates confusing accessible output or unnecessary blank space.

If content should not participate in the layout, use a display utility such as `d-none`. If content should be available only to assistive technology, use a visually hidden utility.

## 5. Understand `z-index`

`z-index` controls which overlapping positioned or flex/grid items appear in front. Bootstrap includes z-index utilities for common layer levels. The available scale depends on the version and configuration.

Simplified idea:

```text
Higher stacking level: dialog or modal overlay
Middle stacking level: dropdown or popover
Lower stacking level: sticky header
Page content: ordinary document flow
```

Example class pattern:

```html
<div class="position-relative z-1">A raised content layer</div>
```

Check the project's available z-index utility names and values. Do not guess that an arbitrary numeric class exists.

## 6. A larger z-index does not always win

Elements are grouped into stacking contexts. A child is compared within its own context. A very large child `z-index` cannot always escape a parent stacking context that sits behind another context.

Some CSS properties can create a new stacking context, including positioned elements with certain z-index values, transforms, opacity values below one, filters, and other containment properties. This means an opacity effect can also affect layering behavior.

When an element appears behind another, inspect the full ancestor chain rather than continually increasing its number:

1. Is the element positioned or participating in a stacking context?
2. Which ancestor creates the nearest stacking context?
3. Is that parent context itself above or below the competing element?
4. Is overflow clipping the element regardless of its stacking level?
5. Does a component such as a modal manage its own layer order?

## 7. Plan a layer scale

Use a small, documented layer scale rather than arbitrary values everywhere. For example:

```text
Base page content:      normal flow
Sticky page header:     low elevated layer
Dropdown menu:          above the header
Dialog backdrop:        above ordinary content
Dialog panel:           above its backdrop
```

Bootstrap components may already define layers for their interactive behavior. If you customize them, follow the framework's layer relationships so a dropdown does not appear behind a navbar or a dialog behind its backdrop.

## 8. Respect clipping and focus

`z-index` cannot make a child visible outside a parent that clips it with `overflow: hidden`. A dropdown menu can be cut off even with a high z-index. Fix the overflow context or move the menu to an appropriate layer rather than stacking more values.

Also verify that focus outlines are not clipped. A keyboard focus indicator can extend outside a control's border. A parent with hidden overflow may cut off that indicator.

## 9. Responsive opacity and stacking

Some utilities can change at breakpoints when the framework provides responsive variants. Use responsive visibility or opacity only when the design requires it, and verify each state.

If an element is hidden on narrow screens, provide an alternate way to access its information or action. Opacity should not be the only signal that an element is disabled or inactive.

## 10. Common mistakes

### Using opacity to simulate disabled behavior

Low opacity does not disable clicks or keyboard interaction. Use the real disabled state or appropriate interaction logic.

### Hiding an item with opacity zero

The item can still take space and remain interactive. Use the correct display, visibility, or visually hidden pattern.

### Raising z-index repeatedly

Check stacking contexts and overflow first. A larger number may not escape a parent context.

### Applying opacity to a parent to fade only its background

This fades all its children too. Use a translucent background color or a separate decorative layer.

### Assuming a utility class exists

Check the version and configuration. Utility names and scales can differ.

## 11. Exercises with solutions

### Exercise 1: Fade only the background

You want a translucent panel behind readable text. Should you apply `opacity-50` to the whole panel?

**Solution:** No. That also makes the text translucent. Set alpha on the background color or use a separate background layer.

### Exercise 2: Hide and remove space

Which technique removes an element from layout: opacity zero, invisible, or `d-none`?

**Solution:** `d-none` removes the element from layout. Opacity zero and `invisible` retain layout space.

### Exercise 3: Make a button truly disabled

Is a class that lowers opacity enough to disable a button?

**Solution:** No. Add the HTML `disabled` attribute to a button when it should be disabled. Opacity only affects appearance.

### Exercise 4: Fix a menu behind a panel

What should you inspect before increasing a menu's z-index?

**Solution:** Inspect the stacking contexts of the menu and its ancestors, parent overflow clipping, and the layer relationship of the competing panel.

### Exercise 5: Keep hidden context available to screen readers

Which type of utility is intended for short text that should be visually hidden but remain available to assistive technology?

**Solution:** Use a visually hidden utility, such as `visually-hidden`.

## 12. Solved coding challenge: layer a notification badge

### Challenge

Create a card with an image and a notification badge that appears above the image. Keep the badge readable, do not fade the whole card, and ensure the badge is not clipped.

### Solution

```html
<article class="card">
  <div class="position-relative">
    <img class="card-img-top" src="assets/images/lesson.jpg" alt="A learner reading a course lesson">
    <span class="position-absolute top-0 end-0 m-2 badge text-bg-danger">
      New
      <span class="visually-hidden">lesson available</span>
    </span>
  </div>
  <div class="card-body">
    <h2 class="h5 card-title">Responsive layouts</h2>
    <p class="card-text">Build layouts that adapt to available space.</p>
  </div>
</article>
```

The image wrapper creates the positioning context. The badge is positioned at the upper end corner. The card does not clip overflow, and its content is fully opaque. The badge text communicates that the lesson is new.

### How to verify it

- Confirm the badge stays in the image's corner at different widths.
- Confirm the card does not clip the badge or keyboard focus.
- Confirm the text remains readable against the badge background.
- Confirm no hidden button remains interactive behind the card content.

## Chapter checkpoint

You are ready for Chapter 021 if you can distinguish opacity, visibility, display, and visually hidden content, and explain why stacking contexts can defeat a large z-index value.

## Quick recap

- Opacity fades the element and all its descendants.
- Opacity alone does not disable behavior.
- `d-none`, `invisible`, and `visually-hidden` have different layout and accessibility effects.
- Z-index is constrained by stacking contexts and can be defeated by clipping overflow.
- Plan a small layer scale for headers, menus, and overlays.
- Verify hidden states, keyboard focus, and component overlap at several widths.

## References

- [Bootstrap opacity utilities](https://getbootstrap.com/docs/5.3/utilities/opacity/)
