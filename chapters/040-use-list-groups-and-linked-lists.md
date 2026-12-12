# Chapter 040: Use List Groups and Linked Lists

## What you will learn

You will style related items as a list group, add active and disabled states, place badges in rows, and choose links or buttons according to what each item does.

## 1. What is a list group?

A list group presents a set of related items with consistent borders and spacing. It can show static labels, navigation links, or actions. Use semantic list markup when the items form a list, and make sure each item has a clear purpose.

## 2. Create a basic list group

```html
<ul class="list-group">
  <li class="list-group-item">HTML structure</li>
  <li class="list-group-item">Responsive layout</li>
  <li class="list-group-item">Form validation</li>
</ul>
```

The `<ul>` and `<li>` elements communicate list structure. Bootstrap classes provide the visual treatment.

## 3. Use a linked navigation list

```html
<div class="list-group">
  <a class="list-group-item list-group-item-action active"
    href="overview.html" aria-current="page">Overview</a>
  <a class="list-group-item list-group-item-action" href="lessons.html">Lessons</a>
  <a class="list-group-item list-group-item-action" href="progress.html">Progress</a>
</div>
```

Use anchors for navigation and include a real destination. `list-group-item-action` communicates that an item is interactive. Mark the current destination with `aria-current="page"` as well as suitable styling.

## 4. Use buttons for actions

```html
<div class="list-group">
  <button class="list-group-item list-group-item-action" type="button">Mark as complete</button>
  <button class="list-group-item list-group-item-action" type="button">Save for later</button>
</div>
```

Buttons are appropriate for actions on the current page. Use `type="button"` to avoid accidental form submission if the list appears inside a form. Avoid mixing buttons and links without a clear distinction.

## 5. Add badges and supporting text

```html
<a class="list-group-item list-group-item-action d-flex justify-content-between align-items-center"
  href="assignments.html">
  Assignments
  <span class="badge text-bg-primary rounded-pill">4 new</span>
</a>
```

The badge adds a count or short status. Ensure the meaning of the badge is understandable from the row. Do not rely on badge color alone to indicate urgency or state.

## 6. Choose borders and layout variants

### Flush list

```html
<ul class="list-group list-group-flush">
  <li class="list-group-item">First item</li>
  <li class="list-group-item">Second item</li>
</ul>
```

Flush groups remove some outer borders and rounded corners, which can fit inside a card or panel.

### Horizontal list

```html
<ul class="list-group list-group-horizontal">
  <li class="list-group-item">Draft</li>
  <li class="list-group-item">Review</li>
  <li class="list-group-item">Published</li>
</ul>
```

Use a horizontal layout only when the items fit. For responsive layouts, use a breakpoint variant supported by the installed Bootstrap version and test narrow screens.

## 7. Show active and disabled states

For a static list, the `active` class can identify the selected item. For an interactive current page, also use an appropriate ARIA state such as `aria-current="page"`. A disabled button should have the native `disabled` attribute:

```html
<button class="list-group-item list-group-item-action" type="button" disabled>
  Certificate not available yet
</button>
```

For a disabled anchor, there is no native `disabled` attribute. Prefer not rendering an unavailable link or use an element that is not presented as an active destination. Avoid fake disabled links that still navigate.

## 8. Accessibility and interaction

- Keep a logical focus order through interactive items.
- Use meaningful link text that works outside its visual context.
- Provide visible keyboard focus.
- Use heading text or a label to identify what the list contains.
- Do not communicate status through color alone.
- Check that horizontal groups remain usable at small widths.

## 9. Common mistakes

### Using `href="#"`

A placeholder destination can jump the page and does not describe a real action. Use a real link destination or a button.

### Button without type

Inside a form, a button defaults to submit. Set `type="button"` for an action that should not submit.

### Color-only active state

Combine visual active styling with a semantic state when appropriate.

### Horizontal overflow

Long content may not fit horizontally. Switch to a vertical list on small screens or use a simpler layout.

## 10. Exercises with solutions

### Exercise 1: Choose link or button

Should “Open lesson 4” be a link or a button?

**Solution:** Use a link because it navigates to a lesson destination.

### Exercise 2: Choose link or button for an action

Should “Mark complete” be a link or a button when it changes the current lesson state?

**Solution:** Use a button because it performs an action on the current page.

### Exercise 3: Mark the current page

What attribute should be added to the active link for the current page?

**Solution:** `aria-current="page"`.

### Exercise 4: Prevent form submission

What type should an action button inside a form use if it should not submit?

**Solution:** `type="button"`.

### Exercise 5: Fix an unavailable link

Why is a gray anchor with `href="#"` a poor disabled item?

**Solution:** It remains interactive and can change the page position. Do not present an unavailable destination as a link; use a disabled button for an unavailable action or plain text for unavailable information.

## 11. Solved coding challenge: course sections

### Challenge

Create a three-item course navigation list with Overview selected and a badge showing three new lessons. Use a real destination for every link.

### Solution

```html
<nav aria-label="Course sections">
  <div class="list-group">
    <a class="list-group-item list-group-item-action active"
      href="overview.html" aria-current="page">Overview</a>
    <a class="list-group-item list-group-item-action d-flex justify-content-between align-items-center"
      href="lessons.html">
      Lessons <span class="badge text-bg-primary rounded-pill">3 new</span>
    </a>
    <a class="list-group-item list-group-item-action" href="progress.html">Progress</a>
  </div>
</nav>
```

The list is inside a named navigation landmark. Each anchor has a destination, and the current link has a semantic current-page state. The badge text explains its count.

### Verification checklist

- Tab through every link and check visible focus.
- Activate each link and confirm its destination.
- Confirm the selected state is clear without relying only on color.
- Test the badge and long labels at narrow widths.

## Chapter checkpoint

You are ready to continue when you can choose the correct list item element for navigation or actions and apply active, disabled, and badge states appropriately.

## Quick recap

- List groups style related items consistently.
- Use anchors for navigation and buttons for actions.
- Use `aria-current` for the current page and native `disabled` for buttons.
- Badges should provide understandable text, not color alone.
- Test focus and responsive behavior.

## References

- [Bootstrap list group](https://getbootstrap.com/docs/5.3/components/list-group/)
