# Chapter 067: Build a Responsive Landing Page Project

## Project goal

Build a responsive landing page for a beginner course. The page includes a collapsible navigation bar, a focused hero, feature cards, a call to action, and a footer. It uses semantic structure, responsive Bootstrap classes, and a small custom stylesheet.

## 1. Prepare the files

```text
course-landing/
  index.html
  styles.css
  assets/
    bootstrap.min.css
    bootstrap.bundle.min.js
```

Use matching local Bootstrap CSS and JavaScript files. The JavaScript bundle is needed for the responsive navbar collapse.

## 2. Create the page

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="A practical beginner course for building responsive web pages.">
    <title>Build Better Pages | Learn Web Layout</title>
    <link rel="stylesheet" href="assets/bootstrap.min.css">
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <a class="skip-link" href="#main-content">Skip to main content</a>

    <header>
      <nav class="navbar navbar-expand-lg bg-body border-bottom" aria-label="Main navigation">
        <div class="container">
          <a class="navbar-brand fw-bold" href="#top">Build Better Pages</a>
          <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
            data-bs-target="#main-menu" aria-controls="main-menu" aria-expanded="false"
            aria-label="Toggle main navigation">
            <span class="navbar-toggler-icon" aria-hidden="true"></span>
          </button>
          <div class="collapse navbar-collapse" id="main-menu">
            <ul class="navbar-nav ms-auto me-lg-3">
              <li class="nav-item"><a class="nav-link" href="#features">What you will learn</a></li>
              <li class="nav-item"><a class="nav-link" href="#plan">Study plan</a></li>
            </ul>
            <a class="btn btn-primary" href="#enroll">Start learning</a>
          </div>
        </div>
      </nav>
    </header>

    <main id="main-content">
      <section id="top" class="hero-section py-5">
        <div class="container py-lg-4">
          <div class="row align-items-center g-4">
            <div class="col-12 col-lg-7">
              <p class="text-primary fw-semibold">A PRACTICAL BEGINNER COURSE</p>
              <h1 class="display-4 fw-bold">Turn your first layout into a real page.</h1>
              <p class="lead mt-3">
                Learn structure, responsive grids, useful components, and the habits that make pages easier to use.
              </p>
              <div class="d-flex flex-column flex-sm-row gap-2 mt-4">
                <a class="btn btn-primary btn-lg" href="#enroll">Explore the course</a>
                <a class="btn btn-outline-secondary btn-lg" href="#features">See what you will learn</a>
              </div>
              <p class="small text-body-secondary mt-3 mb-0">Short lessons. Practical examples. A project you can show.</p>
            </div>
            <div class="col-12 col-lg-5">
              <div class="hero-panel p-4 p-md-5 rounded-4">
                <p class="text-uppercase small fw-semibold mb-2">Your first milestone</p>
                <h2 class="h3">Build a page that adapts.</h2>
                <p class="mb-0">Start with a simple structure, then make it work on phones and larger screens.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="features" class="py-5">
        <div class="container">
          <div class="row justify-content-center text-center mb-4">
            <div class="col-12 col-lg-8">
              <h2 class="display-6 fw-bold">Learn by building useful pieces</h2>
              <p class="text-body-secondary">Practice each idea in a small, focused example before combining it.</p>
            </div>
          </div>
          <div class="row g-3 g-lg-4">
            <div class="col-12 col-md-6 col-lg-4">
              <article class="card h-100">
                <div class="card-body p-4">
                  <p class="feature-number">01</p>
                  <h3 class="h4">Responsive structure</h3>
                  <p class="card-text">Organize content with containers, rows, columns, and sensible spacing.</p>
                </div>
              </article>
            </div>
            <div class="col-12 col-md-6 col-lg-4">
              <article class="card h-100">
                <div class="card-body p-4">
                  <p class="feature-number">02</p>
                  <h3 class="h4">Clear components</h3>
                  <p class="card-text">Build navigation, cards, buttons, and forms with consistent behavior.</p>
                </div>
              </article>
            </div>
            <div class="col-12 col-md-6 col-lg-4">
              <article class="card h-100">
                <div class="card-body p-4">
                  <p class="feature-number">03</p>
                  <h3 class="h4">Accessible details</h3>
                  <p class="card-text">Use semantic markup, keyboard support, labels, and visible focus states.</p>
                </div>
              </article>
            </div>
          </div>
        </div>
      </section>

      <section id="plan" class="py-5 bg-body-tertiary">
        <div class="container">
          <div class="row align-items-center g-4">
            <div class="col-12 col-lg-6">
              <h2 class="display-6 fw-bold">A simple path from idea to practice</h2>
              <p>Follow a steady sequence and use the project work to check what you understand.</p>
            </div>
            <div class="col-12 col-lg-6">
              <ol class="list-group list-group-numbered">
                <li class="list-group-item">Understand the page and its content.</li>
                <li class="list-group-item">Build a flexible layout.</li>
                <li class="list-group-item">Add components and interactions.</li>
                <li class="list-group-item">Test across screens and improve.</li>
              </ol>
            </div>
          </div>
        </div>
      </section>

      <section id="enroll" class="py-5">
        <div class="container">
          <div class="cta-panel text-center p-4 p-md-5 rounded-4">
            <h2 class="display-6 fw-bold">Ready to make your first version?</h2>
            <p class="lead">Choose one small page idea and practice one layout decision at a time.</p>
            <a class="btn btn-primary btn-lg" href="#plan">View the course outline</a>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-top py-4">
      <div class="container d-flex flex-column flex-sm-row justify-content-between gap-2">
        <p class="mb-0">Build Better Pages</p>
        <p class="mb-0 text-body-secondary">Learn at a steady pace and keep practicing.</p>
      </div>
    </footer>

    <script src="assets/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

## 3. Add custom styles

```css
:root {
  --hero-background: #eef3ff;
  --hero-accent: #dce7ff;
}

body {
  min-width: 320px;
}

.skip-link {
  position: absolute;
  inset-block-start: 0.5rem;
  inset-inline-start: 0.5rem;
  z-index: 10;
  padding: 0.75rem 1rem;
  transform: translateY(-150%);
  background: var(--bs-body-bg);
  color: var(--bs-body-color);
}

.skip-link:focus {
  transform: translateY(0);
}

.hero-section {
  background: var(--hero-background);
}

.hero-panel,
.cta-panel {
  background: var(--hero-accent);
}

.feature-number {
  color: var(--bs-primary);
  font-weight: 700;
  letter-spacing: 0.08em;
}

@media (prefers-reduced-motion: no-preference) {
  .skip-link {
    transition: transform 150ms ease;
  }
}
```

Custom styles define a small visual theme and a skip link. Bootstrap supplies the grid and components. Check contrast for custom colors and ensure focus on the skip link is visible.

## 4. Understand the layout decisions

- The hero uses a two-column layout on large screens and stacks on phones.
- Feature cards use one, two, then three columns across breakpoints.
- The CTA is a distinct section with one clear action.
- The navbar collapses below the large breakpoint.
- Custom CSS is limited to page-specific decoration and behavior.

## 5. Test the project

1. Confirm both local Bootstrap files load without errors.
2. Open the page at narrow, medium, and wide viewport sizes.
3. Open and close the navbar using a keyboard and a touch screen.
4. Follow every link and confirm the destination exists.
5. Tab from the start of the page and verify the skip link appears on focus.
6. Check text and button contrast, especially in the hero.
7. Test zoom and reduced motion.

## 6. Common project issues

### Navbar button does not work

Confirm the JavaScript bundle loads and the toggler target matches the collapse ID.

### Hero text overflows

Check the heading length and column width. Let it wrap rather than forcing a fixed height.

### Cards do not align

Use `h-100` on cards inside equal grid columns and inspect their content lengths.

### Skip link stays hidden

Check the focus selector, stacking order, and transform rule.

### Custom colors are hard to read

Adjust the foreground and background pair, then inspect text and focus contrast.

## 7. Project exercises with solutions

### Exercise 1: Add a fourth feature

How should the fourth card fit on tablet and desktop widths?

**Solution:** Add another `col-12 col-md-6 col-lg-4` item. It forms a new row as needed while preserving the same responsive widths.

### Exercise 2: Add a current page state

If a navbar link points to the current page, which attribute can identify it?

**Solution:** Add `aria-current="page"` to that link and provide the matching active styling.

### Exercise 3: Make the call to action clearer

What should be checked if “View course outline” links to a missing page?

**Solution:** Create the destination page or change the href to a real section or route.

### Exercise 4: Check the skip link

How can you test the skip link without a mouse?

**Solution:** Reload the page, press Tab, confirm the skip link receives visible focus, then press Enter and confirm focus or scroll moves to the main content.

## 8. Solved coding challenge: add a pricing choice

### Challenge

Add a compact pricing section with two cards. Keep cards stacked on phones and side by side from medium screens. Make the recommended plan understandable without relying on color alone.

### Solution

```html
<section class="py-5" aria-labelledby="plans-title">
  <div class="container">
    <h2 id="plans-title" class="text-center mb-4">Choose a learning plan</h2>
    <div class="row justify-content-center g-3">
      <div class="col-12 col-md-6 col-lg-5">
        <article class="card h-100">
          <div class="card-body p-4">
            <h3 class="h4">Self-paced</h3>
            <p>Learn with examples and practice projects.</p>
            <a class="btn btn-outline-primary" href="#enroll">Choose self-paced</a>
          </div>
        </article>
      </div>
      <div class="col-12 col-md-6 col-lg-5">
        <article class="card h-100 border-primary">
          <div class="card-body p-4">
            <p class="badge text-bg-primary">Recommended</p>
            <h3 class="h4">Guided practice</h3>
            <p>Follow milestones and complete a project review.</p>
            <a class="btn btn-primary" href="#enroll">Choose guided practice</a>
          </div>
        </article>
      </div>
    </div>
  </div>
</section>
```

The grid stacks plans on small screens and places them side by side from medium widths. “Recommended” is visible text, so the state is not communicated only by a border color.

## Final review

- The page has a logical heading hierarchy and a skip link.
- The navbar works at narrow and wide widths.
- The hero, cards, study plan, and CTA have clear content roles.
- Every link has a real destination.
- Text contrast, keyboard focus, and reduced motion are checked.

## Quick recap

- Build a page around clear sections and a single main action.
- Use responsive columns and flexible spacing instead of fixed page widths.
- Keep the navbar collapse script loaded and targets matched.
- Add page-specific styles only where Bootstrap utilities are not enough.
- Test the full page across sizes and interaction modes.

## References

- [Bootstrap grid system](https://getbootstrap.com/docs/5.3/layout/grid/)
