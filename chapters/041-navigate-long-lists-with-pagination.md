# Chapter 041: Navigate Long Lists with Pagination

## What you will learn

You will build Bootstrap pagination controls, show the current page, label navigation, and handle first, previous, next, and unavailable page states clearly.

## 1. Why paginate a list?

Pagination divides a long collection into smaller pages. It can make a result list easier to scan and reduce the amount of content displayed at once. Pagination is most useful when users need to know their position or move through a predictable sequence. For some lists, a search filter or “load more” interaction may be a better fit.

## 2. Create basic pagination

```html
<nav aria-label="Course pages">
  <ul class="pagination">
    <li class="page-item"><a class="page-link" href="?page=1">1</a></li>
    <li class="page-item active" aria-current="page">
      <span class="page-link">2</span>
    </li>
    <li class="page-item"><a class="page-link" href="?page=3">3</a></li>
  </ul>
</nav>
```

The navigation landmark has an accessible name. The current page is represented without a link and is identified with `aria-current="page"`.

## 3. Add previous and next controls

```html
<nav aria-label="Search result pages">
  <ul class="pagination">
    <li class="page-item">
      <a class="page-link" href="?page=1" aria-label="Previous page">Previous</a>
    </li>
    <li class="page-item"><a class="page-link" href="?page=1">1</a></li>
    <li class="page-item active" aria-current="page"><span class="page-link">2</span></li>
    <li class="page-item"><a class="page-link" href="?page=3">3</a></li>
    <li class="page-item">
      <a class="page-link" href="?page=3" aria-label="Next page">Next</a>
    </li>
  </ul>
</nav>
```

In a real application, generate the page destinations from the current page and total page count. Do not hardcode the same destination for every link.

## 4. Show unavailable controls

On the first page there is no previous page. On the last page there is no next page. Use a disabled state that cannot be activated. For an unavailable control, plain text in a span is often clearer than an anchor without a real destination.

```html
<li class="page-item disabled" aria-disabled="true">
  <span class="page-link">Previous</span>
</li>
```

When using a disabled anchor, ensure it cannot be activated by keyboard or pointer and communicates the disabled state. Do not rely on visual styling alone.

## 5. Add alignment and sizing

Use pagination sizing classes for a smaller or larger control when that improves fit and legibility. Alignment utilities can center or end-align the list:

```html
<ul class="pagination pagination-lg justify-content-center">
  <!-- page items -->
</ul>
```

At small widths, many page numbers can overflow. Show a compact range around the current page, or use clear Previous and Next controls with a current-page summary.

## 6. Make page context clear

Pagination should tell people what is being paged and where they are. A summary such as “Page 2 of 8” can help. If the page data changes after a filter, update the page count and keep the current page valid.

```html
<p id="results-summary">Page 2 of 8, showing results 21 through 40</p>
<nav aria-label="Search result pages">
  <!-- pagination list -->
</nav>
```

Avoid presenting dozens of page links. Use an ellipsis only as a visual summary, not as a fake interactive page. Make sure people can reach pages before and after the gap through valid controls.

## 7. Accessibility and responsive behavior

- Give the pagination navigation a purpose-specific accessible name.
- Mark the current page with `aria-current="page"`.
- Give arrow-only controls accessible names such as “Next page”.
- Ensure unavailable controls are actually disabled.
- Keep focus indicators visible and the touch target usable.
- Test at narrow viewport widths and with zoom.
- Provide a nearby page summary for context.

## 8. Common mistakes

### Every number links to the same page

Build each destination from the actual page number.

### Current page is still a normal link

Use a current-page state and expose it with `aria-current`.

### Unlabeled arrow controls

Provide an accessible name for Previous and Next, even if only an icon is visible.

### Too many page numbers

Use a compact range and an informative summary instead of overflowing the layout.

### Fake ellipsis link

An ellipsis represents omitted pages. It should not appear to be an active destination unless it actually performs a defined action.

## 9. Exercises with solutions

### Exercise 1: Mark current page

What attribute identifies page 4 as the current page?

**Solution:** Put `aria-current="page"` on the current page item. It may be a non-link span.

### Exercise 2: Label a chevron

What accessible name could an icon-only right arrow use?

**Solution:** `aria-label="Next page"`.

### Exercise 3: First-page state

What should happen to Previous when the visitor is already on page 1?

**Solution:** It should be unavailable and not activatable. Show a disabled state rather than a fake link.

### Exercise 4: Determine result range

If each page contains 10 results, what results appear on page 3?

**Solution:** Results 21 through 30, assuming numbering begins at 1.

### Exercise 5: Handle narrow screens

What can you change if 20 page-number controls overflow on mobile?

**Solution:** Show fewer page numbers around the current page, provide Previous and Next controls, and show a “Page x of y” summary.

## 10. Solved coding challenge: three-page results

### Challenge

Create pagination for three result pages. The current page is page 1. Previous is disabled, while pages 2 and 3 and Next have meaningful destinations.

### Solution

```html
<p>Page 1 of 3</p>
<nav aria-label="Search result pages">
  <ul class="pagination">
    <li class="page-item disabled" aria-disabled="true">
      <span class="page-link">Previous</span>
    </li>
    <li class="page-item active" aria-current="page">
      <span class="page-link">1</span>
    </li>
    <li class="page-item"><a class="page-link" href="?page=2">2</a></li>
    <li class="page-item"><a class="page-link" href="?page=3">3</a></li>
    <li class="page-item"><a class="page-link" href="?page=2" aria-label="Next page">Next</a></li>
  </ul>
</nav>
```

The current page is not linked. Previous is not activatable on page 1. The remaining links point to the correct pages.

### Verification checklist

- The navigation has an accessible name.
- Page 1 is announced as current.
- Previous cannot be activated.
- Page links and Next lead to the correct result pages.
- The layout fits on a narrow screen.

## Chapter checkpoint

You are ready to continue when you can identify current, previous, next, and unavailable states and keep the controls meaningful on mobile.

## Quick recap

- Pagination breaks a long collection into pages.
- Use a named navigation landmark and `aria-current` for the current page.
- Link to real page destinations and disable unavailable controls.
- Keep mobile pagination compact and provide page context.

## References

- [Bootstrap pagination](https://getbootstrap.com/docs/5.3/components/pagination/)
