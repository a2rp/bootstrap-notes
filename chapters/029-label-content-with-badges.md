# Chapter 029: Label Content with Badges

## What you will learn

You will use badges for compact labels and counts, choose contextual colors, make pill-shaped badges, place a badge beside a heading or icon, and ensure its meaning remains available without color.

## 1. What is a badge?

A badge is a small label that adds a short piece of information to nearby content. Examples include:

- A status such as "New" or "Complete".
- A short category such as "Beginner".
- A notification count.
- A compact tag beside a heading.

Badges are not buttons by themselves. They are labels. If a badge is clickable, place it inside an appropriate link or button and provide a clear accessible name.

## 2. Create a basic badge

Use the `badge` class with a text or background color utility:

```html
<span class="badge text-bg-primary">New</span>
<span class="badge text-bg-success">Complete</span>
<span class="badge text-bg-warning">Review</span>
```

The badge should have concise text that communicates its role. The color reinforces the meaning but should not be the only cue.

## 3. Use contextual status labels

```html
<article class="card">
  <div class="card-body">
    <div class="d-flex align-items-center gap-2">
      <h2 class="h5 mb-0">Flexbox basics</h2>
      <span class="badge text-bg-success">Complete</span>
    </div>
    <p class="mt-2 mb-0">Arrange content along a flexible axis.</p>
  </div>
</article>
```

The text "Complete" communicates the state. The green background adds a visual cue. If the color is unavailable, the status is still understandable.

## 4. Use pill-shaped badges

Add `rounded-pill` for a pill appearance:

```html
<span class="badge rounded-pill text-bg-info">Beginner</span>
<span class="badge rounded-pill text-bg-secondary">12 lessons</span>
```

Pill badges work well for short categories or compact counts. Long sentences do not fit this pattern well.

## 5. Add a badge to a heading

```html
<h2 class="h4">
  Course outline
  <span class="badge text-bg-primary align-text-top">Updated</span>
</h2>
```

The badge is part of the heading's surrounding content. Keep the badge label short so it does not disrupt the heading's wrapping at a narrow width.

## 6. Show a notification count accessibly

A number alone may not tell the user what is being counted. Include context:

```html
<a class="btn btn-outline-primary" href="notifications.html">
  Notifications
  <span class="badge text-bg-danger">3</span>
</a>
```

The visible word "Notifications" gives the count context. If a compact icon-only control is used, provide an accessible name that includes the count:

```html
<a class="btn btn-outline-primary" href="notifications.html" aria-label="Notifications, 3 unread">
  <svg aria-hidden="true" viewBox="0 0 16 16" width="16" height="16">
    <path d="M8 1a4 4 0 0 0-4 4v3l-1 2h10l-1-2V5a4 4 0 0 0-4-4Z" fill="none" stroke="currentColor" />
  </svg>
  <span class="badge text-bg-danger" aria-hidden="true">3</span>
</a>
```

The icon and visible count are hidden from the accessible name because the link has a more complete explicit label. Keep the label synchronized with the actual count.

## 7. Use badges as category tags

```html
<div class="d-flex flex-wrap gap-2" aria-label="Lesson topics">
  <span class="badge text-bg-light">Grid</span>
  <span class="badge text-bg-light">Responsive</span>
  <span class="badge text-bg-light">Layout</span>
</div>
```

If the tags form an important list of categories, consider using list markup or another structure that communicates their relationship. A generic `div` with a label does not necessarily expose list semantics.

Semantic list example:

```html
<ul class="list-inline" aria-label="Lesson topics">
  <li class="list-inline-item"><span class="badge text-bg-light">Grid</span></li>
  <li class="list-inline-item"><span class="badge text-bg-light">Responsive</span></li>
  <li class="list-inline-item"><span class="badge text-bg-light">Layout</span></li>
</ul>
```

## 8. Do not make a badge interactive by appearance alone

A pointer cursor or bright color does not turn a label into a control. If clicking a category filters the page, use a button:

```html
<button class="btn btn-sm btn-outline-secondary" type="button" aria-pressed="false">
  <span class="badge text-bg-light">Grid</span>
</button>
```

The application must implement the filtering behavior and update `aria-pressed` if the button represents a toggle. Alternatively, use a link if the category navigates to a page.

## 9. Avoid using badges for long text

Badges are compact. If the label wraps into a sentence, use ordinary text, a callout, or a card. Long badge labels can become hard to scan and awkward to fit into headings.

Keep labels short and consistent:

```html
<span class="badge text-bg-warning">Needs review</span>
```

If the full explanation matters, put it in nearby text or a detail view.

## 10. Common badge mistakes

### Color without text

A green dot or red badge without a label may not communicate the state. Add concise text or an accessible name.

### A count with no subject

The number `3` alone does not tell users whether it means messages, errors, or tasks. Include a nearby label or accessible name.

### A badge that looks clickable but is not

Do not use interactive styling unless the element performs an action.

### An interactive badge built from a span

Use a button or anchor when interaction is required.

### A long badge phrase

Use a message or callout for longer explanations.

## 11. Exercises with solutions

### Exercise 1: Add a status label

Create a short badge that clearly indicates a lesson is new.

**Solution:**

```html
<span class="badge text-bg-primary">New</span>
```

### Exercise 2: Make a pill

Which class changes a badge to a pill-shaped appearance?

**Solution:** Add `rounded-pill`.

### Exercise 3: Give a count context

Why is a badge that contains only `4` potentially unclear?

**Solution:** It does not explain what is being counted. Add a visible label such as "Messages" or an accessible name such as "4 unread messages."

### Exercise 4: Choose an element for a filter

A category label filters the current list when activated. Should it remain a `span`?

**Solution:** No. Use a button for an action on the current page, or a link if it navigates to a filtered page. Implement and expose its state where appropriate.

### Exercise 5: Avoid color-only status

What should accompany a green success badge?

**Solution:** A concise text label such as "Complete" or "Saved" so the meaning is available without perceiving the color.

## 12. Solved coding challenge: lesson metadata

### Challenge

Create a lesson card with a heading, a category badge, a status badge, and a notification count link. Ensure each badge communicates its meaning through text and the count link has a meaningful accessible name.

### Solution

```html
<article class="card">
  <div class="card-body">
    <div class="d-flex flex-wrap align-items-center gap-2 mb-2">
      <h2 class="h5 mb-0">Build a responsive grid</h2>
      <span class="badge rounded-pill text-bg-light">Layout</span>
      <span class="badge text-bg-success">Complete</span>
    </div>
    <p class="card-text">Practice containers, rows, and columns.</p>
    <a class="btn btn-outline-primary" href="lesson.html" aria-label="Open responsive grid lesson, 2 new notes">
      Open lesson
      <span class="badge text-bg-primary" aria-hidden="true">2</span>
    </a>
  </div>
</article>
```

The category and status badges include words. The count link has a label that identifies both the destination and the number's meaning. The visible count is hidden from the accessible name to avoid announcing the number twice.

### How to verify it

- Confirm the badges remain readable when they wrap.
- Confirm the count link announces its purpose and count.
- Check the color contrast for every badge variant.
- Confirm no badge looks interactive unless it is inside an actual control.

## Chapter checkpoint

You are ready for Chapter 030 if you can use a badge for concise metadata, explain a count to assistive technology, and choose a button or link when the badge becomes interactive.

## Quick recap

- Badges are compact labels, not controls by themselves.
- Use short text and a contextual color to indicate status or category.
- Add context to notification counts.
- Use a link for navigation and a button for an action.
- Keep badge labels concise and check contrast.
- Avoid making color the only way to understand status.

## References

- [Bootstrap badges](https://getbootstrap.com/docs/5.3/components/badge/)
