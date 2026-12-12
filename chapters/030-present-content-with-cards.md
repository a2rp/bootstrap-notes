# Chapter 030: Present Content with Cards

## What you will learn

You will build cards with headers, bodies, images, and footers, arrange cards in a responsive grid, use card groups appropriately, and make interactive card content accessible without turning every card into a vague link.

## 1. What is a card?

A card is a flexible container for related content. It may include an image, title, description, links, metadata, or actions. Cards are useful for repeated items such as:

- Course lessons.
- Products.
- Profiles.
- Articles.
- Dashboard summaries.

A card is a visual pattern, not a semantic HTML element. Choose semantic elements such as `article`, `section`, or `div` based on the content's purpose, then add card classes for appearance.

## 2. Build a basic card

```html
<article class="card">
  <div class="card-body">
    <h2 class="card-title">Grid foundations</h2>
    <p class="card-text">Learn to divide a row into responsive columns.</p>
    <a href="grid.html" class="card-link">Study the grid</a>
  </div>
</article>
```

The `card` class creates the outer component. `card-body` provides internal spacing. `card-title` and `card-text` apply component text styles. The article contains a self-contained lesson summary.

## 3. Add a card header and footer

```html
<article class="card">
  <header class="card-header">Chapter 07</header>
  <div class="card-body">
    <h2 class="card-title">Build layouts with the grid</h2>
    <p class="card-text">Use rows and columns to arrange page content.</p>
    <a href="grid.html" class="btn btn-primary">Open chapter</a>
  </div>
  <footer class="card-footer text-muted">About 20 minutes</footer>
</article>
```

Use a header and footer element when they communicate those roles within the card. They are optional. A card does not need every possible section.

## 4. Add an image

Place an image at the top or bottom of a card:

```html
<article class="card">
  <img class="card-img-top" src="assets/images/grid-diagram.png" alt="A row divided into three equal columns">
  <div class="card-body">
    <h2 class="card-title">Grid foundations</h2>
    <p class="card-text">Learn the 12-unit grid model.</p>
  </div>
</article>
```

Write alternative text based on the image's purpose. If the image is decorative and the nearby text provides all relevant information, use an empty `alt` value:

```html
<img class="card-img-top" src="assets/images/abstract-pattern.jpg" alt="">
```

Do not repeat the card title as the image description unless the image itself contains additional information.

## 5. Create a responsive card grid

Place cards in grid columns so they stack on narrow screens and form columns when there is room:

```html
<div class="row row-cols-1 row-cols-md-2 row-cols-xl-3 g-3">
  <div class="col">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="card-title">Containers</h2>
        <p class="card-text">Set a readable content width.</p>
      </div>
    </article>
  </div>
  <div class="col">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="card-title">Grid</h2>
        <p class="card-text">Arrange content in rows and columns.</p>
      </div>
    </article>
  </div>
  <div class="col">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="card-title">Utilities</h2>
        <p class="card-text">Apply common layout and style choices.</p>
      </div>
    </article>
  </div>
</div>
```

The row shows one card by default, two from `md`, and three from `xl`. `h-100` lets cards fill the height of their grid column, which can make cards in one row align more evenly. The grid gutter separates them.

## 6. Use card groups when widths should match

Card groups are a layout pattern that can make adjacent cards equal in width and visually connected. For responsive card collections, a grid is often easier to control at different breakpoints.

Use a card group when:

- A small set of cards should share one grouped surface.
- The cards belong together as a single visual unit.
- The layout does not need complex per-card breakpoints.

Use the grid when you want explicit counts per row, flexible gaps, or different column widths. Do not use a card group solely because it exists.

## 7. Create a horizontal card

A horizontal card can place an image beside the body on wider screens:

```html
<article class="card mb-3">
  <div class="row g-0">
    <div class="col-md-4">
      <img class="img-fluid rounded-start" src="assets/images/course-cover.jpg" alt="Course workbook cover">
    </div>
    <div class="col-md-8">
      <div class="card-body">
        <h2 class="card-title">Responsive design</h2>
        <p class="card-text">Learn to adapt a page to available screen space.</p>
        <a href="responsive.html" class="btn btn-primary">Open course</a>
      </div>
    </div>
  </div>
</article>
```

The inner grid stacks the image and body by default and places them side by side from `md` upward. The `g-0` removes the inner gutter so the image can meet the card edge. Check corner rounding and image cropping at each size.

## 8. Make card actions specific

A card can contain multiple links or buttons. Make each action label explain its result:

```html
<article class="card">
  <div class="card-body">
    <h2 class="card-title">Account settings</h2>
    <p class="card-text">Manage your name and contact information.</p>
    <a class="btn btn-primary" href="profile.html">Edit profile</a>
    <a class="card-link" href="security.html">Review security settings</a>
  </div>
</article>
```

Avoid making the entire card a link if it contains other independent controls. Nested interactive elements, such as a button inside an anchor, are invalid and confusing. Prefer a clear primary link or button inside the card.

## 9. Make the whole card clickable only when appropriate

Sometimes the card has exactly one destination. In that case, a single anchor can wrap the card content, but use valid markup and clear link text. Do not nest buttons or other links inside it.

Example using the heading link as the primary destination:

```html
<article class="card">
  <div class="card-body">
    <h2 class="card-title"><a href="lesson.html">Responsive grid</a></h2>
    <p class="card-text">Learn how columns adapt to screen width.</p>
  </div>
</article>
```

This keeps the clickable target meaningful without creating a giant ambiguous link around the entire component.

## 10. Use cards for repeated content, not every section

Cards can help group repeated items, but wrapping every paragraph in a card makes a page feel fragmented. Use plain sections and headings when content belongs to one continuous article.

Card design questions:

- Does this item stand on its own?
- Is it one of several repeated items?
- Does the border or background help distinguish it?
- Would a heading and whitespace be enough instead?

## 11. Common card mistakes

### Using a card as the semantic element

`card` is a class. Choose `article`, `section`, or `div` based on content meaning.

### Making an image alternative repeat the card text

Describe information added by the image, or use an empty alternative for decoration.

### Nesting links and buttons

Do not place an interactive element inside another interactive element. Provide separate actions within the card body.

### Making every card different

Consistent card structure makes repeated content easier to scan. Use a reusable pattern and vary only the necessary content.

### Setting a fixed height that clips text

Use content-driven height or a minimum height. Long titles and text scaling can otherwise hide content.

## 12. Exercises with solutions

### Exercise 1: Choose a semantic wrapper

A card contains a self-contained lesson preview. Which semantic element is a reasonable choice?

**Solution:** `article` is reasonable because the lesson preview is a self-contained item. Use another element if the surrounding document structure calls for it.

### Exercise 2: Choose image alternative text

A decorative abstract background adds no information beyond the card title. What should its `alt` value be?

**Solution:** Use an empty alternative, `alt=""`, so assistive technology can skip the decorative image.

### Exercise 3: Prevent nested interactions

A card contains a link to the lesson and a separate bookmark button. Should the entire card be wrapped in an anchor?

**Solution:** No. That would nest the button inside a link. Keep the link and button as separate controls within the card.

### Exercise 4: Equal card heights

Which utility can make a card fill the available height of its grid column?

**Solution:** `h-100` on the card can make it fill its column's available height.

### Exercise 5: Decide whether a card is useful

A continuous article has four paragraphs under one heading. Should each paragraph automatically be a separate card?

**Solution:** No. A heading and normal text flow may be clearer. Cards are most useful for self-contained repeated items or grouped content.

## 13. Solved coding challenge: responsive course catalog card

### Challenge

Create three course cards. Each should have an image, title, short description, status badge, and a single clear navigation link. Stack cards on narrow screens, show three columns on wide screens, and keep images accessible.

### Solution

```html
<section class="container py-4" aria-labelledby="courses-title">
  <h1 id="courses-title">Available courses</h1>
  <div class="row row-cols-1 row-cols-lg-3 g-3">
    <div class="col">
      <article class="card h-100">
        <img class="card-img-top" src="assets/images/html-course.jpg" alt="HTML document structure diagram">
        <div class="card-body">
          <span class="badge text-bg-primary mb-2">Beginner</span>
          <h2 class="h5 card-title">HTML foundations</h2>
          <p class="card-text">Build meaningful page structure with elements and forms.</p>
          <a class="btn btn-outline-primary" href="html.html">Open HTML course</a>
        </div>
      </article>
    </div>
    <div class="col">
      <article class="card h-100">
        <img class="card-img-top" src="assets/images/css-course.jpg" alt="A page layout with headings and columns">
        <div class="card-body">
          <span class="badge text-bg-success mb-2">In progress</span>
          <h2 class="h5 card-title">CSS layouts</h2>
          <p class="card-text">Practice spacing, flex layouts, and responsive grids.</p>
          <a class="btn btn-outline-primary" href="css.html">Open CSS course</a>
        </div>
      </article>
    </div>
    <div class="col">
      <article class="card h-100">
        <img class="card-img-top" src="assets/images/bootstrap-course.jpg" alt="A responsive page shown at different widths">
        <div class="card-body">
          <span class="badge text-bg-secondary mb-2">New</span>
          <h2 class="h5 card-title">Bootstrap layouts</h2>
          <p class="card-text">Combine a grid, utilities, and reusable components.</p>
          <a class="btn btn-outline-primary" href="bootstrap.html">Open Bootstrap course</a>
        </div>
      </article>
    </div>
  </div>
</section>
```

Each card is an article with its own heading. Images describe useful information rather than repeating the course title. The badge includes a visible status word. The cards stack by default and form three columns from `lg` upward. Each card has one clear link and no nested controls.

### How to verify it

- Cards stack on narrow screens and form columns on wide screens.
- All three cards can grow to a consistent height within a row.
- Image alternatives describe the diagrams or visuals.
- Badge text communicates status without relying on color.
- Links have distinct labels and there are no nested interactive elements.

## Chapter checkpoint

You are ready for Chapter 031 if you can build a card with a useful semantic wrapper, arrange cards responsively, and avoid nested interactive elements.

## Quick recap

- Cards group self-contained or repeated content.
- `card`, `card-body`, `card-title`, and related classes provide a reusable visual pattern.
- Use meaningful semantic elements and useful image alternatives.
- Use a grid for responsive card collections and `h-100` for equal-height cards in a row.
- Keep links and buttons separate, and make each action label specific.
- Use cards when grouping helps, not for every section on a page.

## References

- [Bootstrap cards](https://getbootstrap.com/docs/5.3/components/card/)
