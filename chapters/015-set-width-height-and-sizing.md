# Chapter 015: Set Width, Height, and Sizing

## What you will learn

You will use Bootstrap sizing utilities for common width and height needs, understand percentages versus viewport units, constrain content with maximum widths, and avoid fixed dimensions that break responsive layouts.

## 1. Sizing utilities are shorthand

Sizing utilities apply common width or height values without writing a custom rule for each case. They are useful for simple proportions and viewport-sized regions. They do not replace understanding the element's parent size or the CSS box model.

Example:

```html
<div class="w-50 p-3 bg-light">Half the available width</div>
```

The width is relative to the containing block. If the parent is 800 pixels wide, 50 percent is approximately 400 pixels. If the parent changes, the child's width changes too.

## 2. Common width utilities

Common percentage width utilities include:

```html
<div class="w-25">25 percent width</div>
<div class="w-50">50 percent width</div>
<div class="w-75">75 percent width</div>
<div class="w-100">100 percent width</div>
<div class="w-auto">Width based on content and layout rules</div>
```

Percentage widths are relative to the parent, not automatically to the browser viewport. If the parent is a column, the percentage is based on that column's content box.

Use `mw-100` to prevent an element from exceeding the width of its parent:

```html
<img class="mw-100" src="assets/images/diagram.png" alt="Layout diagram">
```

For responsive images, `img-fluid` is often a more direct choice because it also preserves the image's proportions.

## 3. Common height utilities

Height utilities can use percentages when the parent has a defined height:

```html
<div class="h-50">Half the parent's height, when that height is defined</div>
<div class="h-100">Full parent height, when the parent has a defined height</div>
<div class="h-auto">Automatic height based on content</div>
```

A percentage height may appear to do nothing if the parent has no definite height. For example, a child with `h-100` cannot reliably become 100 percent of an auto-sized parent whose height is determined by its content.

Use `min-vh-100` for a minimum height based on the viewport when a section should fill at least the screen height:

```html
<main class="min-vh-100">Page content</main>
```

The content can still make the element taller than the viewport. This is usually better than a fixed viewport height that could clip content.

## 4. Use `min-vw-100` and viewport dimensions carefully

Viewport units measure the browser's visible viewport:

```html
<section class="min-vh-100">At least one viewport tall</section>
```

A full viewport width can be useful for a deliberately edge-to-edge section, but it can also interact poorly with scrollbars, nested containers, or mobile browser chrome. Prefer containers and grid layouts for ordinary content rather than forcing the page to exactly one viewport width.

For a centered hero with a minimum height:

```html
<header class="min-vh-100 d-flex align-items-center">
  <div class="container py-5">
    <h1>Start learning</h1>
    <p>Explore the course lessons.</p>
  </div>
</header>
```

The header is at least the viewport height. Flex alignment centers the inner content vertically. The padding provides breathing room if the content exceeds the viewport.

## 5. Prefer max-width for readable content

Fixed width can cause overflow on a narrow screen. A maximum width allows a block to shrink with its parent but stops it from becoming too wide:

```html
<article class="mx-auto w-100 lesson-copy">
  <h1>Readable article width</h1>
  <p>Long-form content should not stretch across an unlimited line length.</p>
</article>
```

```css
.lesson-copy {
  max-width: 48rem;
}
```

The `w-100` lets the block use the available width. The custom `max-width` limits the line length on wider screens. `mx-auto` centers the constrained block.

## 6. Combine sizing with the grid

Use the grid for relationships between page regions and sizing utilities for a simple element constraint:

```html
<div class="row g-4">
  <main class="col-lg-8">
    <article>Long article content</article>
  </main>
  <aside class="col-lg-4">
    <div class="w-100 p-3 bg-light">Sidebar panel</div>
  </aside>
</div>
```

The grid chooses the main/sidebar proportions. `w-100` makes the panel fill the available width inside its sidebar column.

## 7. Make a button fill its parent

Use `w-100` for a full-width action when it improves the layout, such as a narrow form on a phone:

```html
<form class="login-form">
  <label class="form-label" for="email">Email address</label>
  <input class="form-control mb-3" id="email" type="email">
  <button class="btn btn-primary w-100" type="submit">Continue</button>
</form>
```

The button fills the width of its parent. On a large desktop form, a full-width button may be unnecessarily wide. Add a responsive width change or a custom rule if the design should differ.

## 8. Avoid fixed heights for text containers

A fixed height can clip content when text wraps or a user increases text size:

```css
.card-panel {
  height: 12rem;
  overflow: hidden;
}
```

This may hide part of the content. Prefer a minimum height when you only need a baseline:

```css
.card-panel {
  min-height: 12rem;
}
```

Or use layout utilities such as `h-100` within a row when matching card heights is the goal. Always test with longer text and zoomed content.

## 9. Equal-height cards in a row

Cards can stretch to fill the height of their grid column:

```html
<div class="row g-3">
  <div class="col-md-6">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="card-title">Short lesson</h2>
        <p class="card-text">A brief description.</p>
      </div>
    </article>
  </div>
  <div class="col-md-6">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="card-title">Longer lesson</h2>
        <p class="card-text">A slightly longer description that wraps onto additional lines.</p>
      </div>
    </article>
  </div>
</div>
```

`h-100` lets each card fill its column's available height. It does not force all cards across every separate row to have the same height.

## 10. Common sizing mistakes

### Expecting percentage height without a parent height

Percentage height depends on the parent's defined height. Use content-driven height, a min-height, or establish the parent sizing deliberately.

### Setting fixed widths for responsive content

A fixed width that works on a laptop can overflow on a phone. Use percentages, grid columns, max-width, or responsive classes.

### Using viewport height for every section

Not every page section should fill the screen. A minimum viewport height is appropriate for some hero sections, but may create excessive blank space elsewhere.

### Clipping content with fixed height and hidden overflow

Text length and zoom vary. Avoid hiding important content to maintain a rigid card height.

### Confusing parent width and viewport width

`w-50` means half of the containing block. It does not necessarily mean half of the screen.

## 11. Exercises with solutions

### Exercise 1: Find the reference width

An element has `w-50` inside a column. What is its width based on?

**Solution:** It is based on the containing block inside that column, not directly on the entire viewport.

### Exercise 2: Prevent image overflow

Which utility can cap an element's maximum width at the width of its parent?

**Solution:** Use `mw-100`. For a responsive image that should scale proportionally, `img-fluid` is a common choice.

### Exercise 3: Fill at least the screen height

Which utility can give a main section a minimum height equal to the viewport height?

**Solution:** Use `min-vh-100`.

### Exercise 4: Why does `h-100` appear ineffective?

Give a common reason a child with `h-100` does not fill the expected space.

**Solution:** Its parent may not have a definite height, so the percentage height has no clear reference.

### Exercise 5: Prevent clipping

A card description can vary in length. Should the card use a fixed height with hidden overflow?

**Solution:** Usually not. Use a content-driven height or a minimum height, and allow the card to grow so text remains available.

## 12. Solved coding challenge: responsive sign-in panel

### Challenge

Create a sign-in panel that uses the available width on a phone but remains centered and readable on a large screen. Include an email field, a password field, and a full-width submit button. Do not set a rigid fixed height.

### Solution

```html
<main class="container min-vh-100 d-flex align-items-center py-5">
  <div class="w-100 mx-auto sign-in-panel">
    <section class="card" aria-labelledby="sign-in-title">
      <div class="card-body p-4">
        <h1 class="h3" id="sign-in-title">Sign in</h1>
        <form>
          <div class="mb-3">
            <label class="form-label" for="email">Email address</label>
            <input class="form-control" id="email" name="email" type="email" autocomplete="email" required>
          </div>
          <div class="mb-3">
            <label class="form-label" for="password">Password</label>
            <input class="form-control" id="password" name="password" type="password" autocomplete="current-password" required>
          </div>
          <button class="btn btn-primary w-100" type="submit">Continue</button>
        </form>
      </div>
    </section>
  </div>
</main>
```

```css
.sign-in-panel {
  max-width: 28rem;
}
```

The panel uses the full available width when the screen is narrow, then stops growing at the custom maximum width and remains centered. The main area has a minimum viewport height, but the page can still grow if the content needs more room. No fixed height clips the form.

### How to verify it

- The panel fits a narrow viewport without horizontal scrolling.
- The panel remains centered and readable on a large display.
- The form can grow if validation messages appear.
- The submit button fills the panel width.
- Browser zoom does not hide form controls.

## Chapter checkpoint

You are ready for Chapter 016 if you can explain the difference between percentage width and viewport width, identify when percentage heights need a parent height, and choose max-width over a rigid fixed width for responsive content.

## Quick recap

- Percentage sizes are relative to a containing block.
- Width utilities provide common proportions; `mw-100` limits overflow.
- Height percentages need a definite parent height to behave predictably.
- `min-vh-100` allows a region to fill at least the viewport while still growing.
- Max-width keeps content flexible on small screens and readable on large screens.
- Avoid fixed heights that clip text or controls.

## References

- [Bootstrap sizing utilities](https://getbootstrap.com/docs/5.3/utilities/sizing/)
