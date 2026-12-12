# Chapter 007: Build Layouts with the Grid System

## What you will learn

You will use Bootstrap's responsive grid to divide a page into columns. You will understand the 12-column model, create equal and unequal columns, make a layout change at a breakpoint, and avoid common row and column mistakes.

## 1. Think of the grid as a row divided into 12 units

Bootstrap's standard grid is based on 12 columns. A row can be divided into widths that add up to 12:

```text
12 units total

6 + 6 = two equal halves
4 + 4 + 4 = three equal thirds
3 + 6 + 3 = narrow, wide, narrow
8 + 4 = wide main section and smaller sidebar
```

The number in a column class describes how many of the 12 units that column uses at a given breakpoint. For example, `col-md-8` uses 8 of 12 units at the medium breakpoint and above, which is two-thirds of the row.

## 2. Use the standard structure

The usual grid hierarchy is:

```text
container
  row
    column
      content
```

HTML example:

```html
<div class="container">
  <div class="row">
    <div class="col">
      <p>First column</p>
    </div>
    <div class="col">
      <p>Second column</p>
    </div>
  </div>
</div>
```

The container defines the page content area. The row creates a horizontal group and coordinates the column gutters. The columns are the row's direct children and hold the content.

## 3. Equal-width columns

Use `.col` when the columns should share available row width equally:

```html
<div class="container">
  <div class="row">
    <div class="col">Profile</div>
    <div class="col">Projects</div>
    <div class="col">Messages</div>
  </div>
</div>
```

With three columns, each gets one-third of the available row width. With two columns, each gets one-half. Equal columns are useful for cards, feature summaries, and evenly distributed controls.

## 4. Set explicit column widths

Use a numbered column class to allocate a specific number of grid units:

```html
<div class="row">
  <main class="col-8">Main article</main>
  <aside class="col-4">Related links</aside>
</div>
```

The two widths total 12. If the widths total less than 12, the remaining grid space stays unused. If they total more than 12, columns may wrap onto another line.

Another example:

```html
<div class="row">
  <div class="col-3">Sidebar</div>
  <div class="col-6">Main content</div>
  <div class="col-3">Tools</div>
</div>
```

The widths total 12, so all three columns fit on one row at the breakpoint where those classes apply.

## 5. Add widths only where the layout needs them

A useful approach is to choose the relationship between the content areas rather than guess pixel widths:

- Half and half: `col-6` plus `col-6`.
- One third and two thirds: `col-4` plus `col-8`.
- One quarter and three quarters: `col-3` plus `col-9`.
- Three equal areas: three `col-4` columns.

Example for a profile with a narrow photo area and wider biography:

```html
<div class="row">
  <div class="col-4">Photo</div>
  <div class="col-8">Biography</div>
</div>
```

These base classes apply at all viewport widths. A narrow phone may not have enough room for these side-by-side widths, so responsive breakpoint classes are often more appropriate.

## 6. Make columns responsive

Add a breakpoint infix to a width class to make the width begin at that breakpoint and continue upward:

```html
<div class="row">
  <main class="col-12 col-md-8">Main content</main>
  <aside class="col-12 col-md-4">Sidebar</aside>
</div>
```

Read the classes in order:

- `col-12` gives each area the full row width in the base layout, so they stack.
- `col-md-8` gives the main area 8 of 12 units from `md` upward.
- `col-md-4` gives the sidebar 4 of 12 units from `md` upward.

This is a mobile-first pattern. The narrow layout works without the breakpoint overrides. Wider screens get the two-column arrangement.

### Three cards that stack then form thirds

```html
<div class="row">
  <article class="col-12 col-md-4">First lesson</article>
  <article class="col-12 col-md-4">Second lesson</article>
  <article class="col-12 col-md-4">Third lesson</article>
</div>
```

Each card spans the full row at narrow widths. At `md` and above, each card uses one-third of the row. If the cards become too narrow at a particular width, choose a later breakpoint or use a different layout.

## 7. Automatic equal-width wrapping

You do not always need to write the same column width on every child. A row can use automatic columns:

```html
<div class="row">
  <div class="col">Alpha</div>
  <div class="col">Beta</div>
  <div class="col">Gamma</div>
  <div class="col">Delta</div>
</div>
```

The available width is shared among the columns. Automatic columns are convenient when every item should receive equal space and the number of items may change.

For a predictable card count at a breakpoint, use row column classes:

```html
<div class="row row-cols-1 row-cols-md-2 row-cols-lg-3">
  <div class="col">Card one</div>
  <div class="col">Card two</div>
  <div class="col">Card three</div>
  <div class="col">Card four</div>
</div>
```

This requests one column in the base layout, two per row at `md`, and three per row at `lg`. It is useful for a card list where you want to control the number of cards in each row without repeating width numbers on every child.

## 8. Column widths that wrap

If the sum of explicit column widths in a row is greater than 12, later columns wrap:

```html
<div class="row">
  <div class="col-8">First area</div>
  <div class="col-6">Second area</div>
</div>
```

The widths add up to 14, so both do not fit in one 12-unit row. The second column can move to the next line. This may be intentional, but often it means the widths should be adjusted.

For a predictable wrap, create separate rows or use responsive column widths that fit at the intended breakpoint.

## 9. Put content inside columns

A row expects columns as its direct children. Put padding, cards, text, images, and other content inside those columns:

```html
<div class="row">
  <div class="col-md-6">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="card-title">Layout lesson</h2>
        <p class="card-text">Practice rows and columns.</p>
      </div>
    </article>
  </div>
  <div class="col-md-6">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="card-title">Forms lesson</h2>
        <p class="card-text">Practice labels and controls.</p>
      </div>
    </article>
  </div>
</div>
```

The column provides the grid width and gutter behavior. The card provides the internal component. Keeping these responsibilities separate makes the structure easier to understand.

## 10. Nested grids

A column can contain another row and its own columns:

```html
<div class="row">
  <main class="col-md-8">
    <h1>Main content</h1>
    <div class="row">
      <section class="col-sm-6">First detail</section>
      <section class="col-sm-6">Second detail</section>
    </div>
  </main>
  <aside class="col-md-4">Sidebar</aside>
</div>
```

The inner row divides the available width of the main column, not the entire page. Nested grids are useful for structured content, but unnecessary nesting makes gutters and widths harder to reason about. Use them only when the content really has another layout level.

## 11. A complete layout example

```html
<main class="container py-4">
  <div class="row g-4">
    <section class="col-12 col-lg-8" aria-labelledby="article-title">
      <h1 id="article-title">Building a useful page layout</h1>
      <p>Start with content hierarchy, then choose a column relationship.</p>
      <p>Keep the main reading area wide enough for comfortable reading.</p>
    </section>

    <aside class="col-12 col-lg-4" aria-labelledby="related-title">
      <div class="p-3 bg-light rounded">
        <h2 id="related-title">Related lessons</h2>
        <ul>
          <li><a href="containers.html">Containers</a></li>
          <li><a href="gutters.html">Gutters</a></li>
        </ul>
      </div>
    </aside>
  </div>
</main>
```

The content stacks at narrow widths and becomes an 8/4 layout from `lg` upward. The `g-4` class adds space between grid items. The `section` and `aside` have headings that describe their contents.

## 12. Common grid mistakes

### Putting content directly in a row

Prefer a column wrapper as the direct child of a row. A row uses column gutters and expects that relationship.

### Forgetting the 12-unit total

Check that explicit widths add to 12 when you want all items on the same line. A sum greater than 12 can cause wrapping.

### Using fixed side-by-side columns on every screen

`col-6` applies at all widths. On a narrow screen, two half-width columns may become cramped. Add a full-width base class and a breakpoint width when they should stack first.

### Choosing breakpoints based only on device names

Test the actual content. If a sidebar becomes too narrow at `md`, wait until `lg` to place it beside the article.

### Overusing nested rows

Each nested row adds another layout level. Use a nested grid only when a region needs its own column arrangement.

## 13. Exercises with solutions

### Exercise 1: Add the units

Can `col-5`, `col-4`, and `col-3` fit on the same row at the same breakpoint?

**Solution:** Yes. Their widths add to 12.

### Exercise 2: Make two areas stack on narrow screens

Write classes for a main area that is full-width on narrow screens and 8 units wide from `md` upward. Make a sidebar full-width when stacked and 4 units wide from `md` upward.

**Solution:**

```html
<main class="col-12 col-md-8">Main</main>
<aside class="col-12 col-md-4">Sidebar</aside>
```

### Exercise 3: Three equal cards

What width can each of three equal columns use at a breakpoint if they should fit on one row?

**Solution:** Each can use 4 units because 4 + 4 + 4 equals 12. Alternatively, use three automatic `.col` elements.

### Exercise 4: Predict wrapping

Two columns use `col-7` and `col-6`. Will they fit within one 12-unit row?

**Solution:** Their total is 13, so both cannot occupy the same row at that width. One may wrap. Reduce a width or use a responsive layout that changes the widths.

### Exercise 5: Cards per row

You want one card per row by default and three per row at the large breakpoint. Which row class pattern can express that?

**Solution:**

```html
<div class="row row-cols-1 row-cols-lg-3">
  <div class="col">Card one</div>
  <div class="col">Card two</div>
  <div class="col">Card three</div>
</div>
```

## 14. Solved coding challenge: create a responsive article with cards

### Challenge

Build a page with a main article and a related-links sidebar. Below it, add three lesson cards. The article and sidebar should stack on narrow screens and use an 8/4 split at large widths. The cards should stack on narrow screens and form three equal columns at medium widths.

### Solution

```html
<main class="container py-4">
  <div class="row g-4">
    <article class="col-12 col-lg-8" aria-labelledby="article-heading">
      <h1 id="article-heading">Plan your page layout</h1>
      <p>Use the grid to describe relationships between content areas.</p>
      <p>Test the layout at narrow widths before adding extra decoration.</p>
    </article>

    <aside class="col-12 col-lg-4" aria-labelledby="sidebar-heading">
      <div class="p-3 bg-light rounded">
        <h2 id="sidebar-heading">Related topics</h2>
        <ul>
          <li><a href="containers.html">Containers</a></li>
          <li><a href="breakpoints.html">Breakpoints</a></li>
        </ul>
      </div>
    </aside>
  </div>

  <section class="mt-5" aria-labelledby="lessons-heading">
    <h2 id="lessons-heading">Practice lessons</h2>
    <div class="row row-cols-1 row-cols-md-3 g-3">
      <div class="col">
        <article class="card h-100">
          <div class="card-body">
            <h3 class="card-title">Containers</h3>
            <p class="card-text">Control content width.</p>
          </div>
        </article>
      </div>
      <div class="col">
        <article class="card h-100">
          <div class="card-body">
            <h3 class="card-title">Columns</h3>
            <p class="card-text">Divide a row into useful areas.</p>
          </div>
        </article>
      </div>
      <div class="col">
        <article class="card h-100">
          <div class="card-body">
            <h3 class="card-title">Gutters</h3>
            <p class="card-text">Create comfortable space between columns.</p>
          </div>
        </article>
      </div>
    </div>
  </section>
</main>
```

The article and sidebar use full-width base columns and 8/4 widths from `lg` upward. The card row uses one column by default and three from `md` upward. `g-4` and `g-3` set different gaps for the two grid groups. Each card is inside a column, and each content region has a meaningful heading.

### How to verify it

- At a narrow width, the article appears before the sidebar, followed by stacked cards.
- At a large width, the article and sidebar sit side by side.
- At a medium width, the three cards can sit in equal columns.
- No row has direct content that should instead be inside a column.
- The main content is still readable when the sidebar stacks below it.

## Chapter checkpoint

You are ready for Chapter 008 if you can explain the 12-unit model, build a responsive 8/4 layout, and predict whether a set of column widths will fit or wrap.

## Quick recap

- A grid row is commonly divided into 12 units.
- Use `.col` for equal automatic widths and numbered classes for explicit widths.
- Combine full-width base columns with breakpoint widths to stack then spread content.
- Put columns directly inside rows and put content inside columns.
- Use row column classes to control repeated card counts.
- Add widths deliberately and check the total when planning a row.

## References

- [Bootstrap grid system](https://getbootstrap.com/docs/5.3/layout/grid/)
