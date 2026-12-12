# Chapter 018: Arrange Content with Flex Utilities

## What you will learn

You will use Bootstrap flex utilities to place items in a row or column, align and distribute them, allow wrapping, control growth, and change the arrangement at breakpoints.

## 1. What is flex layout?

Flexbox is a one-dimensional layout system. It arranges children along a main axis, either horizontally or vertically. It is useful for toolbars, navigation groups, headers, button rows, and small content alignments.

Enable flex layout with `d-flex`:

```html
<div class="d-flex">
  <span>Profile</span>
  <a href="edit.html">Edit</a>
</div>
```

The child elements become flex items. They are arranged in a row by default.

## 2. Choose the flex direction

Use direction utilities to set the main axis:

```html
<div class="d-flex flex-row">Side by side</div>
<div class="d-flex flex-column">Stacked vertically</div>
```

Change direction responsively:

```html
<div class="d-flex flex-column flex-md-row">
  <div>Heading</div>
  <div>Actions</div>
</div>
```

This stacks children in the base layout and places them in a row from `md` upward. The source order stays the same.

## 3. Align items on the cross axis

Use `align-items-*` on the flex container:

```html
<div class="d-flex align-items-start">Top aligned</div>
<div class="d-flex align-items-center">Centered across the cross axis</div>
<div class="d-flex align-items-end">End aligned</div>
<div class="d-flex align-items-stretch">Stretched to available cross-axis space</div>
```

For a horizontal row, the cross axis is vertical. For a column layout, the cross axis is horizontal. The effect depends on the container's size and the children's sizes.

Example: align a small icon and a label:

```html
<div class="d-flex align-items-center gap-2">
  <span class="badge text-bg-success">Done</span>
  <span>Profile updated</span>
</div>
```

## 4. Align one item separately

Use `align-self-*` on a child when it needs a different cross-axis position:

```html
<div class="d-flex align-items-start" style="min-height: 8rem;">
  <div>Start</div>
  <div class="align-self-center">Center</div>
  <div class="align-self-end">End</div>
</div>
```

The inline height only makes the example's alignment visible. In a real project, use a named style or a layout whose height is already determined by the design.

## 5. Distribute items on the main axis

Use `justify-content-*` to control the space along the main axis:

```html
<div class="d-flex justify-content-start">At the start</div>
<div class="d-flex justify-content-center">Centered</div>
<div class="d-flex justify-content-end">At the end</div>
<div class="d-flex justify-content-between">Space between</div>
<div class="d-flex justify-content-around">Space around</div>
<div class="d-flex justify-content-evenly">Even space</div>
```

Example for a title and one action:

```html
<div class="d-flex justify-content-between align-items-center">
  <h2 class="h5 mb-0">Saved lessons</h2>
  <a href="all-lessons.html">View all</a>
</div>
```

There must be available space for distribution to be visible. If the children fill the container, `justify-content-between` may have no extra space to distribute.

## 6. Let items wrap

By default, a flex row may try to keep its children on one line. Use `flex-wrap` to let items move to another line:

```html
<div class="d-flex flex-wrap gap-2">
  <button class="btn btn-primary" type="button">Save changes</button>
  <button class="btn btn-outline-secondary" type="button">Preview page</button>
  <a href="help.html">Read help</a>
</div>
```

Wrapping prevents a long row from forcing horizontal scrolling. `flex-nowrap` requests a single line and should be used only when the content can fit or another scrolling pattern is intentionally provided.

## 7. Use gap for space between items

Gap utilities create consistent spacing between flex children:

```html
<nav class="d-flex flex-wrap gap-3" aria-label="Course navigation">
  <a href="overview.html">Overview</a>
  <a href="lessons.html">Lessons</a>
  <a href="about.html">About</a>
</nav>
```

Use `gap` instead of adding margin to every child when the spacing should be between all items. It works naturally when wrapped items move to another line.

## 8. Grow and shrink flex items

Flex utilities can control whether an item grows to fill extra space or shrinks when the container becomes tight:

```html
<div class="d-flex gap-2">
  <input class="form-control flex-grow-1" type="search" aria-label="Search lessons">
  <button class="btn btn-primary flex-shrink-0" type="button">Search</button>
</div>
```

The search field grows to use available space. The button does not shrink below its natural size as easily. This is a common toolbar pattern.

Use `flex-fill` when several items should share available space:

```html
<div class="d-flex gap-2">
  <a class="flex-fill btn btn-outline-primary" href="first.html">First</a>
  <a class="flex-fill btn btn-outline-primary" href="second.html">Second</a>
</div>
```

Test long labels and narrow widths. A flex item can still overflow if its content cannot wrap or shrink.

## 9. Use auto margins for flexible separation

An auto margin can push one item away from another:

```html
<div class="d-flex align-items-center">
  <a href="index.html">Study Notes</a>
  <nav class="ms-auto" aria-label="Main navigation">
    <a href="chapters.html">Chapters</a>
  </nav>
</div>
```

`ms-auto` uses the logical start-side margin to consume available space, pushing the navigation toward the end. Logical directions adapt to text direction.

Use `justify-content-between` when the goal is to distribute all children. Use an auto margin when one group should take the remaining space between other content.

## 10. Change flex behavior at breakpoints

Flex utilities support responsive variants:

```html
<div class="d-flex flex-column flex-lg-row justify-content-lg-between align-items-lg-center gap-3">
  <div>
    <h1 class="h3 mb-1">My account</h1>
    <p class="mb-0">Manage your profile and preferences.</p>
  </div>
  <button class="btn btn-primary" type="button">Edit profile</button>
</div>
```

The content stacks by default. At `lg` and wider, it becomes a row, distributes the two groups, and centers them vertically. The gap provides space when they stack and when they sit side by side.

## 11. Use flex utilities for navigation and controls

Example toolbar:

```html
<div class="d-flex flex-wrap align-items-center gap-2">
  <label class="visually-hidden" for="topic-filter">Filter lessons</label>
  <select class="form-select w-auto" id="topic-filter">
    <option>All topics</option>
    <option>Layout</option>
  </select>
  <button class="btn btn-primary" type="button">Apply filter</button>
  <a class="ms-md-auto" href="saved.html">Saved lessons</a>
</div>
```

The controls can wrap. The label remains available to assistive technology. On wider screens, the final link moves to the end using an auto margin. `w-auto` makes the select size according to its content in supported layouts.

## 12. Flexbox or grid?

Use flexbox when arranging items primarily in one direction at a time:

- A row of buttons.
- An icon beside text.
- A header with a title and navigation.
- A vertical stack with consistent gaps.

Use the Bootstrap grid when the page needs rows and columns with breakpoint-based widths. Flexbox can also wrap into rows, but a grid often expresses a repeated page-card layout more clearly.

## 13. Common flex mistakes

### Forgetting `d-flex`

Utilities such as `justify-content-between` do not create a flex layout by themselves. The parent needs a flex display class.

### Using `justify-content` for vertical alignment in a row

In a row, `justify-content` works along the horizontal main axis. Use `align-items` for vertical cross-axis alignment.

### Preventing wrap without handling overflow

`flex-nowrap` can push content beyond the viewport. Allow wrapping or design a deliberate horizontal scrolling region.

### Using `align-items-center` with no cross-axis space

If the container has no extra height, vertical centering may not be visible.

### Reordering content in a way that breaks reading order

Prefer source order that makes sense, and avoid visual order changes that confuse keyboard and assistive navigation.

## 14. Exercises with solutions

### Exercise 1: Stack items vertically

Which display and direction classes create a vertical flex stack?

**Solution:** Use `d-flex flex-column`.

### Exercise 2: Put space between two groups

Create a flex row that puts a title at the start and a link at the end.

**Solution:**

```html
<div class="d-flex justify-content-between">
  <h2 class="h5">Recent lessons</h2>
  <a href="lessons.html">View all</a>
</div>
```

### Exercise 3: Wrap action buttons

What should be added to a flex action row so the buttons can move to a new line when needed?

**Solution:** Add `flex-wrap`, and usually a `gap-*` utility for consistent spacing.

### Exercise 4: Align one item at the end

Which utility family can position one flex child at the cross-axis end?

**Solution:** Use an `align-self-end` utility on that child.

### Exercise 5: Make the search field grow

In a search row with a field and a button, which item should usually grow to take remaining width?

**Solution:** The search field. A class such as `flex-grow-1` can let it use extra space while the button keeps its content width.

## 15. Solved coding challenge: responsive search toolbar

### Challenge

Build a toolbar with a search field, search button, and a link to saved items. The field should grow, controls should wrap on narrow screens, and the saved link should move to the far end on medium screens and wider.

### Solution

```html
<form class="d-flex flex-wrap align-items-center gap-2" role="search">
  <label class="visually-hidden" for="lesson-search">Search lessons</label>
  <input class="form-control flex-grow-1" id="lesson-search" name="q" type="search">
  <button class="btn btn-primary flex-shrink-0" type="submit">Search</button>
  <a class="ms-md-auto" href="saved.html">Saved items</a>
</form>
```

The form uses flex layout and wrapping. The input grows to fill available space. The button avoids unnecessary shrinking. The saved link moves to the end from `md` upward. The visible control name is supplied by a visually hidden label.

### How to verify it

- At a narrow width, controls wrap without horizontal scrolling.
- At a wider width, the field grows and the saved link moves to the far end.
- The search field has a programmatic label.
- Keyboard focus is visible on every control.

## Chapter checkpoint

You are ready for Chapter 019 if you can distinguish the main and cross axes, use `justify-content` and `align-items` correctly, and allow a control group to wrap.

## Quick recap

- Flexbox arranges children along one main axis.
- Use `d-flex` to establish flex layout and direction classes to choose row or column.
- `justify-content-*` distributes along the main axis; `align-items-*` aligns across it.
- `flex-wrap` and `gap-*` help controls adapt without overflow.
- Growth, shrink, and auto margins help flexible toolbars.
- Use flex for one-dimensional groups and the grid for structured page columns.

## References

- [Bootstrap flex utilities](https://getbootstrap.com/docs/5.3/utilities/flex/)
