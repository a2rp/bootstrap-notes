# Chapter 059: Apply Accessibility and Keyboard Support

## What you will learn

You will use semantic HTML with Bootstrap components, support keyboard access and focus, communicate state to assistive technology, and review color, motion, and responsive behavior.

## 1. Accessibility starts with meaning

Bootstrap styles semantic HTML; it does not automatically make every page accessible. Use buttons for actions, links for navigation, headings for structure, labels for controls, and landmarks for page regions. A styled `div` does not become a button just because it has a click handler.

## 2. Make every interaction keyboard operable

Use native controls whenever possible. Buttons and links are focusable and respond to keyboard activation by default. Keep a visible focus indicator:

```html
<button class="btn btn-primary" type="button">Save changes</button>
<a class="btn btn-link" href="account.html">Open account</a>
```

Do not remove focus outlines unless you replace them with an equally visible focus style. Test the full page using only Tab, Shift+Tab, Enter, Space, Escape, and arrow keys where the component expects them.

## 3. Name controls and regions

An icon-only button needs an accessible name. Form fields need labels. Navigation regions should have names when several landmarks have the same type.

```html
<button class="btn btn-outline-secondary" type="button" aria-label="Copy code">
  <span aria-hidden="true">⧉</span>
</button>
```

The icon is hidden from assistive technology and the button receives its name from `aria-label`. Prefer visible button text when the layout allows it.

## 4. Communicate state and relationships

Dynamic controls should expose their expanded, selected, current, or invalid state. Connect triggers to controlled regions with matching IDs and ARIA attributes. Examples include `aria-expanded` for a collapse control, `aria-current="page"` for current navigation, and `aria-invalid="true"` for an invalid field.

Do not add ARIA roles or properties when native HTML already provides the correct semantics. Incorrect ARIA can make a control more confusing than plain HTML.

## 5. Manage focus in dialogs and panels

When a modal opens, focus should move into it and remain within the active dialog until it closes. When it closes, focus should return to the trigger or another logical location. Offcanvas panels and menus also need predictable focus and dismissal behavior. Test component behavior with the exact Bootstrap version and custom scripts in the project.

Do not move focus unexpectedly during ordinary page updates. When validation fails, guide users to the error summary or first invalid field.

## 6. Use text, not color alone

Use text or symbols with accessible names to communicate success, warning, and error states. Check text, controls, borders, focus outlines, and placeholder contrast across light and dark themes. A status should remain understandable in grayscale and for users with color vision differences.

Bootstrap provides color classes, but the page author must choose combinations that meet the interface's contrast needs.

## 7. Respect reduced motion

Transitions and animated loading effects can help communicate a change, but excessive motion can distract or cause discomfort. Keep motion brief, avoid unnecessary animation, and respect reduced-motion preferences. Ensure the interface remains understandable when transitions are removed.

## 8. Use headings, landmarks, and reading order

- Use one clear page heading and a logical heading hierarchy.
- Use `<main>`, `<nav>`, `<header>`, and `<footer>` for real page regions.
- Give repeated navigation landmarks distinct names when needed.
- Keep DOM order consistent with the visual and keyboard order.
- Do not use CSS order to create a reading sequence that differs from the source order.
- Provide a skip link when it helps users bypass repeated navigation.

## 9. Review common components

- **Forms:** visible labels, instructions, errors, and required state.
- **Dropdowns:** focusable trigger, keyboard operation, and concise options.
- **Tabs:** use tab semantics only for same-page panels and test arrow-key behavior.
- **Carousels:** label controls, provide captions, and let users pause movement.
- **Tables:** use captions and header relationships for data.
- **Toasts:** announce routine status politely and do not hide important errors.
- **Images and media:** provide suitable alt text, captions, or transcripts.

## 10. Manual accessibility test routine

1. Navigate the page without a mouse.
2. Check focus visibility and order.
3. Activate every control and try to dismiss overlays.
4. Zoom the page and test narrow widths.
5. Inspect labels, headings, landmarks, and dynamic states with assistive technology.
6. Check contrast and motion preferences.
7. Fix issues and repeat the affected flow.

Automated checks can catch some problems, but they cannot confirm that labels, reading order, and interaction choices make sense to a real user.

## 11. Common mistakes

### Clickable non-button elements

Use native links or buttons instead of adding click handlers to generic containers.

### Missing focus indicator

Keep the browser outline or create a clear replacement.

### ARIA used to repair wrong HTML

Choose the right native element first and add only the relationships needed.

### State not announced

Update the relevant expanded, selected, current, or invalid attribute when state changes.

### Motion cannot be stopped

Avoid unnecessary motion and provide control for continuous movement.

### Automated checks treated as complete testing

Combine automated tools with keyboard and assistive technology testing.

## 12. Exercises with solutions

### Exercise 1: Choose a native element

Should “Delete item” be a link or button if it changes the current page data?

**Solution:** A button, because it performs an action rather than navigating.

### Exercise 2: Name an icon control

How can a copy icon button receive a name?

**Solution:** Add descriptive text or an `aria-label`, such as “Copy code”.

### Exercise 3: Make a state clear

What should update when a collapse panel opens?

**Solution:** The trigger's expanded state should change to `aria-expanded="true"`, and the panel should be visible.

### Exercise 4: Test a modal

Where should focus go when a modal opens and closes?

**Solution:** Into the modal when it opens, then back to its trigger or another logical location after closing.

### Exercise 5: Test a status color

How should a successful result be communicated besides green color?

**Solution:** Add text such as “Saved successfully” or another non-color indicator.

## 13. Solved coding challenge: accessible status and action

### Challenge

Create a form with a labeled email field, a submit button, an icon-only copy button, and a polite save status region. Use semantic elements and visible focus.

### Solution

```html
<form>
  <label class="form-label" for="email-address">Email address</label>
  <input class="form-control" id="email-address" name="email" type="email">
  <button class="btn btn-primary mt-3" type="submit">Save email</button>
</form>

<button class="btn btn-outline-secondary" type="button" aria-label="Copy email address">
  <span aria-hidden="true">⧉</span>
</button>

<p role="status" aria-live="polite">Email address saved.</p>
```

The input has a visible label, the actions are native buttons, the icon has a name, and the status is announced politely. A real page should update the status only after saving succeeds.

### Verification checklist

- Use only the keyboard to reach and operate each control.
- Confirm focus is visible and follows the page reading order.
- Inspect the input's accessible name and the icon button's name.
- Update the status only when the save operation succeeds.
- Check contrast and zoom at narrow widths.

## Chapter checkpoint

You are ready to continue when you can evaluate a Bootstrap page for semantics, keyboard behavior, names, state, focus, contrast, and motion.

## Quick recap

- Start with semantic HTML and native controls.
- Keep controls named, focusable, and operable from the keyboard.
- Expose dynamic state and relationships accurately.
- Communicate status without relying on color alone.
- Test real interactions manually as well as with automated checks.

## References

- [Bootstrap accessibility](https://getbootstrap.com/docs/5.3/getting-started/accessibility/)
