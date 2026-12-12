# Chapter 068: Build a Dashboard Interface Project

## Project goal

Build a responsive learner dashboard with a header, compact navigation, summary cards, a progress indicator, and a semantic activity table. The project practices Bootstrap grid, cards, forms, tables, and accessibility in one interface.

## 1. Prepare project files

```text
learner-dashboard/
  index.html
  styles.css
  assets/
    bootstrap.min.css
    bootstrap.bundle.min.js
```

Use matching local Bootstrap CSS and JavaScript files. The bundle powers the mobile navigation collapse.

## 2. Build the dashboard page

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Learner dashboard</title>
    <link rel="stylesheet" href="assets/bootstrap.min.css">
    <link rel="stylesheet" href="styles.css">
  </head>
  <body class="bg-body-tertiary">
    <a class="skip-link" href="#dashboard-main">Skip to dashboard content</a>

    <header class="navbar navbar-expand-lg bg-body border-bottom">
      <div class="container-fluid px-3 px-lg-4">
        <a class="navbar-brand fw-bold" href="#dashboard-main">Learning Space</a>
        <button class="navbar-toggler d-lg-none" type="button" data-bs-toggle="collapse"
          data-bs-target="#dashboard-navigation" aria-controls="dashboard-navigation"
          aria-expanded="false" aria-label="Toggle dashboard navigation">
          <span class="navbar-toggler-icon" aria-hidden="true"></span>
        </button>
        <div class="collapse navbar-collapse d-lg-flex" id="dashboard-navigation">
          <nav class="ms-lg-auto" aria-label="Dashboard navigation">
            <ul class="navbar-nav flex-lg-row gap-lg-3">
              <li class="nav-item"><a class="nav-link active" href="#dashboard-main" aria-current="page">Overview</a></li>
              <li class="nav-item"><a class="nav-link" href="#activity">Activity</a></li>
              <li class="nav-item"><a class="nav-link" href="#goals">Goals</a></li>
            </ul>
          </nav>
          <a class="btn btn-outline-primary mt-3 mt-lg-0 ms-lg-3" href="#profile">Profile</a>
        </div>
      </div>
    </header>

    <main id="dashboard-main" class="container-fluid px-3 px-lg-4 py-4">
      <div class="row g-4">
        <aside id="profile" class="col-12 col-lg-3 col-xl-2">
          <section class="card">
            <div class="card-body">
              <p class="text-body-secondary small mb-1">SIGNED IN AS</p>
              <h1 class="h5">Asha Sharma</h1>
              <p class="mb-0">Front-end learner</p>
            </div>
          </section>
          <section id="goals" class="card mt-3">
            <div class="card-body">
              <h2 class="h6">Weekly goal</h2>
              <p>3 of 5 lessons complete</p>
              <div class="progress" role="progressbar" aria-label="Weekly learning goal"
                aria-valuenow="3" aria-valuemin="0" aria-valuemax="5">
                <div class="progress-bar" style="width: 60%">60%</div>
              </div>
            </div>
          </section>
        </aside>

        <div class="col-12 col-lg-9 col-xl-10">
          <div class="d-flex flex-column flex-md-row justify-content-between align-items-md-center gap-2 mb-4">
            <div>
              <p class="text-primary fw-semibold mb-1">YOUR LEARNING</p>
              <h2 class="h1 mb-0">Overview</h2>
            </div>
            <a class="btn btn-primary" href="#activity">Continue learning</a>
          </div>

          <section aria-label="Learning summary" class="row g-3 mb-4">
            <div class="col-12 col-sm-6 col-xl-4">
              <article class="card h-100"><div class="card-body">
                <h3 class="h6 text-body-secondary">Courses in progress</h3>
                <p class="display-6 fw-semibold mb-0">4</p>
              </div></article>
            </div>
            <div class="col-12 col-sm-6 col-xl-4">
              <article class="card h-100"><div class="card-body">
                <h3 class="h6 text-body-secondary">Lessons completed</h3>
                <p class="display-6 fw-semibold mb-0">18</p>
              </div></article>
            </div>
            <div class="col-12 col-sm-6 col-xl-4">
              <article class="card h-100"><div class="card-body">
                <h3 class="h6 text-body-secondary">Practice sessions</h3>
                <p class="display-6 fw-semibold mb-0">7</p>
              </div></article>
            </div>
          </section>

          <section id="activity" class="card">
            <div class="card-header bg-body d-flex flex-column flex-sm-row justify-content-between gap-2">
              <h2 class="h5 mb-0">Recent activity</h2>
              <label class="visually-hidden" for="activity-filter">Filter activity</label>
              <select class="form-select form-select-sm activity-filter" id="activity-filter" name="filter">
                <option value="all">All activity</option>
                <option value="complete">Completed</option>
                <option value="progress">In progress</option>
              </select>
            </div>
            <div class="table-responsive">
              <table class="table table-hover align-middle mb-0">
                <caption class="visually-hidden">Recent course activity and progress</caption>
                <thead>
                  <tr><th scope="col">Course</th><th scope="col">Last activity</th><th scope="col">Status</th></tr>
                </thead>
                <tbody>
                  <tr>
                    <th scope="row">Responsive layout</th>
                    <td>Today</td>
                    <td><span class="badge text-bg-primary">In progress</span></td>
                  </tr>
                  <tr>
                    <th scope="row">Form fundamentals</th>
                    <td>Yesterday</td>
                    <td><span class="badge text-bg-success">Completed</span></td>
                  </tr>
                  <tr>
                    <th scope="row">CSS spacing</th>
                    <td>Monday</td>
                    <td><span class="badge text-bg-primary">In progress</span></td>
                  </tr>
                </tbody>
              </table>
            </div>
          </section>
        </div>
      </div>
    </main>

    <script src="assets/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

The dashboard layout uses a narrow profile column on larger screens and stacks it above the main content on phones. Summary cards wrap naturally. The table scrolls inside its responsive wrapper when its columns do not fit.

## 3. Add custom layout styles

```css
body {
  min-width: 320px;
}

.activity-filter {
  max-width: 12rem;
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
```

Keep page-specific rules small. Use Bootstrap utilities for the grid, spacing, cards, and table, and custom CSS only for details that the utilities do not express clearly.

## 4. Understand the component choices

- The header groups the brand and responsive navigation.
- The profile and weekly goal appear in an `aside` because they support the main dashboard task.
- Summary cards present concise measures.
- The progress bar has an accessible name and numeric range.
- The activity table uses header scope and a caption.
- Status badges contain text, so meaning is not color-only.

## 5. Test responsive and keyboard behavior

1. At phone width, open the navigation and confirm it does not cover or hide its links.
2. Check that the profile and goal stack above the main dashboard.
3. Check the summary cards wrap without horizontal page overflow.
4. Scroll the table inside its wrapper on a narrow screen.
5. Tab through navigation, profile, filters, and actions.
6. Confirm the progress value and status text match the displayed content.

## 6. Common project issues

### Collapse does not open

Check the JavaScript bundle and the toggler target ID.

### Table causes whole-page overflow

Keep the table inside `.table-responsive` and check that no outer child has a fixed width.

### Status meaning depends on color

Keep visible badge text such as “Completed” and “In progress”.

### Progress numbers disagree

Update the width, visible label, and ARIA value from one source of application state.

### Too much data on the dashboard

Show the information needed for the next decision and move secondary detail to a focused page.

## 7. Project exercises with solutions

### Exercise 1: Add an unread count

Where should an unread message count appear in the dashboard?

**Solution:** Add a small badge beside a Messages link and include the count as text, for example “3 unread”.

### Exercise 2: Adapt summary cards

Which classes make summary cards full width on phones, half width from small screens, and one third width on extra-large screens?

**Solution:** `col-12 col-sm-6 col-xl-4`.

### Exercise 3: Make the table contextual

What elements identify row and column headings?

**Solution:** Use `<th scope="col">` for column headers and `<th scope="row">` for each row's course name.

### Exercise 4: Fix a progress update

If the learner completes one more lesson out of five, what must be updated?

**Solution:** Update the numeric value to 4, the bar width to 80 percent, and the displayed status text to “4 of 5 lessons complete”.

## 8. Solved coding challenge: add a no-activity state

### Challenge

Show a useful empty state in the activity table when the learner has no recorded activity.

### Solution

Replace the table body rows with one row spanning all three columns:

```html
<tbody>
  <tr>
    <td colspan="3" class="text-center py-4">
      <p class="fw-semibold mb-1">No activity yet</p>
      <p class="text-body-secondary mb-3">Start a lesson to see your progress here.</p>
      <a class="btn btn-primary btn-sm" href="#activity">Browse lessons</a>
    </td>
  </tr>
</tbody>
```

The message explains the empty state and gives a next action. In a real app, make the link point to the actual lesson list.

## Final review

- The page works at phone, tablet, and desktop widths.
- Navigation collapse and controls work with keyboard and touch.
- Progress and status text match the displayed state.
- The activity table retains its semantic header structure.
- Focus, contrast, and table overflow are checked.

## Quick recap

- A dashboard should prioritize a small set of useful summary and activity information.
- Use the grid to make side regions and cards responsive.
- Tables need captions and correct header relationships.
- Progress and badges should communicate state beyond color.
- Test collapse, focus, overflow, and empty states.

## References

- [Bootstrap components](https://getbootstrap.com/docs/5.3/components/)
