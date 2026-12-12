# Chapter 037: Create Offcanvas Panels

## What you will learn

You will build a Bootstrap offcanvas panel, open it from a trigger, select its placement, and provide clear labeling, dismissal, and responsive behavior.

## 1. What is offcanvas?

An offcanvas is a panel that slides into view from an edge of the screen. It can hold secondary navigation, filters, or a compact set of controls. Like a modal, it draws attention and may make the rest of the page inactive while open. Keep its purpose clear and its contents focused.

## 2. Build a basic panel

```html
<button class="btn btn-primary" type="button" data-bs-toggle="offcanvas"
  data-bs-target="#course-menu" aria-controls="course-menu">
  Open course menu
</button>

<div class="offcanvas offcanvas-start" tabindex="-1" id="course-menu"
  aria-labelledby="course-menu-title">
  <div class="offcanvas-header">
    <h2 class="offcanvas-title" id="course-menu-title">Course menu</h2>
    <button type="button" class="btn-close" data-bs-dismiss="offcanvas"
      aria-label="Close course menu"></button>
  </div>
  <div class="offcanvas-body">
    <nav aria-label="Course sections">
      <a class="nav-link" href="overview.html">Overview</a>
      <a class="nav-link" href="lessons.html">Lessons</a>
      <a class="nav-link" href="progress.html">Progress</a>
    </nav>
  </div>
</div>
```

The target matches the panel ID. `aria-controls` identifies the controlled panel. The panel title labels the offcanvas through `aria-labelledby`. The close button has an accessible name.

## 3. Choose the panel edge

Placement classes select which edge the panel enters from. For example, `offcanvas-start` enters from the start side and `offcanvas-end` enters from the end side. Top and bottom placements are also available in Bootstrap releases that support them. Logical start and end placement adapt better to writing direction than a hardcoded left or right assumption.

Choose the placement that keeps content reachable and does not obscure a critical part of the interface. Test with both narrow and wide screens.

## 4. Load JavaScript behavior

The offcanvas component requires Bootstrap JavaScript. If the panel does not open, confirm the bundle is present, the trigger uses `data-bs-toggle="offcanvas"`, and the target matches a unique ID. Check the console for script errors.

The plugin manages showing and hiding the panel and its backdrop. Use the matching Bootstrap CSS and JavaScript versions together.

## 5. Backdrop, scroll, and keyboard behavior

Backdrop and body-scroll behavior can be configured. Keep the default interaction understandable unless the task requires a change. A panel should have a reliable close control. Test Escape behavior and focus movement for the Bootstrap version in use.

If you disable the backdrop or allow background scrolling, check that users can still understand which area is active and that the panel does not cover controls they need. Avoid creating a panel that traps a user without an obvious exit.

## 6. Use offcanvas for navigation or filters

Navigation panels should contain links with meaningful destinations. Filter panels should use labeled controls and a clear apply or reset action. Do not mix unrelated menus, long documents, and form workflows in one drawer.

```html
<div class="offcanvas offcanvas-end" tabindex="-1" id="filter-panel"
  aria-labelledby="filter-title">
  <div class="offcanvas-header">
    <h2 class="offcanvas-title" id="filter-title">Filter lessons</h2>
    <button class="btn-close" type="button" data-bs-dismiss="offcanvas" aria-label="Close filters"></button>
  </div>
  <div class="offcanvas-body">
    <div class="form-check">
      <input class="form-check-input" type="checkbox" id="beginner-filter">
      <label class="form-check-label" for="beginner-filter">Beginner level</label>
    </div>
    <button class="btn btn-primary mt-3" type="button">Apply filters</button>
  </div>
</div>
```

## 7. Accessibility and responsive checks

- Give the panel a clear title or accessible name.
- Give the opener and closer descriptive visible or accessible names.
- Ensure focus can enter and leave the panel predictably.
- Keep all controls keyboard-operable with visible focus.
- Use labels for form fields.
- Check that the panel fits without clipping at small widths and high zoom.
- Test with touch and keyboard input.

## 8. Common mistakes

### Wrong trigger type

Use `data-bs-toggle="offcanvas"` for this component, not the modal or collapse value.

### Target does not match

The trigger selector must point to the offcanvas element's unique ID.

### Missing title relationship

Connect `aria-labelledby` to a real, unique title ID.

### Panel has no exit

Provide a visible close button or another clear dismissal action.

### Drawer contains too much

Use the panel for concise secondary controls. Move long or primary workflows to a page.

## 9. Exercises with solutions

### Exercise 1: Connect a trigger

The offcanvas has `id="settings-drawer"`. What should its opener target?

**Solution:** `data-bs-target="#settings-drawer"`.

### Exercise 2: Label the panel

The title uses `id="drawer-title"`. What attribute connects it to the offcanvas?

**Solution:** Put `aria-labelledby="drawer-title"` on the offcanvas element.

### Exercise 3: Select the end placement

Which class requests a panel entering from the end side?

**Solution:** `offcanvas-end`.

### Exercise 4: Choose a semantic element

Should a link to the Progress page be a button or anchor inside the panel?

**Solution:** Use an anchor with an `href`, because it navigates.

### Exercise 5: Diagnose an inactive opener

Name two checks if the panel does not open.

**Solution:** Check that the JavaScript bundle is loaded and that the trigger target matches the offcanvas ID. Also verify the toggle value and console output.

## 10. Solved coding challenge: mobile lesson drawer

### Challenge

Create a button that opens a start-side lesson menu. The panel must have a title, a close button, and links to Overview and Lessons.

### Solution

```html
<button class="btn btn-outline-primary" type="button"
  data-bs-toggle="offcanvas" data-bs-target="#lesson-drawer"
  aria-controls="lesson-drawer">
  Browse lessons
</button>

<div class="offcanvas offcanvas-start" tabindex="-1" id="lesson-drawer"
  aria-labelledby="lesson-drawer-title">
  <div class="offcanvas-header">
    <h2 class="offcanvas-title" id="lesson-drawer-title">Lessons</h2>
    <button class="btn-close" type="button" data-bs-dismiss="offcanvas"
      aria-label="Close lesson menu"></button>
  </div>
  <div class="offcanvas-body">
    <nav aria-label="Lesson navigation">
      <a class="nav-link" href="overview.html">Overview</a>
      <a class="nav-link" href="lessons.html">Lessons</a>
    </nav>
  </div>
</div>
```

### Verification checklist

- The JavaScript bundle is loaded.
- The button opens the correct start-side panel.
- The title provides the panel's accessible name.
- The close control dismisses the panel.
- Links and controls are usable at narrow widths and with a keyboard.

## Chapter checkpoint

You are ready to continue when you can explain what belongs in an offcanvas, connect it to a trigger, and verify its label and dismissal behavior.

## Quick recap

- Offcanvas presents secondary content in a sliding panel.
- Use a unique ID and matching trigger target.
- Choose a start or end placement that fits the interface.
- Give the panel a name and provide a clear close control.
- Test keyboard access, focus, and small viewport behavior.

## References

- [Bootstrap offcanvas](https://getbootstrap.com/docs/5.3/components/offcanvas/)
