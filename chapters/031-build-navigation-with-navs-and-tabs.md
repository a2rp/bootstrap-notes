# Chapter 031: Build Navigation with Navs and Tabs

## What you will learn

You will style navigation lists with Bootstrap nav classes, distinguish page navigation from in-page tabs, mark the current destination, and use the tab plugin with appropriate roles and state.

## 1. Navigation links and tabs are different

Page navigation takes the user to another location. Use a navigation landmark with ordinary anchors:

```html
<nav aria-label="Course sections">
  <a href="overview.html">Overview</a>
  <a href="lessons.html">Lessons</a>
  <a href="resources.html">Resources</a>
</nav>
```

Tabs switch between related panels within the same page. They behave like a composite widget and need specific keyboard and state behavior. Do not use tab semantics just because links are displayed in a horizontal row.

## 2. Style a navigation list

Bootstrap nav classes can style a list of links:

```html
<nav aria-label="Course sections">
  <ul class="nav">
    <li class="nav-item"><a class="nav-link active" href="overview.html" aria-current="page">Overview</a></li>
    <li class="nav-item"><a class="nav-link" href="lessons.html">Lessons</a></li>
    <li class="nav-item"><a class="nav-link" href="resources.html">Resources</a></li>
  </ul>
</nav>
```

The `nav` class styles the list layout. `nav-item` marks each list item, and `nav-link` styles the anchor. `aria-current="page"` identifies the current destination for assistive technology.

## 3. Choose a nav appearance

Bootstrap provides several nav styles:

```html
<ul class="nav nav-tabs">...</ul>
<ul class="nav nav-pills">...</ul>
<ul class="nav nav-underline">...</ul>
```

These classes change appearance. They do not automatically change the meaning of the links or create tab switching behavior. A pill-styled list of links can still be ordinary navigation.

## 4. Align and fill navigation items

Utility classes can position nav items:

```html
<ul class="nav justify-content-center">...</ul>
<ul class="nav justify-content-end">...</ul>
<ul class="nav nav-fill">...</ul>
<ul class="nav nav-justified">...</ul>
```

`nav-fill` distributes available width according to the link content, while `nav-justified` aims to give each item equal width. Exact behavior depends on the framework version. Check that long labels wrap or fit comfortably.

Responsive alignment example:

```html
<ul class="nav justify-content-center justify-content-md-start">
  <li class="nav-item"><a class="nav-link" href="overview.html">Overview</a></li>
  <li class="nav-item"><a class="nav-link" href="lessons.html">Lessons</a></li>
</ul>
```

The items are centered in the base layout and start-aligned from `md` upward.

## 5. Mark the current page

For site navigation, use `aria-current="page"` on the link to the current page:

```html
<a class="nav-link active" href="lessons.html" aria-current="page">Lessons</a>
```

The `active` class provides visual styling. `aria-current` communicates the current destination. The class alone is not a substitute for semantic state.

Do not mark several unrelated links as the current page unless they all represent the current location in a meaningful way.

## 6. Create a tab interface

Tabs display one panel at a time. A complete tab interface connects each tab control to a panel:

```html
<ul class="nav nav-tabs" id="lesson-tabs" role="tablist">
  <li class="nav-item" role="presentation">
    <button class="nav-link active" id="overview-tab" data-bs-toggle="tab"
      data-bs-target="#overview-panel" type="button" role="tab"
      aria-controls="overview-panel" aria-selected="true">
      Overview
    </button>
  </li>
  <li class="nav-item" role="presentation">
    <button class="nav-link" id="practice-tab" data-bs-toggle="tab"
      data-bs-target="#practice-panel" type="button" role="tab"
      aria-controls="practice-panel" aria-selected="false" tabindex="-1">
      Practice
    </button>
  </li>
</ul>

<div class="tab-content">
  <section class="tab-pane fade show active" id="overview-panel"
    role="tabpanel" aria-labelledby="overview-tab" tabindex="0">
    <h2>Overview</h2>
    <p>Read the lesson summary and learning goals.</p>
  </section>
  <section class="tab-pane fade" id="practice-panel"
    role="tabpanel" aria-labelledby="practice-tab" tabindex="0">
    <h2>Practice</h2>
    <p>Try the exercises and compare your solutions.</p>
  </section>
</div>
```

The tab buttons use Bootstrap's tab data attributes. The JavaScript plugin controls which panel is visible and updates tab state. The IDs connect tabs to panels. The initial active state must be consistent between the active tab and its panel.

## 7. Load JavaScript for tab behavior

Tab styling alone does not switch panels. The Bootstrap JavaScript plugin must be loaded. If the CSS works but the panel does not change, check the JavaScript bundle, version compatibility, and target IDs.

Do not add both Bootstrap's tab plugin and custom click handlers that independently change the same panel state. Choose one behavior owner.

## 8. Use keyboard behavior correctly

Tabs are not just buttons with panels. A complete tab pattern must support keyboard users. Bootstrap's plugin manages standard tab interaction when correctly initialized. Verify:

- Tab moves into the tab list.
- Arrow keys move between tabs as expected by the implementation.
- The selected tab is announced.
- The active panel is reachable.
- Focus remains visible.
- Hidden panels are not exposed as if visible.

If the project's implementation does not provide expected keyboard behavior, fix the widget rather than adding tab roles to ordinary navigation.

## 9. Use links for navigation, buttons for tabs

Navigation links have real destinations:

```html
<a class="nav-link" href="resources.html">Resources</a>
```

Tab controls change the visible panel without navigating to another page, so buttons are appropriate:

```html
<button class="nav-link" type="button" role="tab">Practice</button>
```

Do not use `href="#"` to make a link behave like a tab. Use the correct element for the behavior.

## 10. When not to use tabs

Tabs work well for a small number of closely related panels that users may switch between. Avoid them when:

- The content should all be read in sequence.
- There are too many panels to scan.
- Users need to compare all panel content at once.
- The panels are actually separate destinations.
- The hidden content is essential and users may not realize it exists.

Use headings and sections for content that should appear in the reading flow. Use navigation links for separate pages.

## 11. Common nav and tab mistakes

### Calling every horizontal nav a tab widget

Visual appearance does not determine semantics. Page links remain navigation.

### Missing the current page state

Use both visual active styling and `aria-current="page"` for current page links.

### Missing tab-panel connections

Tab IDs, `aria-controls`, and panel `aria-labelledby` must refer to each other correctly.

### Forgetting the JavaScript plugin

The tab markup and CSS do not switch panel content without behavior.

### Creating duplicate IDs

Every tab and panel identifier must be unique within the page.

### Using tabs for unrelated page destinations

Use ordinary navigation links for separate pages.

## 12. Exercises with solutions

### Exercise 1: Pick the element

A control navigates from the overview page to the resources page. Should it be a link or a tab button?

**Solution:** Use an anchor link with a real `href` because it navigates.

### Exercise 2: Mark the current page

Which attribute communicates that a navigation link points to the current page?

**Solution:** `aria-current="page"`, usually paired with an active visual class.

### Exercise 3: Switch a panel

Which element is appropriate for changing the visible panel without navigating away?

**Solution:** Use a button with tab behavior, correct roles, and a connection to its panel.

### Exercise 4: Find a missing tab relationship

What should the panel's `aria-labelledby` refer to?

**Solution:** It should reference the `id` of the tab button that controls that panel.

### Exercise 5: Diagnose a tab that does not switch

Name two likely checks when a styled tab click does not change panels.

**Solution:** Check that the Bootstrap JavaScript tab plugin is loaded and that the tab's target ID exactly matches the panel ID. Also check version compatibility and console errors.

## 13. Solved coding challenge: accessible lesson tabs

### Challenge

Create a two-tab lesson interface with Summary and Exercises panels. Use buttons, connect every tab to its panel, set a consistent initial active state, and include meaningful panel headings.

### Solution

```html
<div class="lesson-tabs">
  <ul class="nav nav-tabs" id="lesson-content-tabs" role="tablist">
    <li class="nav-item" role="presentation">
      <button class="nav-link active" id="summary-tab" data-bs-toggle="tab"
        data-bs-target="#summary-panel" type="button" role="tab"
        aria-controls="summary-panel" aria-selected="true">
        Summary
      </button>
    </li>
    <li class="nav-item" role="presentation">
      <button class="nav-link" id="exercises-tab" data-bs-toggle="tab"
        data-bs-target="#exercises-panel" type="button" role="tab"
        aria-controls="exercises-panel" aria-selected="false" tabindex="-1">
        Exercises
      </button>
    </li>
  </ul>

  <div class="tab-content border border-top-0 p-3">
    <section class="tab-pane fade show active" id="summary-panel"
      role="tabpanel" aria-labelledby="summary-tab" tabindex="0">
      <h2 class="h4">Lesson summary</h2>
      <p>Review the key ideas before beginning the practice.</p>
    </section>
    <section class="tab-pane fade" id="exercises-panel"
      role="tabpanel" aria-labelledby="exercises-tab" tabindex="0">
      <h2 class="h4">Practice exercises</h2>
      <p>Work through the questions and check each solution afterward.</p>
    </section>
  </div>
</div>
```

The Summary tab and panel start active. Each tab's `aria-controls` points to its panel. Each panel's `aria-labelledby` points back to its tab. The buttons change content in place, so they use button elements. The Bootstrap JavaScript plugin is required for switching.

### How to verify it

- Activate each tab and confirm the corresponding panel appears.
- Confirm the selected tab state updates.
- Use a keyboard to move between tabs and reach the panel content.
- Confirm each ID is unique and every relationship points to the correct element.
- If the content should remain in one continuous reading sequence, replace tabs with headings and sections.

## Chapter checkpoint

You are ready for Chapter 032 if you can distinguish navigation from tabs, mark a current page, and connect tab controls to panels with accessible state.

## Quick recap

- Use nav classes to style navigation lists, but keep the correct HTML behavior.
- Use anchors for page navigation and buttons for in-page tab controls.
- Mark the current page with `aria-current="page"`.
- A tab widget needs JavaScript, accessible relationships, and keyboard behavior.
- Use tabs for a few closely related panels, not for all content or separate pages.
- Verify active state, target IDs, panel labels, and focus behavior.

## References

- [Bootstrap navs and tabs](https://getbootstrap.com/docs/5.3/components/navs-tabs/)
