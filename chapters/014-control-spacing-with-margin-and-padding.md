# Chapter 014: Control Spacing with Margin and Padding

## What you will learn

You will distinguish margin from padding, use the Bootstrap spacing scale, control individual sides and logical directions, add responsive spacing, and choose between layout gaps and element margins.

## 1. Margin and padding are different

The CSS box model has content, padding, border, and margin:

```text
margin
  border
    padding
      content
```

- **Padding** is space inside the border, between the content and the border.
- **Margin** is space outside the border, between this element and nearby elements.

Example:

```html
<section class="p-3 mb-4 border">
  The panel has inner padding and space below it.
</section>
```

`p-3` adds padding inside the panel. `mb-4` adds margin below the panel. The border makes the difference easier to see.

## 2. Read the spacing class structure

The common class structure is:

```text
{property}{side}-{breakpoint}-{scale}
```

Parts are optional. For example:

```text
pt-2       padding on top, spacing step 2
mx-3       margin on both horizontal sides, spacing step 3
py-lg-5    padding on the vertical sides from lg upward, step 5
```

The number selects a value from the theme spacing scale. It is not necessarily a number of pixels. If a project customizes Sass variables, scale values can change.

## 3. Use spacing on all sides

No side abbreviation means all four sides:

```html
<div class="m-3">Margin on all sides</div>
<div class="p-4">Padding on all sides</div>
```

This is useful for a simple card or panel. If only one or two sides need space, use a directional class instead of adding unneeded spacing everywhere.

## 4. Use directional spacing

| Pattern | Result |
| --- | --- |
| `mt-*` | Margin at the top |
| `mb-*` | Margin at the bottom |
| `ms-*` | Margin at the logical start |
| `me-*` | Margin at the logical end |
| `mx-*` | Margin on both horizontal sides |
| `my-*` | Margin on both vertical sides |
| `pt-*` | Padding at the top |
| `pb-*` | Padding at the bottom |
| `ps-*` | Padding at the logical start |
| `pe-*` | Padding at the logical end |
| `px-*` | Padding on both horizontal sides |
| `py-*` | Padding on both vertical sides |

Examples:

```html
<h1 class="mb-3">Page title</h1>
<div class="px-4 py-2">Horizontal space and smaller vertical space</div>
<a class="ms-2" href="help.html">Help</a>
```

Start and end are logical directions. In right-to-left languages, they adapt to the writing direction. Prefer logical directions when the design means "beginning" or "ending" side rather than a physical left or right.

## 5. Understand the spacing scale

Bootstrap's spacing utilities provide a consistent scale of named steps. A simplified concept is:

| Scale | General size |
| --- | --- |
| `0` | Remove spacing |
| `1` | Very small |
| `2` | Small |
| `3` | Medium |
| `4` | Large |
| `5` | Very large |
| `auto` | Let automatic margin rules position the element |

Examples:

```html
<div class="p-0">No padding</div>
<div class="p-2">Small padding</div>
<div class="p-5">Large padding</div>
<div class="mx-auto">Automatic horizontal margins</div>
```

Use the scale to maintain rhythm across a page. Avoid selecting values by memorizing a presumed pixel count. The actual values come from the project's Bootstrap configuration.

## 6. Use automatic margins for centering

An element with a constrained width can be centered horizontally with automatic side margins:

```html
<div class="mx-auto" style="max-width: 30rem;">
  A centered content block
</div>
```

The block needs a width or maximum width smaller than its parent for the remaining space to be distributed on both sides. Without a width constraint, a block-level element often already fills its parent, so automatic margins may not be visible.

In a real stylesheet, define the width with a project class:

```html
<div class="mx-auto lesson-summary">A centered lesson summary</div>
```

```css
.lesson-summary {
  max-width: 30rem;
}
```

## 7. Change spacing at breakpoints

Add a breakpoint to change spacing when the layout has more room:

```html
<section class="p-3 p-md-5">
  Compact padding by default, more padding at medium widths and above.
</section>
```

Another example changes the gap below a heading:

```html
<h1 class="mb-2 mb-lg-4">Study plan</h1>
```

The heading has a smaller bottom margin on narrow screens and a larger one at the large breakpoint and above. Use this when the design actually needs a different rhythm at a different width.

Responsive horizontal padding example:

```html
<main class="px-3 px-xl-0">
  Content that uses mobile side padding and aligns with a wider container.
</main>
```

## 8. Use gap utilities for groups

If items are arranged with flex or grid, a `gap-*` utility often expresses the spacing between items more clearly than adding margins to each child:

```html
<div class="d-flex flex-wrap gap-3">
  <button class="btn btn-primary" type="button">Save</button>
  <button class="btn btn-outline-secondary" type="button">Preview</button>
  <a href="help.html">Help</a>
</div>
```

The gap separates items without needing to decide which child gets a trailing margin. It also works naturally when the flex row wraps.

Use margins when you want a particular element to create space relative to surrounding content, such as a heading's bottom margin or a section's top margin.

## 9. Choose margin or padding based on the goal

Ask what needs to move:

- If the text needs more room inside a colored card, increase padding.
- If the card needs more separation from another card, use a grid gap or margin.
- If a heading needs space before the next paragraph, add bottom margin to the heading or top margin to the paragraph, but avoid doing both unnecessarily.
- If a button group needs consistent space between children, use `gap`.

Example panel:

```html
<article class="card mb-4">
  <div class="card-body p-4">
    <h2 class="h5 mb-2">Practice question</h2>
    <p class="mb-0">Which layout should stack on a phone?</p>
  </div>
</article>
```

The card has outer space below it. Its body creates inner padding. The heading has room beneath it. The paragraph removes its default bottom margin because it is the last item in the panel.

## 10. Avoid negative spacing unless you understand the effect

Some spacing scales support negative margin values. Negative margins pull an element outward and can be useful for a deliberate overlapping design. They can also cause clipping, overlap, or horizontal scrolling.

Before using a negative margin, check:

- Does the element overlap another element at every width?
- Does it create page-level overflow?
- Does it hide text or controls?
- Is a grid gutter or flex layout a simpler solution?

For a beginner project, prefer containers, grid gutters, padding, and gap utilities. Use a negative margin only when the design has a clear reason and has been tested responsively.

## 11. Spacing and margin collapse

In ordinary CSS block flow, vertical margins can sometimes collapse, where adjacent margins combine rather than add. Bootstrap spacing utilities still create CSS margins, so familiar CSS margin behavior can apply.

If two adjacent sections have `mb-4` and `mt-4`, do not assume the visual gap is always exactly the sum of both values. Inspect the rendered layout. A parent layout using flex or grid, or using padding and gap, can produce more predictable spacing for grouped items.

## 12. Common spacing mistakes

### Using padding to separate two separate cards

Padding creates internal space. Use a row gutter, `gap`, or margin for separation between cards.

### Using margin where content needs internal room

If text touches the inside of a colored card, add padding to the card body.

### Applying spacing to every side

`p-4` may add unwanted space below the last element or on a side where it is not needed. Choose directional utilities when appropriate.

### Treating scale numbers as exact pixels

They are theme steps. Check the actual project configuration if exact dimensions matter.

### Adding margins to every flex child

Use a gap utility for consistent spacing between items, especially when wrapping.

## 13. Exercises with solutions

### Exercise 1: Decode a class

What does `py-4` request?

**Solution:** Padding on the vertical sides, meaning top and bottom, using spacing step 4.

### Exercise 2: Add space between cards

Two cards are grid columns. Should you add padding to each card to create space between them, or use a grid gutter?

**Solution:** Use a grid gutter to separate the columns. Add padding inside the card separately if its content needs room from the card edge.

### Exercise 3: Add responsive padding

Use spacing step 2 by default and step 4 from the large breakpoint upward.

**Solution:**

```html
<section class="p-2 p-lg-4">Content</section>
```

### Exercise 4: Center a narrow block

What additional condition is needed for `mx-auto` to visibly center a block?

**Solution:** The block must be narrower than its parent, for example through a width or maximum width.

### Exercise 5: Space toolbar items

What is a clear way to create consistent space between wrapping toolbar buttons?

**Solution:** Put the buttons in a flex container with `flex-wrap` and a `gap-*` utility.

## 14. Solved coding challenge: balanced lesson panel

### Challenge

Create a lesson panel with a heading, two paragraphs, and an action link. Give the panel comfortable inner padding, separate it from the next panel, use less padding on narrow screens, and make the final paragraph have no extra bottom margin.

### Solution

```html
<article class="card mb-4">
  <div class="card-body p-3 p-md-4">
    <h2 class="h5 mb-3">Spacing utilities</h2>
    <p>Margin adds space outside an element. Padding adds space inside it.</p>
    <p class="mb-3">Use a consistent scale and test the result at different widths.</p>
    <a href="spacing-exercises.html">Practice spacing</a>
  </div>
</article>
```

The card's outer `mb-4` separates it from the next card. The body has compact base padding and more padding from `md` upward. The heading has bottom margin. The second paragraph has spacing before the link. If the link should be the final item without additional spacing, its inline style does not add a bottom margin.

### How to verify it

- Text has room inside the card border.
- Separate cards have a visible gap.
- Padding grows at the intended breakpoint.
- The class list does not add unnecessary spacing on every side.
- The panel remains comfortable to read on a narrow viewport.

## Chapter checkpoint

You are ready for Chapter 015 if you can explain margin versus padding, decode a directional spacing class, and choose when a gap utility is clearer than child margins.

## Quick recap

- Margin is outside an element; padding is inside its border.
- Spacing classes combine a property, direction, optional breakpoint, and scale step.
- Start and end are logical directions that adapt to writing direction.
- Responsive spacing changes at named breakpoints.
- Use `gap` for space between flex or grid items and padding for room inside a component.
- Treat negative margins carefully and verify the actual result in the browser.

## References

- [Bootstrap spacing utilities](https://getbootstrap.com/docs/5.3/utilities/spacing/)
