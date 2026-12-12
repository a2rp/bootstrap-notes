# Chapter 055: Use Tabs and Toggle Content

## What you will learn

You will decide when to use navigation links versus dynamic tabs, connect tab buttons to panels, add the required ARIA relationships, and test keyboard selection.

## 1. Navigation tabs or dynamic content tabs?

The same Bootstrap styles can make links look like tabs, but visual styling does not make them a tab interface.

- Use links when each item navigates to a different page or URL location. Treat them as navigation, even if they look like tabs.
- Use dynamic tabs when a button switches between panels on the same page without navigation.

Only the dynamic pattern should use `role="tablist"`, `role="tab"`, and `role="tabpanel"`. Keep the native navigation landmark intact when building page navigation.

## 2. Build a dynamic tab interface

```html
<div class="nav nav-tabs" id="course-tabs" role="tablist" aria-label="Course information">
  <button class="nav-link active" id="overview-tab" data-bs-toggle="tab"
    data-bs-target="#overview-panel" type="button" role="tab"
    aria-controls="overview-panel" aria-selected="true" tabindex="0">
    Overview
  </button>
  <button class="nav-link" id="schedule-tab" data-bs-toggle="tab"
    data-bs-target="#schedule-panel" type="button" role="tab"
    aria-controls="schedule-panel" aria-selected="false" tabindex="-1">
    Schedule
  </button>
</div>

<div class="tab-content" id="course-tab-content">
  <section class="tab-pane fade show active" id="overview-panel" role="tabpanel"
    aria-labelledby="overview-tab" tabindex="0">
    <h2>Overview</h2>
    <p>Learn the main goals and topics of this course.</p>
  </section>
  <section class="tab-pane fade" id="schedule-panel" role="tabpanel"
    aria-labelledby="schedule-tab" tabindex="0">
    <h2>Schedule</h2>
    <p>Review the learning schedule and milestones.</p>
  </section>
</div>
```

Each tab button names and controls one panel. Each panel points back to its tab with `aria-labelledby`. The initial active state, `aria-selected`, and `tabindex` values must agree.

## 3. Load the tabs plugin

Bootstrap JavaScript switches the active tab and panel. Data attributes can activate a tab without a custom click handler. If the buttons do not change panels, confirm the bundle is loaded and check that each `data-bs-target` points to a panel ID.

Avoid duplicate IDs. Every tab and panel relationship must be unique, especially if the page contains multiple tab interfaces.

## 4. Keyboard interaction

With the Bootstrap tab plugin initialized, keyboard users can focus the active tab and use directional keys to move among tabs. Home and End can move to the first and last tab. Tab moves from the tab controls into the active panel. Test the behavior with a keyboard and assistive technology after adding custom event handlers or changing the markup.

Do not put unrelated controls into the tab list. The tab list should contain tab controls only.

## 5. Use pills or vertical tabs

Bootstrap's pill styling can present the same dynamic panel behavior with a different visual treatment. A vertical tab list can be useful beside a larger content region. Add `aria-orientation="vertical"` when the tab list is vertical, and test directional keyboard behavior in that orientation.

If the tabs do not fit on a narrow screen, allow them to wrap or choose a different control such as a select menu. Do not hide access to panels.

## 6. Add a fade transition carefully

The `fade` class can animate panel changes. The active panel also needs `show` for the initial visible state. Motion should be brief and should respect reduced-motion preferences. Remove the transition if it makes content feel slow or difficult to track.

## 7. Accessibility checks

- Use the tab roles only for same-page dynamic panels.
- Use buttons for tab controls because they change visible content.
- Give each tab a unique ID and a matching controlled panel.
- Keep `aria-selected`, `active`, and `tabindex` in sync.
- Name the tab list without replacing a native navigation role.
- Verify keyboard movement and focus into the active panel.
- Keep labels concise so the tab list is easy to scan.

## 8. Common mistakes

### Using tab roles for page links

Page navigation should remain navigation with links. Tab roles communicate a dynamic panel interface.

### Putting `role="tablist"` on a `<nav>` landmark

Use a separate element for the tab list inside or beside navigation only when the component is truly a dynamic tab interface. Do not overwrite a native landmark's meaning.

### Mismatched panel IDs

The target, `aria-controls`, and panel ID must identify the same element.

### Initial states disagree

Only the initially visible tab should be active and selected, and its panel should be visible.

### Missing keyboard testing

Mouse clicks alone do not verify the tab pattern. Test focus, directional keys, and panel entry.

## 9. Exercises with solutions

### Exercise 1: Choose tabs or links

Three controls open separate pages but are styled with tab borders. Should they use `role="tab"`?

**Solution:** No. They are navigation links, even though their visual style resembles tabs.

### Exercise 2: Connect a panel

If a tab controls `#settings-panel`, what should its `aria-controls` value be?

**Solution:** `aria-controls="settings-panel"`.

### Exercise 3: Name the reverse relationship

How does a panel identify its controlling tab?

**Solution:** Use `aria-labelledby` with the tab button's ID.

### Exercise 4: Set initial state

Which values identify the initial active tab?

**Solution:** The tab has the `active` class, `aria-selected="true"`, and `tabindex="0"`; its matching panel has `show active`.

### Exercise 5: Check keyboard behavior

What keys should you test in a horizontal tab interface?

**Solution:** Tab to enter or leave the tab list, Left and Right arrows to move among tabs, and Home and End to select the first and last tabs.

## 10. Solved coding challenge: two-panel course tabs

### Challenge

Build two same-page tabs named Details and Requirements. The first starts selected. Connect each button to a panel and include the ARIA relationships and initial focus state.

### Solution

```html
<div class="nav nav-pills" id="requirements-tabs" role="tablist" aria-label="Course sections">
  <button class="nav-link active" id="details-tab" data-bs-toggle="pill"
    data-bs-target="#details-panel" type="button" role="tab"
    aria-controls="details-panel" aria-selected="true" tabindex="0">
    Details
  </button>
  <button class="nav-link" id="requirements-tab" data-bs-toggle="pill"
    data-bs-target="#requirements-panel" type="button" role="tab"
    aria-controls="requirements-panel" aria-selected="false" tabindex="-1">
    Requirements
  </button>
</div>

<div class="tab-content">
  <section class="tab-pane fade show active" id="details-panel" role="tabpanel"
    aria-labelledby="details-tab" tabindex="0">
    <h2>Course details</h2>
    <p>Study layout, forms, and responsive components.</p>
  </section>
  <section class="tab-pane fade" id="requirements-panel" role="tabpanel"
    aria-labelledby="requirements-tab" tabindex="0">
    <h2>Requirements</h2>
    <p>Bring basic HTML knowledge and a project to practice with.</p>
  </section>
</div>
```

The `pill` value selects the pill appearance while keeping tab behavior. The IDs and ARIA relationships match, and the Details panel starts active.

### Verification checklist

- Load the Bootstrap JavaScript bundle.
- Activate both tabs and confirm only the matching panel is visible.
- Use arrow keys to move between tabs.
- Confirm the active tab and panel state changes together.
- Check focus and content at narrow widths.

## Chapter checkpoint

You are ready to continue when you can explain why a styled navigation link is not automatically a tab and build a dynamic tab interface with matching accessible states.

## Quick recap

- Links navigate; dynamic tabs switch same-page panels.
- Reserve tab roles for actual tabbed interfaces.
- Use buttons and connect tabs and panels with IDs and ARIA attributes.
- Keep active, selected, and focus states synchronized.
- Test keyboard navigation and narrow-screen layout.

## References

- [Bootstrap navs and tabs](https://getbootstrap.com/docs/5.3/components/navs-tabs/)
