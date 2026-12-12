# Chapter 038: Add Tooltips and Popovers

## What you will learn

You will explain the difference between a tooltip and a popover, initialize both Bootstrap plugins, add meaningful labels, and test the interactions without relying on hover alone.

## 1. Tooltip or popover?

A tooltip is a short hint associated with a control. A popover is a small panel that can contain a title and a little more explanatory content. Neither should hold essential information that users must discover by chance. Put important instructions directly in the page.

## 2. Add a tooltip trigger

```html
<button type="button" class="btn btn-outline-secondary"
  data-bs-toggle="tooltip" data-bs-title="Changes are saved to your draft">
  Save draft
</button>
```

Tooltip markup declares the content and trigger, but the plugin must be initialized. Bootstrap tooltips are opt-in because they rely on a positioning library and should only be enabled where they are useful.

## 3. Initialize tooltips

After the page markup is available, initialize the desired tooltip elements:

```html
<script>
  document.querySelectorAll('[data-bs-toggle="tooltip"]')
    .forEach((element) => new bootstrap.Tooltip(element));
</script>
```

Place this code after the Bootstrap JavaScript bundle and after the tooltip triggers exist in the document. If the script is in the page head, wait until the document has been parsed. If the tooltip does not appear, check the bundle, initialization timing, selector, and console.

## 4. Choose a trigger that works

Tooltips commonly appear on hover and keyboard focus. Do not make the explanation available only on mouse hover. Use a real button or link as the trigger so keyboard users can focus it. Test touch devices because a hover state may not be available.

Keep the tooltip text short. Avoid putting buttons, links, or form controls inside a tooltip. Use a popover or regular page content for interactive or longer information.

## 5. Create a popover

```html
<button type="button" class="btn btn-primary"
  data-bs-toggle="popover"
  data-bs-title="Submission status"
  data-bs-content="Your draft is saved. You can return to it later.">
  What happens next?
</button>
```

Initialize popovers in the same way:

```html
<script>
  document.querySelectorAll('[data-bs-toggle="popover"]')
    .forEach((element) => new bootstrap.Popover(element));
</script>
```

A popover is useful for a small explanatory panel. Keep its content focused, and provide a predictable way for users to dismiss it. Confirm the trigger and dismissal behavior in the Bootstrap version used by the project.

## 6. Select placement and container

Placement options can position a tooltip or popover above, below, or beside its trigger. Choose a position that does not cover the control or run outside the viewport. A container option can help when a positioned element is clipped by an ancestor, but inspect the resulting stacking and layout carefully.

Responsive layouts can leave little room for overlays. Check each placement at narrow widths and with zoom. If the content is important, consider inline text instead of an overlay.

## 7. Accessibility and content rules

- The trigger needs an understandable visible label.
- Use a tooltip for a short, nonessential hint.
- Use a popover for a small amount of additional context.
- Keep essential instructions visible in normal page content.
- Make triggers keyboard-focusable and test focus behavior.
- Do not put interactive controls inside a tooltip.
- Check that overlays do not cover important content or escape the viewport.

For icon-only controls, provide an accessible name on the control itself. A tooltip can visually explain an icon, but it should not be the only accessible name because it may not be present until a user activates the trigger.

## 8. Common mistakes

### Forgetting initialization

Adding data attributes alone does not initialize these opt-in plugins. Create instances after the bundle and elements are available.

### Initializing before the bundle

The `bootstrap` plugin namespace must exist before creating instances.

### Using a tooltip for important information

Users may not discover it. Put essential instructions in visible content.

### Tooltip trigger is not focusable

Use a button or link, not a plain span that only responds to a pointer.

### Too much content in a tooltip

Move longer or interactive content into a popover or page section.

### Tooltip is the only name for an icon button

Give the control its own accessible name, such as an `aria-label`.

## 9. Exercises with solutions

### Exercise 1: Pick a component

Which is better for a brief hint next to a Save button: a tooltip or a popover?

**Solution:** A tooltip, if the hint is short and nonessential.

### Exercise 2: Pick a component for more context

Which is better for a short title and a few sentences: a tooltip or a popover?

**Solution:** A popover, while keeping the content concise and nonessential.

### Exercise 3: Find the missing step

The trigger has `data-bs-toggle="tooltip"`, but nothing appears. What important setup step may be missing?

**Solution:** Initialize the tooltip after the Bootstrap JavaScript bundle and after the trigger exists.

### Exercise 4: Make an icon control accessible

Should the tooltip text be the only name for an icon-only button?

**Solution:** No. Add an accessible name directly to the button, such as `aria-label="Copy code"`.

### Exercise 5: Choose tooltip content

Should a tooltip contain a link that users need to activate?

**Solution:** No. Tooltips should not contain interactive controls. Use regular visible content or a suitable interactive disclosure.

## 10. Solved coding challenge: explain a save action

### Challenge

Add a short tooltip to a real button, give the button a visible name, and initialize all tooltip triggers after the Bootstrap bundle.

### Solution

```html
<button type="button" class="btn btn-primary"
  data-bs-toggle="tooltip" data-bs-title="Keeps your changes without publishing">
  Save as draft
</button>

<script>
  document.querySelectorAll('[data-bs-toggle="tooltip"]')
    .forEach((element) => new bootstrap.Tooltip(element));
</script>
```

The visible button text explains the action. The tooltip adds a short detail. The trigger is keyboard-focusable, and the code initializes every tooltip found by the selector.

### Verification checklist

- Load the Bootstrap JavaScript bundle before initialization.
- Confirm the button exists before the initialization runs.
- Check that the hint appears on pointer hover and keyboard focus.
- Confirm the button remains understandable without the tooltip.
- Test its position at narrow viewport sizes.

## Chapter checkpoint

You are ready to continue when you can distinguish a tooltip from a popover, initialize the plugin, and explain why important information belongs in visible content.

## Quick recap

- Tooltips provide brief hints; popovers provide a small amount of extra context.
- Both plugins need JavaScript initialization.
- Use real focusable controls as triggers.
- Keep essential information outside overlays.
- Test keyboard, touch, placement, and accessible names.

## References

- [Bootstrap tooltips](https://getbootstrap.com/docs/5.3/components/tooltips/)
