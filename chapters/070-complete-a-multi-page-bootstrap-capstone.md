# Chapter 070: Complete a Multi-Page Bootstrap Capstone

## Project goal

Create a small learning site with three connected pages: Home, Courses, and Contact. Use a shared responsive navigation bar, consistent styling, real page links, accessible content, and a form with client-side feedback.

## 1. Create the project structure

```text
learning-site/
  index.html
  courses.html
  contact.html
  styles.css
  assets/
    bootstrap.min.css
    bootstrap.bundle.min.js
```

Use the same local Bootstrap version for all pages. Each page loads the shared stylesheet and bundle. Keeping the filenames and shared assets consistent makes the pages feel like one site.

## 2. Build the Home page

Save this as `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Learn Space | Home</title>
    <link rel="stylesheet" href="assets/bootstrap.min.css">
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <a class="skip-link" href="#main-content">Skip to main content</a>
    <header>
      <nav class="navbar navbar-expand-lg bg-body border-bottom" aria-label="Main navigation">
        <div class="container">
          <a class="navbar-brand fw-bold" href="index.html">Learn Space</a>
          <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
            data-bs-target="#site-navigation" aria-controls="site-navigation"
            aria-expanded="false" aria-label="Toggle main navigation">
            <span class="navbar-toggler-icon" aria-hidden="true"></span>
          </button>
          <div class="collapse navbar-collapse" id="site-navigation">
            <ul class="navbar-nav ms-auto me-lg-3">
              <li class="nav-item"><a class="nav-link active" href="index.html" aria-current="page">Home</a></li>
              <li class="nav-item"><a class="nav-link" href="courses.html">Courses</a></li>
              <li class="nav-item"><a class="nav-link" href="contact.html">Contact</a></li>
            </ul>
            <a class="btn btn-primary" href="courses.html">Explore courses</a>
          </div>
        </div>
      </nav>
    </header>

    <main id="main-content">
      <section class="home-hero py-5">
        <div class="container py-lg-4">
          <div class="row align-items-center g-4">
            <div class="col-12 col-lg-7">
              <p class="text-primary fw-semibold">LEARN BY BUILDING</p>
              <h1 class="display-4 fw-bold">Make steady progress with practical lessons.</h1>
              <p class="lead">Explore focused courses, practice each idea, and build projects that show what you know.</p>
              <a class="btn btn-primary btn-lg" href="courses.html">Browse courses</a>
            </div>
            <div class="col-12 col-lg-5">
              <div class="p-4 p-lg-5 rounded-4 hero-card">
                <h2 class="h3">A clear path forward</h2>
                <p class="mb-0">Start with fundamentals, practice in small steps, then combine them in a project.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="container py-5" aria-labelledby="home-courses-title">
        <div class="d-flex justify-content-between align-items-end gap-3 mb-4">
          <div>
            <p class="text-primary fw-semibold mb-1">GET STARTED</p>
            <h2 id="home-courses-title" class="h1 mb-0">Featured courses</h2>
          </div>
          <a href="courses.html">All courses</a>
        </div>
        <div class="row g-3">
          <div class="col-12 col-md-6 col-lg-4">
            <article class="card h-100"><div class="card-body">
              <h3 class="h4">Responsive layout</h3>
              <p>Learn containers, columns, and adaptable page structure.</p>
              <a href="courses.html#responsive-layout">View course</a>
            </div></article>
          </div>
          <div class="col-12 col-md-6 col-lg-4">
            <article class="card h-100"><div class="card-body">
              <h3 class="h4">Useful components</h3>
              <p>Build navigation, forms, cards, and clear feedback.</p>
              <a href="courses.html#components">View course</a>
            </div></article>
          </div>
          <div class="col-12 col-md-6 col-lg-4">
            <article class="card h-100"><div class="card-body">
              <h3 class="h4">Accessible interfaces</h3>
              <p>Practice labels, keyboard access, contrast, and semantic structure.</p>
              <a href="courses.html#accessibility">View course</a>
            </div></article>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-top py-4"><div class="container d-flex flex-column flex-sm-row justify-content-between gap-2">
      <p class="mb-0">Learn Space</p><a href="contact.html">Contact the team</a>
    </div></footer>
    <script src="assets/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

## 3. Build the Courses page

Create `courses.html` by reusing the same document head, navigation, skip link, and footer. Change the title to `Learn Space | Courses`, set Courses as the current page, and use this main content:

```html
<main id="main-content" class="container py-5">
  <header class="mb-4">
    <p class="text-primary fw-semibold mb-1">COURSE CATALOG</p>
    <h1>Courses</h1>
    <p class="lead">Choose a topic and practice it with focused examples.</p>
  </header>
  <div class="row g-3">
    <div class="col-12 col-lg-4" id="responsive-layout">
      <article class="card h-100"><div class="card-body">
        <h2 class="h4">Responsive layout</h2>
        <p>Build pages that adapt with containers, grid columns, and spacing.</p>
        <p><span class="badge text-bg-primary">Beginner</span></p>
        <a class="btn btn-outline-primary" href="contact.html">Ask about this course</a>
      </div></article>
    </div>
    <div class="col-12 col-lg-4" id="components">
      <article class="card h-100"><div class="card-body">
        <h2 class="h4">Useful components</h2>
        <p>Practice navigation, forms, cards, and interactive feedback.</p>
        <p><span class="badge text-bg-primary">Beginner</span></p>
        <a class="btn btn-outline-primary" href="contact.html">Ask about this course</a>
      </div></article>
    </div>
    <div class="col-12 col-lg-4" id="accessibility">
      <article class="card h-100"><div class="card-body">
        <h2 class="h4">Accessible interfaces</h2>
        <p>Use semantics, labels, keyboard support, and clear contrast.</p>
        <p><span class="badge text-bg-primary">Beginner</span></p>
        <a class="btn btn-outline-primary" href="contact.html">Ask about this course</a>
      </div></article>
    </div>
  </div>
</main>
```

## 4. Build the Contact page

Create `contact.html` with the same shared shell, set Contact as the current page, and use a labeled form in its main region:

```html
<main id="main-content" class="container py-5">
  <div class="row justify-content-center">
    <div class="col-12 col-md-10 col-lg-8">
      <section class="card"><div class="card-body p-4">
        <h1>Contact the team</h1>
        <p id="contact-help">Send a question about a course or learning plan.</p>
        <p id="contact-status" role="status" aria-live="polite"></p>
        <form id="contact-form" class="needs-validation" novalidate aria-describedby="contact-help">
          <div class="mb-3">
            <label class="form-label" for="name">Name</label>
            <input class="form-control" id="name" name="name" required minlength="2">
            <div class="invalid-feedback">Enter at least 2 characters for your name.</div>
          </div>
          <div class="mb-3">
            <label class="form-label" for="email">Email</label>
            <input class="form-control" id="email" name="email" type="email" required>
            <div class="invalid-feedback">Enter a valid email address.</div>
          </div>
          <div class="mb-3">
            <label class="form-label" for="question">Question</label>
            <textarea class="form-control" id="question" name="question" rows="5" required minlength="10"></textarea>
            <div class="invalid-feedback">Write a question with at least 10 characters.</div>
          </div>
          <button class="btn btn-primary" type="submit">Check message</button>
        </form>
      </div></section>
    </div>
  </div>
</main>
<script>
  const form = document.getElementById('contact-form');
  const status = document.getElementById('contact-status');
  form.addEventListener('submit', (event) => {
    event.preventDefault();
    form.classList.add('was-validated');
    if (form.checkValidity()) {
      status.textContent = 'The example passed browser checks. It has not been sent.';
    } else {
      status.textContent = 'Correct the highlighted fields and try again.';
    }
  });
</script>
```

The contact example performs browser checks only. A production form must submit to a secure server endpoint and validate submitted values again on the server.

## 5. Add shared visual styles

Save as `styles.css`:

```css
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

.home-hero {
  background: #eef3ff;
}

.hero-card {
  background: #dce7ff;
}
```

The CSS is shared across the pages so their visual identity stays consistent. Check contrast for the custom hero colors and change them if your text treatment differs.

## 6. Review page structure and navigation

- Every page uses the same brand and navigation order.
- The current page link uses active styling and `aria-current="page"`.
- Each page has one clear main heading.
- Internal links use the correct local filename and section ID.
- The navbar collapse target is unique within each page.
- The skip link points to the main content on that page.

## 7. Test the complete capstone

1. Open each HTML file and follow every navigation link.
2. Test the navbar at phone and desktop widths.
3. Submit the contact form empty, invalid, and valid.
4. Confirm the form tells the truth about whether data was sent.
5. Use only a keyboard to navigate and check focus visibility.
6. Test long text, zoom, and narrow screens.
7. Check browser console and network panel for missing assets.

## 8. Common project issues

### One page has different navigation

Compare the shared header markup across files and keep links consistent.

### Internal link leads nowhere

Check the filename, section fragment, and spelling of the target ID.

### Collapse behavior fails on one page

Check that its target ID matches and the bundle is loaded on that page.

### Form reports a message was sent without a server

Use honest text for a local validation example. Do not claim delivery unless the server accepted the data.

### Styles diverge across pages

Load the shared stylesheet in every document and avoid unnecessary page-specific overrides.

## 9. Solved capstone challenge: add a FAQ page section

### Challenge

Add a FAQ section to the Home page with two collapsible answers. Use unique IDs and accessible control relationships.

### Solution

Place this section before the footer in `index.html`:

```html
<section class="container py-5" aria-labelledby="faq-title">
  <h2 id="faq-title">Frequently asked questions</h2>
  <div class="accordion" id="home-faq">
    <div class="accordion-item">
      <h3 class="accordion-header" id="faq-start-heading">
        <button class="accordion-button" type="button" data-bs-toggle="collapse"
          data-bs-target="#faq-start-panel" aria-expanded="true"
          aria-controls="faq-start-panel">How should I begin?</button>
      </h3>
      <div id="faq-start-panel" class="accordion-collapse collapse show"
        aria-labelledby="faq-start-heading" data-bs-parent="#home-faq">
        <div class="accordion-body">Choose one course and practice its first example.</div>
      </div>
    </div>
    <div class="accordion-item">
      <h3 class="accordion-header" id="faq-practice-heading">
        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse"
          data-bs-target="#faq-practice-panel" aria-expanded="false"
          aria-controls="faq-practice-panel">How often should I practice?</button>
      </h3>
      <div id="faq-practice-panel" class="accordion-collapse collapse"
        aria-labelledby="faq-practice-heading" data-bs-parent="#home-faq">
        <div class="accordion-body">Short, regular practice sessions help you retain ideas.</div>
      </div>
    </div>
  </div>
</section>
```

The headings and IDs are unique. Each button targets its panel, and the first panel's initial expanded state matches its visible `show` class.

## Final review

- All three pages share assets, navigation, and visual styling.
- Links and fragments lead to real content.
- Responsive collapse works and has a descriptive control label.
- The contact form gives useful feedback and does not claim an unsent message was delivered.
- Keyboard access, contrast, focus, and responsive widths are checked.

## Quick recap

- A multi-page site reuses a consistent shell and local assets.
- Keep active-page state and internal links correct on every page.
- Use semantic sections and responsive grid layouts.
- Validate forms accessibly and describe the actual submission behavior.
- Test navigation and form flows across all pages before delivery.

## References

- [Bootstrap getting started](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
