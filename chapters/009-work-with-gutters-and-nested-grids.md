# Chapter 009: Work with Gutters and Nested Grids

## What you will learn

You will learn what grid gutters are, control horizontal and vertical gaps, choose responsive spacing, create a nested grid inside a column, and diagnose common overflow and alignment issues.

## 1. What is a gutter?

A gutter is the space between grid columns and rows. It keeps cards, text blocks, and controls from touching each other. Bootstrap creates this space as part of the grid system, so columns can align with the row while their contents retain comfortable spacing.

Without gutters, three cards can look crowded:

```text
+----------++----------++----------+
| Card one || Card two || Card three|
+----------++----------++----------+
```

With a visible gap, each card has room to breathe:

```text
+----------+  +----------+  +----------+
| Card one |  | Card two |  | Card three|
+----------+  +----------+  +----------+
```

## 2. Set the row's horizontal and vertical gutters

Use the `g-*` utilities to control both directions:

```html
<div class="row g-3">
  <div class="col-md-6">First card</div>
  <div class="col-md-6">Second card</div>
</div>
```

The number refers to the spacing scale configured by the framework. It is not a pixel value. The same scale is used by many margin and padding utilities.

Separate the directions when needed:

```html
<div class="row gx-4 gy-3">
  <div class="col-md-6">First card</div>
  <div class="col-md-6">Second card</div>
  <div class="col-md-6">Third card</div>
  <div class="col-md-6">Fourth card</div>
</div>
```

- `gx-4` sets the horizontal gutter.
- `gy-3` sets the vertical gutter.

This is useful when cards need more space side to side than top to bottom, or when they wrap into multiple rows.

## 3. Use responsive gutter sizes

The gutter can change at a breakpoint:

```html
<div class="row g-2 g-md-4">
  <div class="col-6">One</div>
  <div class="col-6">Two</div>
</div>
```

This uses a smaller gap in the base layout and a larger gap from `md` upward. Responsive gutter choices are useful when the screen is narrow and every bit of space matters.

Use responsive spacing to solve a real constraint. If controls become too close to tap on a phone, do not reduce the gutter just to fit more items in one row. Let the layout wrap instead.

## 4. Choose a useful gutter for the content

Different content needs different spacing:

- Small form controls in a dense toolbar may use a compact gap.
- Cards with text often need a medium gap.
- Large dashboard panels may need a larger gap.
- Repeated rows may need vertical spacing even when horizontal spacing is small.

Example with horizontal and vertical controls:

```html
<div class="row gx-2 gy-4">
  <div class="col-sm-6 col-lg-3">Card one</div>
  <div class="col-sm-6 col-lg-3">Card two</div>
  <div class="col-sm-6 col-lg-3">Card three</div>
  <div class="col-sm-6 col-lg-3">Card four</div>
</div>
```

At narrow widths, the cards use the full row. At the small breakpoint they form pairs. At large widths they form four columns. The horizontal gap stays compact, while rows have more vertical separation.

## 5. Remove gutters only with a reason

Use `g-0` to remove all grid gutters:

```html
<div class="row g-0">
  <div class="col-6">Left image</div>
  <div class="col-6">Right image</div>
</div>
```

This can create a flush image pair or a seamless color split. It is usually not appropriate for text-heavy cards or form controls because the content may feel crowded. If you remove the grid gutter, add padding inside the content when it needs separation from its neighbors or the viewport edge.

Example where the row has no gutter but each content block has inner padding:

```html
<div class="row g-0">
  <section class="col-md-6 p-3 bg-light">First panel</section>
  <section class="col-md-6 p-3 bg-secondary text-white">Second panel</section>
</div>
```

The columns meet at the boundary, while their text is padded inside each panel.

## 6. Understand why rows can extend beyond a container

Bootstrap rows use gutter handling that balances the column padding. This can involve negative margins on the row. That is why a row should be placed inside a matching container or another layout wrapper that accounts for it.

If a row sits outside its expected parent, the page may show a horizontal scrollbar or content aligned too close to the browser edge. The first fix is usually to correct the container-row-column structure, not to add `overflow-x: hidden` to the whole page.

Correct pattern:

```html
<div class="container">
  <div class="row g-3">
    <div class="col-md-6">First</div>
    <div class="col-md-6">Second</div>
  </div>
</div>
```

Incorrectly detached row:

```html
<div class="row">
  <div class="col">A column without its expected layout parent</div>
</div>
```

There can be valid custom layouts where a row is wrapped by a different parent, but its gutter behavior must be accounted for.

## 7. Nest a grid only inside a column

A nested grid divides the space inside an existing column:

```html
<div class="container">
  <div class="row g-4">
    <main class="col-lg-8">
      <h1>Course page</h1>
      <div class="row g-3">
        <section class="col-sm-6">Lesson summary</section>
        <section class="col-sm-6">Practice activity</section>
      </div>
    </main>
    <aside class="col-lg-4">Related topics</aside>
  </div>
</div>
```

The inner row lives inside the main column. Its two columns divide the width available to that main region, not the width of the whole viewport. Its gutter is local to the nested group.

## 8. Choose between a nested grid and a flex layout

Use a nested grid when the inner content needs its own row and column relationships, especially when those relationships change at breakpoints.

Use a flex utility when the goal is a simple one-dimensional arrangement, such as placing an icon beside a label or keeping a row of controls together:

```html
<div class="d-flex align-items-center gap-2">
  <span aria-hidden="true">*</span>
  <span>Required field</span>
</div>
```

Do not create another grid level just to put two small elements beside one another. Choose the simplest layout tool that matches the structure.

## 9. Combine card content with grid gutters

```html
<div class="container py-4">
  <div class="row row-cols-1 row-cols-md-2 row-cols-xl-3 gx-4 gy-4">
    <div class="col">
      <article class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">Grid basics</h2>
          <p class="card-text">Learn rows, columns, and widths.</p>
        </div>
      </article>
    </div>
    <div class="col">
      <article class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">Gutter basics</h2>
          <p class="card-text">Create consistent space between items.</p>
        </div>
      </article>
    </div>
    <div class="col">
      <article class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">Responsive layout</h2>
          <p class="card-text">Adapt the card count to available width.</p>
        </div>
      </article>
    </div>
  </div>
</div>
```

The row chooses the number of columns at different widths. The `gx-*` and `gy-*` classes keep horizontal and vertical spacing consistent. The card's own padding comes from its body, while the row gutter separates cards from each other.

## 10. Common gutter and nesting problems

### Cards touch each other

Add a row gutter such as `g-3` or separate horizontal and vertical gutter utilities.

### Gaps are too large on a phone

Use a smaller base gutter and a larger responsive gutter on wider screens, or let the items stack.

### The page has a horizontal scrollbar

Check whether a row is outside its intended container, whether a column width exceeds the available row, or whether a fixed-width child is too wide. Do not hide the overflow until you know its cause.

### Text touches the edge after removing gutters

Add inner padding to the content or retain some gutter. A flush visual boundary does not mean the text should touch it.

### A nested row appears offset

Make sure the nested row is inside a column and that the parent layout has the intended container and gutter relationship.

## 11. Exercises with solutions

### Exercise 1: Choose the gutter direction

You want narrow horizontal gaps and larger vertical gaps between cards. Which class pattern can express that?

**Solution:** Use separate horizontal and vertical gutter utilities, such as `gx-2 gy-4`.

### Exercise 2: Make the gap responsive

Use a compact gap by default and a larger gap at the medium breakpoint and wider.

**Solution:**

```html
<div class="row g-2 g-md-4">...</div>
```

### Exercise 3: Explain a nested grid

If a row is inside a `col-lg-8`, what width does the inner row divide?

**Solution:** It divides the available width inside that parent column, not the full viewport.

### Exercise 4: Diagnose edge overflow

A row extends to the browser edge and creates a horizontal scrollbar. What structural issue should you check first?

**Solution:** Check whether the row is inside the expected container or layout wrapper and whether the column widths fit the row. Also inspect fixed-width children before hiding overflow.

### Exercise 5: Remove all gutters

When could `g-0` be appropriate, and what might you need to add inside the columns?

**Solution:** It can create a flush split between adjacent blocks or images. Text or controls may still need inner padding so they do not touch the edge.

## 12. Solved coding challenge: responsive lesson card grid

### Challenge

Create four lesson cards. Use one card per row on narrow screens, two per row from the small breakpoint, and four per row from the large breakpoint. Use moderate horizontal spacing and slightly larger vertical spacing. Make the cards equal height within a row.

### Solution

```html
<section class="container py-4" aria-labelledby="lessons-title">
  <h1 id="lessons-title">Choose a lesson</h1>
  <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-4 gx-3 gy-4">
    <div class="col">
      <article class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">Containers</h2>
          <p class="card-text">Set a readable content width.</p>
        </div>
      </article>
    </div>
    <div class="col">
      <article class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">Grid</h2>
          <p class="card-text">Arrange content in rows and columns.</p>
        </div>
      </article>
    </div>
    <div class="col">
      <article class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">Spacing</h2>
          <p class="card-text">Use a consistent spacing scale.</p>
        </div>
      </article>
    </div>
    <div class="col">
      <article class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">Components</h2>
          <p class="card-text">Combine structure with reusable patterns.</p>
        </div>
      </article>
    </div>
  </div>
</section>
```

The row class chooses the number of columns at each size. `gx-3` controls horizontal gaps and `gy-4` controls vertical gaps. Each card uses `h-100` so cards in the same row can stretch to a consistent height. The section includes a heading that labels the card collection.

### How to verify it

- At narrow widths, the four cards stack.
- At small widths, they form pairs.
- At large widths, all four can share a row.
- There is more vertical than horizontal spacing.
- The card text does not touch neighboring cards.
- There is no page-level horizontal overflow.

## Chapter checkpoint

You are ready for Chapter 010 if you can choose a gutter, explain how a nested grid uses its parent's width, and diagnose a row that creates horizontal overflow.

## Quick recap

- Gutters create space between grid columns and rows.
- Use `g-*` for both directions, or `gx-*` and `gy-*` separately.
- Responsive gutter classes can adjust spacing as the viewport grows.
- A nested grid divides the space inside its parent column.
- Keep rows inside their intended layout wrapper and put content inside columns.
- Use `g-0` only when flush edges are intentional, and add inner padding when content needs it.

## References

- [Bootstrap gutters](https://getbootstrap.com/docs/5.3/layout/gutters/)
