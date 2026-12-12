# Chapter 072: Solve Bootstrap Coding Challenges

## How to use this chapter

Read a challenge, identify its constraints, and sketch the HTML structure before viewing the solution. Then type the solution, run it, and change one detail. Each solution is a starting point, not a substitute for testing the finished page.

## Challenge 1: Responsive course cards

### Requirements

- Show three course cards.
- Stack on phones, use two columns on medium screens, and three columns on large screens.
- Give every card a title, description, and real action link.
- Keep card heights aligned within a row.

### Solution

```html
<section class="container py-4" aria-labelledby="courses-title">
  <h1 id="courses-title" class="mb-4">Choose a course</h1>
  <div class="row g-3">
    <div class="col-12 col-md-6 col-lg-4">
      <article class="card h-100">
        <div class="card-body d-flex flex-column">
          <h2 class="h4">Responsive layout</h2>
          <p>Practice containers, columns, and useful spacing.</p>
          <a class="btn btn-primary mt-auto" href="layout.html">Open course</a>
        </div>
      </article>
    </div>
    <div class="col-12 col-md-6 col-lg-4">
      <article class="card h-100">
        <div class="card-body d-flex flex-column">
          <h2 class="h4">Forms</h2>
          <p>Build labels, controls, validation, and feedback.</p>
          <a class="btn btn-primary mt-auto" href="forms.html">Open course</a>
        </div>
      </article>
    </div>
    <div class="col-12 col-md-6 col-lg-4">
      <article class="card h-100">
        <div class="card-body d-flex flex-column">
          <h2 class="h4">Components</h2>
          <p>Practice navigation, cards, and interactive patterns.</p>
          <a class="btn btn-primary mt-auto" href="components.html">Open course</a>
        </div>
      </article>
    </div>
  </div>
</section>
```

The column classes define the responsive count. `h-100` makes cards fill their column, and flex column with `mt-auto` aligns the actions at the bottom.

## Challenge 2: Accessible collapsed navigation

### Requirements

- Create a brand and three links.
- Collapse links below the large breakpoint.
- Label the toggler and connect it to the collapse region.
- Mark the current page.

### Solution

```html
<nav class="navbar navbar-expand-lg bg-body-tertiary" aria-label="Main navigation">
  <div class="container">
    <a class="navbar-brand" href="index.html">Study Hub</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
      data-bs-target="#study-menu" aria-controls="study-menu" aria-expanded="false"
      aria-label="Toggle main navigation">
      <span class="navbar-toggler-icon" aria-hidden="true"></span>
    </button>
    <div class="collapse navbar-collapse" id="study-menu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
        <li class="nav-item"><a class="nav-link active" href="courses.html" aria-current="page">Courses</a></li>
        <li class="nav-item"><a class="nav-link" href="contact.html">Contact</a></li>
      </ul>
    </div>
  </div>
</nav>
```

The toggler target matches the collapse ID and has an accessible name. The JavaScript bundle is required for open and close behavior.

## Challenge 3: Validated registration form

### Requirements

- Ask for a name and email.
- Require both values.
- Show Bootstrap feedback after an attempted submission.
- Do not submit an invalid form.

### Solution

```html
<form class="needs-validation" novalidate>
  <div class="mb-3">
    <label class="form-label" for="register-name">Name</label>
    <input class="form-control" id="register-name" name="name" required>
    <div class="invalid-feedback">Enter your name.</div>
  </div>
  <div class="mb-3">
    <label class="form-label" for="register-email">Email</label>
    <input class="form-control" id="register-email" name="email" type="email" required>
    <div class="invalid-feedback">Enter a valid email address.</div>
  </div>
  <button class="btn btn-primary" type="submit">Register</button>
</form>

<script>
  document.querySelectorAll('.needs-validation').forEach((form) => {
    form.addEventListener('submit', (event) => {
      if (!form.checkValidity()) {
        event.preventDefault();
        event.stopPropagation();
      }
      form.classList.add('was-validated');
    });
  });
</script>
```

The form uses native constraints and Bootstrap feedback. A real registration endpoint must validate values on the server as well.

## Challenge 4: Accessible dynamic tabs

### Requirements

- Switch between two panels on the same page.
- Use tab roles because the buttons reveal panels rather than navigate.
- Connect each tab and panel in both directions.
- Make the first panel active at page load.

### Solution

```html
<div class="nav nav-tabs" role="tablist" aria-label="Course details">
  <button class="nav-link active" id="summary-tab" type="button" role="tab"
    data-bs-toggle="tab" data-bs-target="#summary-panel" aria-controls="summary-panel"
    aria-selected="true" tabindex="0">Summary</button>
  <button class="nav-link" id="materials-tab" type="button" role="tab"
    data-bs-toggle="tab" data-bs-target="#materials-panel" aria-controls="materials-panel"
    aria-selected="false" tabindex="-1">Materials</button>
</div>
<div class="tab-content">
  <section class="tab-pane fade show active" id="summary-panel" role="tabpanel"
    aria-labelledby="summary-tab" tabindex="0">
    <h2>Summary</h2><p>Review the course goals.</p>
  </section>
  <section class="tab-pane fade" id="materials-panel" role="tabpanel"
    aria-labelledby="materials-tab" tabindex="0">
    <h2>Materials</h2><p>Gather the practice files.</p>
  </section>
</div>
```

This uses buttons because each control changes content in place. If controls navigated to separate pages, they should be links and should not use tab roles.

## Challenge 5: Build an accessible status card

### Requirements

- Show an upload that is 7 of 10 steps complete.
- Label the progress region.
- Make the width and numeric value agree.
- Include a text status.

### Solution

```html
<article class="card">
  <div class="card-body">
    <h2 class="h5">Project upload</h2>
    <p id="upload-status">7 of 10 steps complete</p>
    <div class="progress" role="progressbar" aria-labelledby="upload-status"
      aria-valuenow="7" aria-valuemin="0" aria-valuemax="10">
      <div class="progress-bar" style="width: 70%">70%</div>
    </div>
  </div>
</article>
```

Seven divided by ten is 70 percent. The progress element references the visible text and expresses its value in the same task units.

## Challenge 6: Diagnose and fix a layout issue

### Problem

A page has horizontal overflow on a phone because a table has many columns. Fix the page without hiding data.

### Solution

```html
<div class="table-responsive">
  <table class="table">
    <caption>Course results</caption>
    <thead><tr><th scope="col">Course</th><th scope="col">Score</th><th scope="col">Completed</th></tr></thead>
    <tbody><tr><th scope="row">Responsive design</th><td>92%</td><td>Yes</td></tr></tbody>
  </table>
</div>
```

The table scrolls inside its wrapper rather than forcing the entire page to overflow. The caption and header scopes preserve the data relationships.

## Self-check checklist

- Can you explain why each component or utility was chosen?
- Do all links navigate to real destinations?
- Do all buttons have the intended type and action?
- Are IDs unique and target selectors correct?
- Do labels, descriptions, and status values match?
- Does the page work by keyboard and at narrow widths?

## Chapter checkpoint

You are ready to continue when you can adapt the examples to a new page without copying classes blindly and can verify both the visual layout and interaction behavior.

## Quick recap

- Translate requirements into semantic structure before adding classes.
- Use responsive columns and utilities to shape the layout.
- Interactive plugins need matching JavaScript and target IDs.
- Expose state with labels and ARIA relationships.
- Test real destinations, keyboard flow, and narrow screens.

## References

- [Bootstrap documentation](https://getbootstrap.com/docs/5.3/)
