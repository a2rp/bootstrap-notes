# Chapter 073: Review Concepts with Questions and Answers

## Layout and responsive design

### 1. What does a Bootstrap container do?

**Answer:** It provides a responsive content width and horizontal centering. Use a fluid container when content should span the available width at all viewport sizes.

### 2. What is the role of a row in the grid?

**Answer:** A row groups columns and manages the grid's gutters. Columns should normally be placed inside rows.

### 3. What does `col-12 col-md-6` mean?

**Answer:** The column spans all 12 grid columns by default and half the row from the medium breakpoint.

### 4. How can columns receive consistent spacing?

**Answer:** Add a gutter utility such as `g-3` to the row.

### 5. When should a page use a horizontal scrollbar?

**Answer:** Use one for content that cannot fit without losing meaning, such as a wide data table. Keep scrolling inside a focused responsive wrapper instead of overflowing the whole page.

## Utilities and styling

### 6. What does a utility class provide?

**Answer:** A small, focused style such as spacing, display, color, sizing, or alignment.

### 7. Why should custom CSS load after Bootstrap?

**Answer:** Later custom rules can intentionally override Bootstrap when selector specificity is equal. Always inspect the cascade if the rule still does not apply.

### 8. What is CSS specificity?

**Answer:** A way the cascade compares selectors to determine which declaration wins when rules conflict. Source order and importance also affect the result.

### 9. How do logical spacing utilities help RTL layouts?

**Answer:** Start and end utilities adapt to writing direction, while physical left and right values do not.

### 10. What is the difference between a CSS class and a component?

**Answer:** A class applies a style or behavior hook. A component is a structured UI pattern that may combine markup, classes, and JavaScript.

## Components and behavior

### 11. What makes a dropdown open?

**Answer:** The Bootstrap dropdown JavaScript plugin. Its trigger needs the correct data attribute and menu markup.

### 12. How does a collapse button find its panel?

**Answer:** Its `data-bs-target` selector points to the panel's unique ID. The control and panel should also have suitable ARIA relationships.

### 13. What is the difference between a modal and an offcanvas panel?

**Answer:** A modal focuses attention on a dialog over the page. An offcanvas panel slides in from an edge and is commonly used for secondary navigation or controls.

### 14. What is the difference between a toast and an alert?

**Answer:** A toast is a compact temporary message that overlays the page. An alert is in the document flow and is suitable for feedback that should remain visible.

### 15. Do tooltips initialize automatically in every setup?

**Answer:** Tooltips are opt-in in Bootstrap 5 and generally need explicit initialization after the JavaScript bundle and trigger elements exist.

### 16. What is the difference between a transition-start and transition-complete event?

**Answer:** A start event runs as an action begins. A completed event runs after the transition finishes. Use the timing that matches the code's purpose.

## Forms and data

### 17. What is the purpose of a label's `for` attribute?

**Answer:** It connects the label to a control whose `id` matches the value.

### 18. When should you use checkboxes rather than radio buttons?

**Answer:** Use checkboxes when several options may be selected. Use radio buttons when the user must choose one option from a group.

### 19. Why use `novalidate` with Bootstrap validation?

**Answer:** It prevents the browser's default popup UI so the page can present Bootstrap feedback, while constraints can still be evaluated with `checkValidity()`.

### 20. Does client-side validation make server validation unnecessary?

**Answer:** No. Client checks can be bypassed. The server must validate data before accepting or processing it.

### 21. Why should an input have a `name` attribute?

**Answer:** It provides the key under which the field's value is submitted.

## Accessibility and media

### 22. When should an image use empty alternative text?

**Answer:** When the image is decorative and adds no information beyond nearby content.

### 23. Why does an icon-only button need a name?

**Answer:** The icon shape alone does not communicate the action to assistive technology. Add visible or programmatic text such as “Copy code”.

### 24. What is the purpose of `aria-current="page"`?

**Answer:** It identifies the link or item representing the current page.

### 25. What should a progress bar include?

**Answer:** An accessible name, a current value and range when progress is determinate, and visible status that agrees with the numeric value.

### 26. Why should important instructions not appear only in a tooltip?

**Answer:** Users may not discover the tooltip, especially on touch devices. Keep essential information visible in the page.

### 27. What should a video provide besides a responsive frame?

**Answer:** User controls, captions for spoken content, and a transcript or equivalent alternative when appropriate.

## Troubleshooting and project practice

### 28. A modal looks styled but does not open. What should you check?

**Answer:** Check that Bootstrap JavaScript loaded, the CSS and JavaScript versions match, the trigger target matches a unique modal ID, and there are no console errors.

### 29. Why is `overflow: hidden` a poor first fix for horizontal scroll?

**Answer:** It can clip content and focus indicators without correcting the oversized child that caused the overflow.

### 30. What should a responsive test plan include?

**Answer:** Narrow, medium, wide, and breakpoint-adjacent widths; realistic long content; keyboard and touch interaction; zoom; and the page's important states.

## Solved review challenge: audit a page

### Challenge

Review a page containing a navbar, a registration form, a progress bar, and a dismissible toast. List the minimum checks before release.

### Solution

1. Confirm the navbar collapses at the intended breakpoint and the toggler has a label and matching target.
2. Confirm links point to real destinations and current navigation is marked.
3. Confirm every form control has an associated label, unique ID, and useful error text.
4. Confirm the form validates again on the server.
5. Confirm progress width, text, and ARIA range describe the same value.
6. Confirm the toast is announced at an appropriate priority, can be dismissed, and does not hide required information.
7. Test keyboard focus, visible focus indicators, contrast, and motion preferences.
8. Test narrow and wide viewports, realistic content, console output, and failed asset requests.

The audit checks semantics, behavior, responsive layout, and actual validation rather than appearance alone.

## Final self-check

You are ready to move to the study plan when you can explain each answer in your own words and modify the examples to fit a new page.

## Quick recap

- Responsive layout combines containers, rows, columns, and breakpoints.
- Bootstrap components often combine markup, CSS, JavaScript, and state.
- Forms need labels, useful feedback, and server-side validation.
- Accessibility requires meaningful semantics, names, focus, and state.
- Troubleshoot with browser evidence and test complete tasks.

## References

- [Bootstrap documentation](https://getbootstrap.com/docs/5.3/)
