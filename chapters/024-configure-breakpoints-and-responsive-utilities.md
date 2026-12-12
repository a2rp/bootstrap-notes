# Chapter 024: Configure Breakpoints and Responsive Utilities

## What you will learn

You will understand Bootstrap's breakpoint map, read responsive class names, configure breakpoints in Sass, coordinate custom media queries with framework values, and make a practical decision about when a layout should change.

## 1. A breakpoint is a width threshold

A breakpoint is a viewport width where a responsive rule can begin to apply. It does not mean a specific device. A tablet in portrait and a narrow desktop window can both be below a threshold. A large phone in landscape may be above it.

Bootstrap uses named breakpoint infixes such as `sm`, `md`, `lg`, `xl`, and `xxl` in many responsive classes. The default width values are defined by the version and can be customized with Sass.

## 2. Read a responsive class

The general idea is:

```text
base behavior + breakpoint override
```

Example:

```html
<div class="col-12 col-lg-8">Main content</div>
```

The column uses the whole row in the base layout. At the large breakpoint and wider, it uses 8 of 12 grid units.

Another example:

```html
<div class="d-block d-md-flex">Responsive display</div>
```

The element is block-level by default and becomes a flex container from the medium breakpoint upward.

Most responsive utilities are mobile-first. The unqualified class is the base behavior. The breakpoint class changes that behavior at the named threshold and above.

## 3. Choose breakpoints based on content

To choose a breakpoint:

1. Start with a narrow layout.
2. Add content and real labels.
3. Widen the viewport gradually.
4. Find where the current arrangement stops fitting comfortably.
5. Add a breakpoint change near that point.
6. Test both just below and just above the threshold.

Do not add a breakpoint merely because a device category is called a phone or tablet. Choose it because the content needs a different arrangement.

## 4. Breakpoint-specific utilities

Many utility families include responsive variants:

```html
<div class="text-center text-md-start">Text alignment</div>
<section class="p-3 p-lg-5">Responsive padding</section>
<nav class="d-none d-md-flex">Navigation display</nav>
<div class="flex-column flex-md-row">Flex direction</div>
```

The last example also needs `d-flex` to enable flex layout:

```html
<div class="d-flex flex-column flex-md-row">Responsive flex direction</div>
```

Use a responsive override only when the behavior really changes. Avoid long class lists with several breakpoint changes that are hard to explain.

## 5. Use a breakpoint map in Sass

Bootstrap Sass stores breakpoints in a map. A project can customize this map before Bootstrap uses it to generate responsive utilities and media queries.

Conceptual Bootstrap 5 Sass example:

```scss
@import "../node_modules/bootstrap/scss/functions";

$grid-breakpoints: (
  xs: 0,
  sm: 560px,
  md: 760px,
  lg: 980px,
  xl: 1180px,
  xxl: 1380px
);

@import "../node_modules/bootstrap/scss/bootstrap";
```

This replaces the map in the framework version used by the project. The values here are illustrative. Changing breakpoints affects the behavior of responsive grid classes, containers, and utility variants throughout the compiled CSS. Choose values deliberately and test the full interface.

Do not copy a breakpoint map into one isolated stylesheet if the compiled Bootstrap CSS still uses a different map. The framework and custom rules must agree.

## 6. Coordinate custom media queries

Custom CSS can use media queries for page-specific behavior:

```css
.course-summary {
  max-width: 40rem;
}

@media (min-width: 980px) {
  .course-summary {
    max-width: 48rem;
  }
}
```

If Sass changes Bootstrap's `lg` threshold, update custom media queries that are intended to match it. Otherwise, a utility class and a custom rule may switch at different widths, creating inconsistent layout behavior.

Where practical, use a shared custom property for your own media query values in build tooling or document the chosen values together. CSS custom properties cannot be substituted directly into every media query, so a preprocessor or build configuration may be needed to share compile-time thresholds.

## 7. Understand responsive containers

Breakpoint-aware containers change their max-width behavior at named thresholds. A base container and responsive container variants are useful when a page's content width should expand only after a chosen width.

Example:

```html
<main class="container-lg">
  <h1>Wide workspace</h1>
  <p>This content uses the large container behavior from its threshold upward.</p>
</main>
```

The exact class behavior depends on the loaded Bootstrap version and customized breakpoint map. Use ordinary `.container` unless the layout has a clear reason to delay its max-width behavior.

## 8. Customize the number of generated utilities

Bootstrap's Sass Utility API can generate responsive classes from Sass maps. For example, sizing or spacing utilities can have breakpoint variants because their utility definitions opt into responsive generation.

Changing generated utility behavior is an advanced customization:

- The relevant Sass map must be modified before the utility API consumes it.
- The utilities API needs to be imported in the correct place.
- The result can greatly increase compiled CSS.
- Custom utility names may not behave like standard classes unless configured consistently.

Begin with the built-in classes. Customize the API only when repeated project needs justify the extra build and maintenance work.

## 9. Responsive show and hide patterns

You can use display variants to show or hide content at a threshold:

```html
<p class="d-block d-lg-none">Compact layout note</p>
<p class="d-none d-lg-block">Wide layout note</p>
```

Avoid duplicate copies of essential content when a layout utility can rearrange the same content. Duplicated controls can create duplicate keyboard stops or inconsistent state. If content is intentionally different at each width, verify the accessibility tree and navigation order.

## 10. A responsive grid example

```html
<section class="container py-4" aria-labelledby="catalog-title">
  <h1 id="catalog-title">Lesson catalog</h1>
  <div class="row row-cols-1 row-cols-sm-2 row-cols-xl-4 g-3">
    <div class="col"><article class="card h-100"><div class="card-body">Layout</div></article></div>
    <div class="col"><article class="card h-100"><div class="card-body">Typography</div></article></div>
    <div class="col"><article class="card h-100"><div class="card-body">Forms</div></article></div>
    <div class="col"><article class="card h-100"><div class="card-body">Components</div></article></div>
  </div>
</section>
```

The cards stack by default, form two columns at `sm`, and four columns at `xl`. This layout uses the standard breakpoint map and does not require custom media queries.

## 11. Test configured breakpoints

When a project customizes its breakpoint map, test every important threshold:

- Below the first responsive change.
- At the threshold.
- Just above the threshold.
- Between the middle thresholds.
- At a wide viewport.

Also test zoomed text, longer labels, translated content, and keyboard focus. A breakpoint that works for short English labels may fail when labels are longer.

## 12. Common breakpoint mistakes

### Treating breakpoints as device types

Use viewport width and content fit, not a device label.

### Changing the Sass map but not custom CSS

Align custom media query values with the framework map when they are intended to switch together.

### Using too many breakpoints

Every additional breakpoint adds a state to test. Add only meaningful layout changes.

### Hiding important content instead of rearranging it

Keep essential actions available at every width. Use stacking or wrapping when possible.

### Forgetting that class behavior can shift in a customized build

Document custom breakpoint values and test the compiled CSS that the application actually loads.

## 13. Exercises with solutions

### Exercise 1: Read a grid class

What does `col-12 col-md-6` request?

**Solution:** Full row width in the base layout and half row width from `md` upward.

### Exercise 2: Choose a breakpoint by content

The text in a sidebar becomes too narrow beside the article at medium widths. What is a sensible response?

**Solution:** Keep the sidebar stacked below the article until a wider breakpoint, then place them side by side.

### Exercise 3: Keep Sass and CSS aligned

If the Sass breakpoint for `lg` changes, what should you inspect?

**Solution:** Inspect custom media queries, responsive test sizes, and any code or design notes that assume the former threshold.

### Exercise 4: Reduce duplicate controls

You have separate mobile and desktop copies of the same navigation links. What should you consider first?

**Solution:** Consider using a responsive layout or a single navigation component that rearranges, wraps, or collapses accessibly.

### Exercise 5: Test a threshold

Which viewport widths should you test around an important breakpoint?

**Solution:** Test below the threshold, at it, and just above it, then check other important widths where content could become cramped.

## 14. Solved coding challenge: responsive lesson catalog

### Challenge

Build a lesson catalog with a heading and four cards. Show one card per row by default, two from `md`, and four from `xl`. Keep the card spacing consistent and the source order unchanged.

### Solution

```html
<main class="container py-4">
  <h1>Lesson catalog</h1>
  <div class="row row-cols-1 row-cols-md-2 row-cols-xl-4 g-3">
    <div class="col">
      <article class="card h-100"><div class="card-body">
        <h2 class="h5 card-title">Containers</h2>
        <p class="card-text">Set readable content widths.</p>
      </div></article>
    </div>
    <div class="col">
      <article class="card h-100"><div class="card-body">
        <h2 class="h5 card-title">Grid</h2>
        <p class="card-text">Build rows and columns.</p>
      </div></article>
    </div>
    <div class="col">
      <article class="card h-100"><div class="card-body">
        <h2 class="h5 card-title">Utilities</h2>
        <p class="card-text">Apply common styles.</p>
      </div></article>
    </div>
    <div class="col">
      <article class="card h-100"><div class="card-body">
        <h2 class="h5 card-title">Components</h2>
        <p class="card-text">Use reusable interface patterns.</p>
      </div></article>
    </div>
  </div>
</main>
```

The row column classes set the number of cards per row at each width. The source order remains the same, so the cards read in a predictable sequence as the layout changes. The row gutter supplies consistent spacing.

### How to verify it

- Check just below and above `md` and `xl`.
- Confirm that cards do not become too narrow.
- Confirm the reading order remains useful when the cards stack.
- Check that no custom CSS uses a conflicting breakpoint threshold.

## Chapter checkpoint

You are ready for Chapter 025 if you can read a responsive class, explain how a custom Sass breakpoint affects generated utilities, and plan tests around a width threshold.

## Quick recap

- Breakpoints describe viewport widths, not device categories.
- Responsive classes use a base behavior and named breakpoint overrides.
- Choose thresholds based on content fit and test on both sides of each threshold.
- Sass breakpoint changes affect generated containers, grid classes, and utilities.
- Keep custom media queries synchronized with the framework configuration.
- Prefer rearranging essential content over duplicating or hiding it.

## References

- [Bootstrap breakpoints](https://getbootstrap.com/docs/5.3/layout/breakpoints/)
