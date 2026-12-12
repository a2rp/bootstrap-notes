# Chapter 053: Show Temporary Messages with Toasts

## What you will learn

You will create a Bootstrap toast, initialize and show it with JavaScript, choose an appropriate live-region priority, and make sure a temporary message remains understandable and dismissible.

## 1. What a toast is

A toast is a compact message that appears over the page, often after an action such as saving or copying. It should confirm a result without blocking the main task. Do not put critical warnings, required decisions, or long instructions only in a toast because it may be missed or disappear.

## 2. Build the toast markup

```html
<div class="toast-container position-fixed top-0 end-0 p-3">
  <div id="save-toast" class="toast" role="status" aria-live="polite" aria-atomic="true">
    <div class="toast-header">
      <strong class="me-auto">Course notes</strong>
      <small>Just now</small>
      <button type="button" class="btn-close" data-bs-dismiss="toast"
        aria-label="Close saved notification"></button>
    </div>
    <div class="toast-body">Your changes were saved.</div>
  </div>
</div>
```

The container positions the toast. The `status` role and polite live region are appropriate for a routine confirmation. The close button has a specific accessible name.

## 3. Show a toast with JavaScript

Toasts are opt-in and must be initialized and shown:

```html
<script>
  const toastElement = document.getElementById('save-toast');
  const saveToast = new bootstrap.Toast(toastElement, { autohide: false });
  saveToast.show();
</script>
```

Run this after the Bootstrap JavaScript bundle and after the toast markup is in the document. A toast with `autohide: false` stays until dismissed. This is a useful choice when a person may need time to read the message.

## 4. Choose whether a toast disappears automatically

Auto-hiding can be convenient for brief, nonessential confirmations, but a short timeout can make content difficult to read. Do not auto-hide important information. If you use automatic dismissal, provide enough time and verify the installed version's behavior with pointer and keyboard interaction.

For an error that requires a decision or recovery, use a persistent alert or inline error instead of a temporary toast.

## 5. Use live-region priority carefully

Routine success messages should generally avoid interrupting the current task, so a polite status is often appropriate. Reserve assertive announcements for urgent information that needs immediate attention. Do not use assertive announcements for every small event.

Provide the live-region attributes before the toast appears so assistive technology can detect the update. Test actual screen reader behavior with the message inserted or shown dynamically.

## 6. Place toasts without hiding controls

Use a fixed-position container to place a toast at a consistent viewport corner. Check it at narrow sizes and high zoom. Make sure it does not cover primary actions, form errors, or content the user is currently operating. Provide a way to dismiss it.

Multiple toasts can overlap or overwhelm users. Queue or replace messages instead of stacking many notices at once.

## 7. Common mistakes

### Toast never appears

Confirm the JavaScript bundle is loaded, create the toast instance, and call `show()`.

### Important message disappears

Use a persistent alert or inline status for information that must be read or acted on.

### Live region added too late

Include live-region attributes in the markup before showing the toast.

### Assertive announcement overused

Use assertive priority only when the interruption is truly urgent.

### Toast covers a control

Check placement at narrow widths and move it or make it dismissible.

### Too many simultaneous notices

Queue, combine, or replace messages so each one remains understandable.

## 8. Exercises with solutions

### Exercise 1: Choose a message type

Should a payment failure with required corrective action appear only in a toast?

**Solution:** No. Use a persistent alert or inline form error with a clear recovery action.

### Exercise 2: Choose live priority

What priority is usually suitable for “Your draft was saved”?

**Solution:** A polite status announcement, such as `role="status"` with `aria-live="polite"`.

### Exercise 3: Initialize the toast

What JavaScript method displays an initialized toast?

**Solution:** Call `.show()` on its Bootstrap toast instance.

### Exercise 4: Prevent automatic hiding

What option can keep a toast visible until the user dismisses it?

**Solution:** Set `autohide: false` when creating the toast, and include a close button.

### Exercise 5: Avoid overlap

What should you check when placing a toast at the top right of the screen?

**Solution:** Confirm it does not cover controls or content, especially at narrow widths and high zoom.

## 9. Solved coding challenge: save confirmation

### Challenge

Create a polite success toast that appears after the page loads, does not auto-hide, and has a close button with a useful accessible name.

### Solution

```html
<div class="toast-container position-fixed top-0 end-0 p-3">
  <div id="draft-toast" class="toast" role="status" aria-live="polite" aria-atomic="true">
    <div class="toast-header">
      <strong class="me-auto">Draft status</strong>
      <button type="button" class="btn-close" data-bs-dismiss="toast"
        aria-label="Close draft saved notification"></button>
    </div>
    <div class="toast-body">Your draft was saved.</div>
  </div>
</div>

<script>
  const draftToastElement = document.getElementById('draft-toast');
  const draftToast = new bootstrap.Toast(draftToastElement, { autohide: false });
  draftToast.show();
</script>
```

The toast is announced politely, remains available until dismissed, and has a named close button. In an application, show it after the save operation succeeds rather than merely when the page loads.

### Verification checklist

- Load the Bootstrap JavaScript bundle before initialization.
- Show the toast only after the relevant action succeeds.
- Confirm a screen reader receives the polite status.
- Close it with the keyboard and pointer.
- Check that it does not obscure important controls.

## Chapter checkpoint

You are ready to continue when you can decide whether a message belongs in a toast, initialize it, and select a live-region priority that does not interrupt unnecessarily.

## Quick recap

- Toasts are small, nonblocking messages for brief feedback.
- Initialize the component and call `show()`.
- Keep important errors persistent and actionable.
- Use polite live status for routine confirmations.
- Avoid premature auto-hide and test placement and dismissal.

## References

- [Bootstrap toasts](https://getbootstrap.com/docs/5.3/components/toasts/)
