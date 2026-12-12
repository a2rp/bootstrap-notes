# Chapter 071: Practice with Solved Exercises

## How to use this chapter

Try each exercise before reading its solution. Write the markup, test it in a browser, and then compare your result with the explanation. The exercises revisit layout, utilities, components, forms, and accessibility.

## Exercise 1: Center content in a readable container

Create a centered content area with vertical padding and a heading.

**Solution:**

```html
<main class="container py-4">
  <h1>Learning notes</h1>
</main>
```

The container provides a responsive maximum width and horizontal centering. `py-4` adds vertical padding.

## Exercise 2: Create a responsive two-column row

Make two cards stack on phones and appear side by side from the medium breakpoint.

**Solution:**

```html
<div class="row g-3">
  <div class="col-12 col-md-6"><article class="card h-100"><div class="card-body">First card</div></article></div>
  <div class="col-12 col-md-6"><article class="card h-100"><div class="card-body">Second card</div></article></div>
</div>
```

The full-width columns stack by default. From `md`, each takes half the row. `g-3` creates gutters.

## Exercise 3: Align actions to opposite ends

Place a title at the start and a button at the end of the same row.

**Solution:**

```html
<div class="d-flex justify-content-between align-items-center gap-3">
  <h2 class="h4 mb-0">Recent lessons</h2>
  <a class="btn btn-outline-primary" href="lessons.html">View all</a>
</div>
```

Flex utilities align the elements. The gap prevents them from touching when space is tight.

## Exercise 4: Identify a current navigation link

Mark a “Courses” link as the current page.

**Solution:**

```html
<a class="nav-link active" href="courses.html" aria-current="page">Courses</a>
```

The active class provides visual state. `aria-current` communicates the current page semantically.

## Exercise 5: Add a responsive image

Make an informative image scale within its parent and describe it.

**Solution:**

```html
<img class="img-fluid" src="images/layout.png" alt="A three-column page layout sketch">
```

The responsive class prevents overflow. Alternative text describes the image's useful information.

## Exercise 6: Build a labeled select

Create a select field for choosing a course level.

**Solution:**

```html
<label class="form-label" for="course-level">Course level</label>
<select class="form-select" id="course-level" name="level">
  <option value="">Choose a level</option>
  <option value="beginner">Beginner</option>
  <option value="advanced">Advanced</option>
</select>
```

The label's `for` matches the control ID, and `name` defines the submitted field key.

## Exercise 7: Group one-of-many choices

Create two radio choices that share one group.

**Solution:**

```html
<fieldset>
  <legend class="fs-6">Study pace</legend>
  <div class="form-check">
    <input class="form-check-input" type="radio" id="pace-flexible" name="pace" value="flexible">
    <label class="form-check-label" for="pace-flexible">Flexible</label>
  </div>
  <div class="form-check">
    <input class="form-check-input" type="radio" id="pace-guided" name="pace" value="guided">
    <label class="form-check-label" for="pace-guided">Guided</label>
  </div>
</fieldset>
```

The shared name groups the controls so only one is selected. Each option still has a unique ID and label.

## Exercise 8: Add a collapse panel

Create a button that reveals one panel.

**Solution:**

```html
<button class="btn btn-primary" type="button" data-bs-toggle="collapse"
  data-bs-target="#details" aria-controls="details" aria-expanded="false">
  Show details
</button>
<div class="collapse" id="details">Extra information.</div>
```

The target and ID match. Bootstrap JavaScript is required for the behavior.

## Exercise 9: Make an accessible modal trigger

Create a button that opens a named modal.

**Solution:**

```html
<button type="button" data-bs-toggle="modal" data-bs-target="#help">Open help</button>
<div class="modal fade" id="help" tabindex="-1" aria-labelledby="help-title">
  <div class="modal-dialog"><div class="modal-content">
    <div class="modal-header"><h2 id="help-title" class="modal-title fs-5">Help</h2></div>
    <div class="modal-body">Help text.</div>
  </div></div>
</div>
```

The trigger target matches the modal ID, and `aria-labelledby` connects the dialog to its title.

## Exercise 10: Show a progress value

Represent 4 of 10 tasks complete.

**Solution:**

```html
<p id="task-progress-label">Tasks complete: 4 of 10</p>
<div class="progress" role="progressbar" aria-labelledby="task-progress-label"
  aria-valuenow="4" aria-valuemin="0" aria-valuemax="10">
  <div class="progress-bar" style="width: 40%">40%</div>
</div>
```

The numeric range uses tasks. The visual width is the corresponding percentage.

## Exercise 11: Make a table responsive

Wrap a semantic table so it can scroll inside its region on a narrow screen.

**Solution:**

```html
<div class="table-responsive">
  <table class="table">
    <caption>Course completion</caption>
    <thead><tr><th scope="col">Course</th><th scope="col">Status</th></tr></thead>
    <tbody><tr><th scope="row">Forms</th><td>Complete</td></tr></tbody>
  </table>
</div>
```

The caption and scoped headers clarify relationships. The wrapper handles horizontal overflow.

## Exercise 12: Give an icon-only button a name

Create a copy button with a decorative icon.

**Solution:**

```html
<button class="btn btn-outline-secondary" type="button" aria-label="Copy example">
  <span aria-hidden="true">⧉</span>
</button>
```

The button's accessible name describes its action. The icon is hidden to avoid duplicate announcements.

## Exercise 13: Write a useful error message

An email field is required and currently empty. Write a helpful message and connect it.

**Solution:**

```html
<label for="email" class="form-label">Email</label>
<input class="form-control is-invalid" id="email" type="email" required
  aria-invalid="true" aria-describedby="email-error">
<div class="invalid-feedback" id="email-error">Enter an email address to continue.</div>
```

The message says what the user should do, and the input references its error.

## Exercise 14: Choose the right component

Should a short “Saved” confirmation use an alert, modal, or toast?

**Solution:** A toast is suitable for a brief, nonblocking confirmation. If the message is important or requires action, use a persistent alert or inline feedback instead.

## Exercise 15: Fix a broken dropdown

The button uses `data-bs-toggle="collapse"`, but should open a dropdown. Name the fix.

**Solution:** Use `data-bs-toggle="dropdown"`, ensure the menu markup is present, and load a matching Bootstrap JavaScript bundle.

## Solved coding challenge: responsive course summary

### Challenge

Create a card with a title, short description, progress bar, and action link. It should span full width on phones and half width from medium screens. Keep progress accessible.

### Solution

```html
<div class="row g-3">
  <div class="col-12 col-md-6">
    <article class="card h-100">
      <div class="card-body">
        <h2 class="h4">Responsive layout</h2>
        <p>Practice containers, rows, and columns.</p>
        <p id="layout-progress-label">Lessons complete: 3 of 5</p>
        <div class="progress mb-3" role="progressbar" aria-labelledby="layout-progress-label"
          aria-valuenow="3" aria-valuemin="0" aria-valuemax="5">
          <div class="progress-bar" style="width: 60%">60%</div>
        </div>
        <a class="btn btn-primary" href="layout-course.html">Continue course</a>
      </div>
    </article>
  </div>
</div>
```

The grid is responsive, the card uses semantic content, and the progress description and range are associated. In a real page, the link must point to an existing course destination.

## Chapter checkpoint

You are ready to move on when you can solve these patterns without copying and explain the relationship between each Bootstrap class and the HTML behavior.

## Quick recap

- Use containers, rows, and columns for responsive layout.
- Match semantics to purpose: links navigate, buttons act.
- Connect labels, errors, panels, and progress descriptions.
- Load JavaScript for interactive components.
- Verify with keyboard, realistic content, and narrow viewport testing.

## References

- [Bootstrap documentation](https://getbootstrap.com/docs/5.3/)
