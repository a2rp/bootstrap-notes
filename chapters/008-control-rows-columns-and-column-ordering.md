# Chapter 008: Control Rows, Columns, and Column Ordering

## What you will learn

This chapter expands grid skills with row alignment, column alignment, ordering, and offsets. You will learn how to position columns visually while preserving a sensible source order for reading and keyboard use.

## 1. Review the grid structure

Rows group columns. Columns contain the page content:

```html
<div class="container">
  <div class="row">
    <div class="col">First area</div>
    <div class="col">Second area</div>
  </div>
</div>
```

Use one row for content areas that should share a horizontal layout. Start another row when the next group should have an independent column arrangement.

## 2. Align columns along the row's cross-axis

Flex alignment utilities can align columns vertically within a row. The row can align all its columns using `align-items-*`:

```html
<div class="row align-items-start">
  <div class="col">Short content</div>
  <div class="col">A taller column with more text.</div>
</div>
```

Common values include `start`, `center`, and `end`:

```html
<div class="row align-items-center">
  <div class="col">Title</div>
  <div class="col">Description with more lines of text</div>
  <div class="col">Action</div>
</div>
```

The columns align vertically relative to the row's available cross-axis space. The exact visible effect depends on the height of the row and its contents. If the columns have only single-line content and the row has no extra height, there may be little visible difference.

## 3. Align one column differently

Use an `align-self-*` utility on an individual column when it should not follow the row's shared alignment:

```html
<div class="row" style="min-height: 10rem;">
  <div class="col align-self-start">Top</div>
  <div class="col align-self-center">Middle</div>
  <div class="col align-self-end">Bottom</div>
</div>
```

This example gives the row height so the differences are visible. In a real project, put such sizing in a stylesheet rather than adding repeated inline styles.

Responsive variants can change alignment at a breakpoint:

```html
<div class="row align-items-start align-items-md-center">
  <div class="col">A content area</div>
  <div class="col">Another area</div>
</div>
```

The row starts with start alignment and changes to centered alignment from `md` upward.

## 4. Control horizontal distribution

Because rows use flex layout, justification utilities can distribute columns along the main axis. Common patterns include:

```html
<div class="row justify-content-start">...</div>
<div class="row justify-content-center">...</div>
<div class="row justify-content-end">...</div>
<div class="row justify-content-between">...</div>
<div class="row justify-content-around">...</div>
<div class="row justify-content-evenly">...</div>
```

Example with two narrow columns centered in the row:

```html
<div class="row justify-content-center">
  <div class="col-4">Search</div>
  <div class="col-4">Filter</div>
</div>
```

The columns occupy 8 of 12 units in total, leaving space for the row to distribute around them. If the columns fill the entire row, a justification class may not create visible extra spacing.

## 5. Offset a column

Offsets create an empty gap before a column by shifting it across a number of grid units:

```html
<div class="row">
  <div class="col-md-6 offset-md-3">Centered half-width panel</div>
</div>
```

The column uses 6 units and the offset uses 3, leaving another 3 units after it. This centers the half-width column in a 12-unit row at the `md` breakpoint and wider.

Another example:

```html
<div class="row">
  <div class="col-md-4 offset-md-2">A panel with a left offset</div>
  <div class="col-md-4">A second panel</div>
</div>
```

At `md` and above, the offset plus columns use 10 units, leaving 2 unused units at the row end. Check both widths and offsets together to ensure the layout matches your intent.

## 6. Reorder columns visually

Order utilities can change the visual position of columns without moving their source position:

```html
<div class="row">
  <main class="col-md-8 order-md-2">Main article</main>
  <aside class="col-md-4 order-md-1">Related links</aside>
</div>
```

At `md` and above, the related links are visually placed first, followed by the article. The DOM order remains article then related links. This difference can confuse screen reader and keyboard users because their reading order may not match the visual order.

Prefer writing HTML in the order that makes sense when read from top to bottom. Use visual ordering only when the result remains understandable for people who navigate the source order.

### Change order at a breakpoint

```html
<div class="row">
  <div class="col order-2 order-md-1">Details</div>
  <div class="col order-1 order-md-2">Summary</div>
</div>
```

This changes the visual order from the base layout to the `md` layout. Before using it, ask whether the source order can instead be written to match the desired order at all widths.

## 7. Use rows for separate groups

Do not force unrelated sets of columns into one row. Separate them into clear groups:

```html
<div class="container">
  <section class="row g-3" aria-label="Featured lessons">
    <article class="col-md-4">Layout</article>
    <article class="col-md-4">Forms</article>
    <article class="col-md-4">Components</article>
  </section>

  <section class="row g-3 mt-4" aria-label="Additional lessons">
    <article class="col-md-6">Accessibility</article>
    <article class="col-md-6">Testing</article>
  </section>
</div>
```

Each row can have its own number of columns, gaps, and alignment. A row is a layout group, not merely a decoration class.

## 8. Avoid layout hacks with empty columns

Sometimes a learner adds an empty column just to push another column toward the center:

```html
<div class="row">
  <div class="col-3"></div>
  <div class="col-6">Centered area</div>
  <div class="col-3"></div>
</div>
```

This works visually, but empty columns add unnecessary markup and may confuse assistive technology or future maintainers. Prefer an offset or a justification utility:

```html
<div class="row">
  <div class="col-6 offset-3">Centered area</div>
</div>
```

or:

```html
<div class="row justify-content-center">
  <div class="col-6">Centered area</div>
</div>
```

Choose the method that most clearly expresses the relationship.

## 9. Use alignment for a real content need

Alignment utilities should support a design purpose. Examples:

- Center a small group of action controls when the surrounding space is wider.
- Vertically center a logo and a search field in a header row.
- Align a short status label with a taller description.
- Place a call-to-action at the end of a row when the visual and reading orders still match.

Do not add alignment classes simply because they exist. First decide the desired layout and then use the smallest set of classes that expresses it.

## 10. Common mistakes

### Assuming alignment works without extra space

Alignment needs free space or a row height to make a visible difference. Check the actual row dimensions.

### Reordering only for appearance

Visual order can disagree with keyboard or assistive reading order. Prefer meaningful source order and test any responsive reordering.

### Forgetting the offset in the width total

An offset uses horizontal grid space too. Add the column width and offset when checking whether the layout fits.

### Using empty columns as spacers

Empty columns create visual space but add needless elements. Use offsets, margins, or justification when appropriate.

### Overusing one row

Separate unrelated layout groups into separate rows so each has a clear structure.

## 11. Exercises with solutions

### Exercise 1: Center a half-width column

Create a half-width column centered in a row from the medium breakpoint upward.

**Solution:**

```html
<div class="row">
  <div class="col-md-6 offset-md-3">Centered panel</div>
</div>
```

### Exercise 2: Center a short group

Two columns use 3 units each. How can the pair be centered in the row?

**Solution:** Center the row's content with a justification utility.

```html
<div class="row justify-content-center">
  <div class="col-3">First</div>
  <div class="col-3">Second</div>
</div>
```

### Exercise 3: Check a width and offset

A column uses 5 units and its offset uses 4 units. How many grid units remain after it in a 12-unit row?

**Solution:** 12 - 5 - 4 = 3 units remain.

### Exercise 4: Reading order

The HTML puts a main article before the sidebar, but an order class puts the sidebar visually first. What should you check?

**Solution:** Check that the visual order and reading or keyboard order still make sense. Prefer changing the HTML source order if possible, and test with keyboard navigation and assistive technology.

### Exercise 5: Align columns vertically

Which utility family can align all columns vertically within a row, and which can align one column individually?

**Solution:** Use `align-items-*` on the row to align all columns, or `align-self-*` on one column to align it individually.

## 12. Solved coding challenge: aligned page header

### Challenge

Build a header with a site title on the left and two action links on the right at wider sizes. On narrow screens, let the content stack. Keep the source order logical and avoid empty columns.

### Solution

```html
<header class="container py-3">
  <div class="row align-items-center g-3">
    <div class="col-12 col-md">
      <a class="fw-bold text-decoration-none" href="index.html">Study Notes</a>
    </div>
    <nav class="col-12 col-md-auto" aria-label="Primary navigation">
      <div class="d-flex flex-wrap gap-3">
        <a href="chapters.html">Chapters</a>
        <a href="about.html">About</a>
      </div>
    </nav>
  </div>
</header>
```

At narrow widths, the title and navigation each take a full row. From `md` upward, the title uses the remaining flexible width and the navigation takes only the width it needs. `align-items-center` aligns the row items vertically. The source order is title then navigation, which is also a sensible reading order. No empty spacer column is needed.

### How to verify it

- On a narrow screen, the site title comes before the links.
- On a wider screen, the title and navigation share a row.
- The links remain usable when they wrap.
- Keyboard focus follows the same logical sequence as the page content.

## Chapter checkpoint

You are ready for Chapter 009 if you can center a column with an offset or row justification, explain the difference between row alignment and individual column alignment, and identify the accessibility risk of visual reordering.

## Quick recap

- Rows can align columns vertically and distribute them horizontally.
- `align-items-*` affects the row's columns; `align-self-*` affects an individual column.
- Offsets consume grid space, so include them in width calculations.
- Order utilities change visual order without changing DOM order.
- Keep source order meaningful for keyboard and assistive navigation.
- Use separate rows for separate layout groups and avoid empty spacer columns.

## References

- [Bootstrap grid system](https://getbootstrap.com/docs/5.3/layout/grid/)
