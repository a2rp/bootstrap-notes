# Chapter 036: Display Dialogs with Modals

## What you will learn

You will create a Bootstrap modal, connect triggers and dismissal controls, place form content inside a dialog, and test focus, keyboard behavior, and dismissal options.

## 1. What is a modal?

A modal is a dialog displayed above the current page. It asks the user to focus on a short task or decision while the rest of the page is temporarily inactive. Use it for a focused action such as confirming deletion or editing a small record. Avoid putting long articles or complex multi-step flows in a modal when a dedicated page would be clearer.

## 2. Build a basic modal

```html
<button class="btn btn-primary" type="button" data-bs-toggle="modal"
  data-bs-target="#welcome-dialog">
  Open welcome message
</button>

<div class="modal fade" id="welcome-dialog" tabindex="-1"
  aria-labelledby="welcome-title" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h2 class="modal-title fs-5" id="welcome-title">Welcome</h2>
        <button type="button" class="btn-close" data-bs-dismiss="modal"
          aria-label="Close"></button>
      </div>
      <div class="modal-body">Your learning plan is ready.</div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Done</button>
      </div>
    </div>
  </div>
</div>
```

The trigger target matches the modal ID. The title ID matches `aria-labelledby`, which gives the dialog a name. Dismissal buttons use `data-bs-dismiss="modal"`.

## 3. Load the modal plugin

Bootstrap JavaScript manages opening, backdrop behavior, focus handling, and dismissal. Use a script bundle compatible with the CSS release. If the button does nothing, check the script, target selector, IDs, and console errors.

Keep the modal markup near the top level of the document rather than placing it inside a fixed or transformed ancestor. Such ancestors can affect positioning and stacking.

## 4. Add a short form

```html
<div class="modal fade" id="name-dialog" tabindex="-1"
  aria-labelledby="name-title" aria-hidden="true">
  <div class="modal-dialog">
    <form class="modal-content">
      <div class="modal-header">
        <h2 class="modal-title fs-5" id="name-title">Edit display name</h2>
        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
      </div>
      <div class="modal-body">
        <label class="form-label" for="display-name">Display name</label>
        <input class="form-control" id="display-name" name="displayName" required>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cancel</button>
        <button type="submit" class="btn btn-primary">Save</button>
      </div>
    </form>
  </div>
</div>
```

Keep the form's label visible and associated with its input. The Cancel button dismisses without submitting. The submit button belongs to the form. Add real validation and save behavior in the application code.

## 5. Choose a modal size and scroll behavior

Use dialog sizing classes when the amount of content requires more or less width. For lengthy content, use a scrollable dialog pattern supported by the installed Bootstrap release. Do not make the modal so tall that its action buttons become difficult to reach. Test at small screen widths and zoom levels.

Use a fullscreen modal only when the interaction genuinely needs a full-screen experience, especially on smaller viewports. Avoid adding size classes merely for decoration.

## 6. Configure dismissal intentionally

By default, a user can often dismiss a modal with the close button, Escape, or the backdrop, depending on configuration. These methods should be consistent with the task. For a destructive confirmation, the user should still have an obvious Cancel action. Do not trap someone in a dialog without a clear way to leave.

If backdrop or keyboard dismissal is disabled for a specific flow, explain why and provide a visible, reliable close or cancel control. Confirm the chosen behavior with the exact Bootstrap version used by the project.

## 7. Focus and accessibility checks

- Give the dialog an accessible name through a title relationship or another appropriate label.
- Keep heading structure meaningful.
- Verify focus moves into the dialog and returns to the trigger when it closes.
- Make all actions reachable by keyboard and provide visible focus.
- Ensure the background cannot receive interaction while the modal is active.
- Avoid opening a dialog unexpectedly during page load.
- Test with zoom and narrow viewports.

Bootstrap handles much of the interaction, but test the actual page and custom content. A modal with no clear title or dismissal control remains confusing even when the component opens correctly.

## 8. Common mistakes

### Trigger does not open the dialog

Check that the JavaScript bundle is present and that `data-bs-target` matches the modal ID.

### Missing accessible title

Connect `aria-labelledby` to a unique title ID, or provide another suitable accessible name.

### Dismiss button submits the form

Set the Cancel or close control to `type="button"`. Use `type="submit"` only for the intended form submission.

### Modal inside a layout container

Move modal markup near the document root if ancestor styles interfere with its fixed positioning or stacking.

### No visible way to cancel

Provide a clear close or cancel action, especially before a destructive operation.

## 9. Exercises with solutions

### Exercise 1: Connect the title

The heading has `id="confirm-title"`. What should the modal's `aria-labelledby` value be?

**Solution:** `aria-labelledby="confirm-title"`.

### Exercise 2: Prevent accidental submit

What type should a Cancel button inside a form use?

**Solution:** `type="button"`, so it does not submit the form.

### Exercise 3: Connect the trigger

If a modal uses `id="edit-dialog"`, what is the trigger target?

**Solution:** `data-bs-target="#edit-dialog"`.

### Exercise 4: Restore focus

Where should focus generally return after the modal closes?

**Solution:** To the control that opened the modal, so keyboard users can continue from their previous position.

### Exercise 5: Diagnose overlap problems

The modal appears behind a sticky header. What should you inspect?

**Solution:** Check stacking and ancestor positioning styles, and place the modal near the top level of the document rather than inside a problematic layout ancestor.

## 10. Solved coding challenge: confirm archive

### Challenge

Create a modal opened by an Archive button. It must have a named heading, a sentence explaining the effect, and Cancel and Archive actions. Ensure Cancel does not submit a form.

### Solution

```html
<button class="btn btn-warning" type="button" data-bs-toggle="modal"
  data-bs-target="#archive-dialog">Archive lesson</button>

<div class="modal fade" id="archive-dialog" tabindex="-1"
  aria-labelledby="archive-title" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h2 class="modal-title fs-5" id="archive-title">Archive this lesson?</h2>
        <button class="btn-close" type="button" data-bs-dismiss="modal" aria-label="Close"></button>
      </div>
      <div class="modal-body">
        The lesson will leave the active course list. You can restore it later.
      </div>
      <div class="modal-footer">
        <button class="btn btn-secondary" type="button" data-bs-dismiss="modal">Cancel</button>
        <button class="btn btn-warning" type="button">Archive lesson</button>
      </div>
    </div>
  </div>
</div>
```

The trigger and modal IDs match. The modal is named by its heading. Cancel and close controls dismiss the dialog, while the Archive button is a separate action that application code can handle.

### Verification checklist

- The Bootstrap JavaScript bundle is loaded.
- The trigger opens the intended dialog.
- Focus can move through controls and returns to the trigger after dismissal.
- Cancel and close dismiss without running the archive action.
- The modal fits at narrow widths and higher zoom.

## Chapter checkpoint

You are ready to continue when you can connect a trigger to a named dialog, build correct dismissal controls, and explain how you will test focus and keyboard behavior.

## Quick recap

- A modal focuses attention on a short task or decision.
- Match the trigger target to the modal ID.
- Give the dialog an accessible name through its title.
- Use buttons with the correct type inside forms.
- Test focus movement, keyboard access, dismissal, and small screens.

## References

- [Bootstrap modal](https://getbootstrap.com/docs/5.3/components/modal/)
