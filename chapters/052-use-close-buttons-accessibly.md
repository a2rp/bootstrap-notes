# Chapter 052: Use Close Buttons Accessibly

## What you will learn

You will use Bootstrap's close button for dismissible components, name icon-only controls, connect them to the correct component, and check focus and contrast.

## 1. Why a close button needs a name

Bootstrap's close button is visually represented by an icon, often an X. The icon alone does not explain the control's purpose to assistive technology. Add a concise accessible name such as “Close alert” or “Close menu”. The name should describe what will be closed when multiple dismissible regions exist.

## 2. Use the close button class

```html
<button type="button" class="btn-close" aria-label="Close notification"></button>
```

The native button provides keyboard interaction. `type="button"` prevents accidental form submission if the control appears inside a form. The `aria-label` names the icon-only button.

## 3. Dismiss a Bootstrap alert

```html
<div class="alert alert-info alert-dismissible fade show" role="alert">
  Your draft was saved.
  <button type="button" class="btn-close" data-bs-dismiss="alert"
    aria-label="Dismiss saved message"></button>
</div>
```

The `data-bs-dismiss` value must match the component being dismissed. The alert plugin requires Bootstrap JavaScript. Do not write a custom click handler unless the application needs additional behavior.

## 4. Close a modal or offcanvas

Use the matching dismissal value for the component:

```html
<button type="button" class="btn-close" data-bs-dismiss="modal"
  aria-label="Close settings dialog"></button>
```

```html
<button type="button" class="btn-close" data-bs-dismiss="offcanvas"
  aria-label="Close navigation panel"></button>
```

If the value names the wrong component, the button may not dismiss the intended region. Test the behavior with the Bootstrap JavaScript version used in the project.

## 5. Use a close icon on a dark background

Bootstrap provides a light close-button treatment for dark surfaces in supported versions. Check the installed version and the actual contrast. A close icon should remain visible against its background and show a clear focus indicator.

```html
<div class="bg-dark p-3">
  <button type="button" class="btn-close btn-close-white"
    aria-label="Close dark panel"></button>
</div>
```

If your theme changes dynamically, test the close control in every theme. Do not assume the white variant will be visible on a light surface.

## 6. Hide or disable close controls carefully

Do not remove the only way to close a dialog or panel. If a close button must be disabled temporarily, explain the reason and provide another clear exit when possible. A hidden close control can trap users, especially when keyboard dismissal is also unavailable.

## 7. Focus and dismissal behavior

- Use a real `<button>` element.
- Give icon-only controls an accessible name.
- Make the name specific when several regions can close.
- Keep the control visible and reachable by keyboard.
- Confirm dismissal removes or hides the intended component.
- Ensure focus remains in a sensible location after dismissal.
- Do not dismiss content before a user has had a fair chance to read it.

## 8. Common mistakes

### Missing accessible name

An icon-only button needs `aria-label` or visually hidden text.

### Wrong dismissal target

Use `alert`, `modal`, or `offcanvas` according to the component.

### Button submits a form

Set `type="button"` unless submitting is the intended behavior.

### Close icon has poor contrast

Choose a variant that contrasts with its surface and inspect keyboard focus.

### No remaining exit

Do not disable every dismissal method without a clear, accessible alternative.

## 9. Exercises with solutions

### Exercise 1: Name an alert close button

What accessible name could an icon-only control use to dismiss a saved notice?

**Solution:** `aria-label="Dismiss saved message"`.

### Exercise 2: Choose dismissal value

What `data-bs-dismiss` value closes an alert?

**Solution:** `data-bs-dismiss="alert"`.

### Exercise 3: Prevent form submission

What should the close button's `type` be inside a form?

**Solution:** `type="button"`.

### Exercise 4: Improve a generic label

Why could “Close” be unclear when a page has two panels?

**Solution:** It does not identify which panel will close. Use a specific name such as “Close filters panel”.

### Exercise 5: Check contrast

Which close-button treatment should you use on a dark surface?

**Solution:** A light treatment such as `btn-close-white` when supported, then verify contrast and focus in the actual theme.

## 10. Solved coding challenge: dismissible success notice

### Challenge

Create a success alert with a clear message and an icon-only dismiss button that has an accessible name and cannot submit a surrounding form.

### Solution

```html
<div class="alert alert-success alert-dismissible fade show" role="alert">
  Your profile changes were saved.
  <button type="button" class="btn-close" data-bs-dismiss="alert"
    aria-label="Dismiss profile saved message"></button>
</div>
```

The alert role identifies the message, the close control uses the alert dismissal plugin, and its accessible name identifies the message it removes.

### Verification checklist

- Load the Bootstrap JavaScript bundle.
- Activate the close button by mouse and keyboard.
- Confirm only the intended alert is dismissed.
- Confirm the button name is specific enough in context.
- Check focus and contrast in the page's theme.

## Chapter checkpoint

You are ready to continue when you can add a named close control and connect it to the correct Bootstrap component.

## Quick recap

- A close button is an icon-only native button.
- Give it an accessible, context-specific name.
- Match the dismissal value to the alert, modal, or offcanvas.
- Use `type="button"` to avoid unintended form submission.
- Check contrast, focus, and that a clear exit remains available.

## References

- [Bootstrap close button](https://getbootstrap.com/docs/5.3/components/close-button/)
