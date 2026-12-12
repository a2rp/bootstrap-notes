# Chapter 006: Use Bootstrap Containers and Breakpoints

## What you will learn

You will learn how containers keep content readable, compare fixed responsive containers with fluid containers, understand breakpoint names, and choose a container strategy for a page. The next chapters use containers as the base for Bootstrap's grid system.

## 1. What is a container?

A container is a wrapper that controls the width and horizontal spacing of a page's content. On a wide screen, a container can stop long lines of text from stretching across the whole monitor. On a narrow screen, it can use the available width while keeping comfortable side gutters.

Without a content wrapper, a paragraph might span a very wide screen:

```html
<main>
  <h1>Course overview</h1>
  <p>A long paragraph that stretches from one edge of the viewport to the other...</p>
</main>
```

With a container class:

```html
<main class="container">
  <h1>Course overview</h1>
  <p>The same paragraph sits within a readable content area.</p>
</main>
```

The container class applies responsive width behavior and horizontal padding. You do not need to manually set a different fixed pixel width for every screen.

## 2. `.container` and `.container-fluid`

### Responsive max-width container

Use `.container` when content should have a maximum width on larger screens and still fit smaller screens:

```html
<div class="container">
  <h1>Learning resources</h1>
  <p>Content stays within a centered reading area.</p>
</div>
```

Its maximum width changes at the framework's configured breakpoints. The precise values depend on the Bootstrap version and any Sass customization.

### Full-width container

Use `.container-fluid` when the section should span the viewport width at every size:

```html
<section class="container-fluid bg-light">
  <div class="container py-4">
    <h2>Full-width background</h2>
    <p>The background spans the screen, while the content stays centered.</p>
  </div>
</section>
```

This pattern is common: an outer full-width section creates a background band, and an inner responsive container aligns its text with the rest of the page.

## 3. Breakpoints are named width thresholds

A breakpoint is a viewport width at which responsive rules can begin applying. Bootstrap uses named breakpoint infixes in classes. Common names are:

| Infix | General idea |
| --- | --- |
| `sm` | Small screens and wider |
| `md` | Medium screens and wider |
| `lg` | Large screens and wider |
| `xl` | Extra-large screens and wider |
| `xxl` | Extra-extra-large screens and wider |

Most responsive classes are mobile-first. A class without an infix is the base behavior. A class with an infix applies at that named breakpoint and above.

For example:

```html
<div class="text-center text-md-start">
  Centered by default, then start-aligned at the medium breakpoint and wider.
</div>
```

The `text-center` class establishes the base alignment. The `text-md-start` class changes the alignment at `md` and above. The exact threshold belongs to the Bootstrap release and configuration loaded by the project.

## 4. Breakpoint-specific container classes

Container variants can request full width below a named breakpoint and a responsive maximum width at that breakpoint and above:

```html
<div class="container-md">
  <p>This container uses the medium container behavior from its breakpoint upward.</p>
</div>
```

Common container class patterns include:

```text
container       Responsive max-width behavior at the framework's breakpoints
container-fluid Full width at every viewport size
container-sm    Full width until the small breakpoint, then responsive max-width
container-md    Full width until the medium breakpoint, then responsive max-width
container-lg    Full width until the large breakpoint, then responsive max-width
container-xl    Full width until the extra-large breakpoint, then responsive max-width
container-xxl   Full width until the extra-extra-large breakpoint, then responsive max-width
```

Use the variant only when the content width should change at that threshold. A normal `.container` is often the clearest starting choice.

## 5. Keep background width separate from text width

A frequent design needs a full-width color band with centered content. Separate the background region from the inner content wrapper:

```html
<header class="container-fluid bg-primary text-white">
  <div class="container py-4">
    <p class="mb-1">Study Notes</p>
    <h1 class="mb-0">Build responsive interfaces</h1>
  </div>
</header>
```

The outer element spans the viewport and carries the background. The inner container controls the content width. This avoids stretching the heading across a wide monitor.

## 6. Containers and grid rows

Bootstrap's grid is usually placed inside a container. A simple pattern is:

```html
<div class="container">
  <div class="row">
    <div class="col">First content area</div>
    <div class="col">Second content area</div>
  </div>
</div>
```

The container establishes the overall content width. The row groups columns. The columns hold the actual content. Chapter 007 explains the grid rules and column sizing in detail.

Do not put arbitrary content directly inside a row as if it were a column. The normal structure is container, row, column, then content.

## 7. Use one consistent content edge

Pages feel more orderly when their main content aligns to a shared left and right edge. Place page sections in containers consistently:

```html
<header class="container py-3">Site title</header>
<main class="container py-4">Main page content</main>
<footer class="container py-3">Footer content</footer>
```

For a full-width colored banner, use the outer-fluid and inner-container pattern. Avoid giving every section a different arbitrary width unless the design has a clear reason.

## 8. Container padding and gutters

Containers include horizontal padding so content does not touch the viewport edges. Grid columns also have gutters. These spaces work together to make text and controls easier to read and tap.

Example with extra vertical breathing room:

```html
<main class="container py-5">
  <h1>Chapter library</h1>
  <p>Choose a topic to study.</p>
</main>
```

Here, `py-5` adds vertical padding. The container continues to manage horizontal width and padding. Avoid removing all side spacing from mobile content just to fit more text on screen.

## 9. Choose a container for the design goal

| Page section | Useful starting point | Reason |
| --- | --- | --- |
| Article or documentation text | `.container` | Limits line length on wider displays. |
| Full-bleed hero background with aligned text | `.container-fluid` outside and `.container` inside | Separates background width from content width. |
| Data display that intentionally spans the screen | `.container-fluid` | Preserves horizontal room for wide content. |
| A page that should expand only after a particular width | A breakpoint-specific container | Defines when the max-width behavior begins. |

The best choice depends on the content. A wide table may need a full-width or scrollable treatment; a long article usually benefits from a readable maximum width.

## 10. Common mistakes

### Using `.container-fluid` for every text section

Full width can create very long lines on a large monitor. Use a responsive max-width container when readability matters.

### Nesting many containers without a reason

Unnecessary nested containers add spacing and make alignment harder to predict. Use an outer fluid region and one inner container for a full-width background pattern.

### Treating `md` as a specific device

Breakpoints describe widths, not devices. A small laptop window can be narrower than a tablet held in landscape. Test based on available space, not only device labels.

### Adding a breakpoint class without a base style

Think through what happens below the breakpoint. A responsive class often modifies a base behavior, so define a sensible narrow-screen layout first.

### Hard-coding arbitrary widths too early

Fixed widths can create overflow. Start with the container system, then add a deliberate maximum width or custom rule only when the design requires it.

## 11. Exercises with solutions

### Exercise 1: Choose the wrapper

A long article should have a centered readable width on a large screen. Which container class is a sensible starting point?

**Solution:** Use `.container`. It provides responsive width behavior and limits content width on wider viewports.

### Exercise 2: Full-width color band

A hero background should stretch edge to edge, but its heading should align with the article below. Describe the structure.

**Solution:** Put the background on an outer `.container-fluid` section and place the heading inside an inner `.container`.

```html
<section class="container-fluid bg-light">
  <div class="container py-5">
    <h1>Course overview</h1>
  </div>
</section>
```

### Exercise 3: Read a responsive class

What does `text-center text-lg-start` request?

**Solution:** Center the text at the base width and change it to start alignment at the large breakpoint and wider.

### Exercise 4: Breakpoint or device?

True or false: the `md` breakpoint always means the user is on a tablet.

**Solution:** False. A breakpoint is a viewport-width threshold. A tablet, laptop, or resized window can fall on either side of it.

### Exercise 5: Grid structure

What is the normal parent structure for content inside a Bootstrap grid?

**Solution:** Place the grid inside a container, place columns inside a row, and place content inside columns.

```html
<div class="container">
  <div class="row">
    <div class="col">Content</div>
  </div>
</div>
```

## 12. Solved coding challenge: build a responsive course banner

### Challenge

Create a page header with a full-width dark background, a centered content area, a site label, a large heading, and a short description. Keep the text aligned with a normal page container.

### Solution

```html
<header class="container-fluid bg-dark text-white">
  <div class="container py-5">
    <p class="text-info fw-semibold mb-2">Bootstrap Notes</p>
    <h1 class="display-4">Learn by building</h1>
    <p class="lead mb-0">
      Practice layout, components, and responsive design one topic at a time.
    </p>
  </div>
</header>
```

The outer element provides the full-width background. The inner `.container` keeps the text centered in a readable width. The padding utility adds vertical space. The text remains in a natural reading order on narrow screens and does not require a fixed pixel width.

### How to verify it

- The background reaches both viewport edges.
- The text does not stretch across the entire width on a large screen.
- The heading wraps without causing horizontal scrolling on a narrow screen.
- The same content edge can line up with the main page content below.

## Chapter checkpoint

You are ready for Chapter 007 if you can explain the difference between `.container` and `.container-fluid`, describe what a breakpoint represents, and outline the container-row-column structure.

## Quick recap

- Containers control content width and provide horizontal spacing.
- Use `.container` for responsive maximum-width content and `.container-fluid` for full-width sections.
- Breakpoints are width thresholds, not device categories.
- Mobile-first classes begin with a base behavior and add changes at named widths.
- An outer fluid region with an inner container creates a full-width background and aligned content.
- Grid columns belong inside rows, which usually belong inside containers.

## References

- [Bootstrap containers](https://getbootstrap.com/docs/5.3/layout/containers/)
