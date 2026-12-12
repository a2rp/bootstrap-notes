# Chapter 058: Handle Plugin Events and Programmatic Controls

## What you will learn

You will call Bootstrap plugin methods from application code, listen for lifecycle events, and distinguish the start of an animation from its completion.

## 1. Why use programmatic controls?

Data attributes handle common interactions. JavaScript methods are useful when application state decides when a component opens, closes, or changes. Lifecycle events let other code respond to a component transition.

Use these APIs when they add real application behavior. Avoid writing a custom controller for an interaction that a simple data attribute already handles well.

## 2. Call a component method

Create or retrieve a component instance and call a supported method:

```js
const element = document.getElementById('help-dialog');
const dialog = bootstrap.Modal.getOrCreateInstance(element);

document.getElementById('open-help').addEventListener('click', () => {
  dialog.show();
});
```

Other plugins provide methods such as `hide()` or `toggle()`. Method names vary by component. Check the API for the installed Bootstrap version instead of assuming every plugin supports the same methods.

## 3. Listen for lifecycle events

Bootstrap component events use namespaced event types. For example, a modal emits events as it opens and closes:

```js
const dialogElement = document.getElementById('help-dialog');

dialogElement.addEventListener('show.bs.modal', () => {
  console.log('The dialog is starting to open.');
});

dialogElement.addEventListener('shown.bs.modal', () => {
  console.log('The dialog has finished opening.');
});

dialogElement.addEventListener('hidden.bs.modal', () => {
  console.log('The dialog has finished closing.');
});
```

Use a start event when you need to prepare before the transition. Use a completed event when the component is fully visible or hidden. Animations mean these moments are not identical.

## 4. Prevent an action when supported

Some start events are cancelable. A listener can prevent the action if application rules reject it:

```js
dialogElement.addEventListener('show.bs.modal', (event) => {
  if (!userCanOpenHelp()) {
    event.preventDefault();
  }
});
```

Only call `preventDefault()` on a cancelable event and verify the behavior for the component and version in use. Do not block a close action without providing a clear explanation and another way forward.

## 5. Use event details from a trigger

When a trigger opens a component, an event may expose the activating element as `relatedTarget`. This can help configure a shared modal based on which row or button opened it:

```js
dialogElement.addEventListener('show.bs.modal', (event) => {
  const trigger = event.relatedTarget;
  if (!trigger) return;

  const itemName = trigger.getAttribute('data-item-name');
  dialogElement.querySelector('.modal-title').textContent = `Review ${itemName}`;
});
```

Treat data as untrusted. Assign text with `textContent` rather than inserting a string as HTML. Check whether the event provides this property for the component you are using.

## 6. Avoid duplicate event handlers

If initialization runs multiple times, event listeners can also be added multiple times. Register handlers once during setup, or remove them as part of teardown. In component-based applications, attach listeners through the framework lifecycle so they are cleaned up when the component is removed.

Do not rely on undocumented internal plugin state. Use public methods and documented events.

## 7. Coordinate application state

When a plugin opens a panel, keep application state in sync. Do not manipulate the same DOM visibility independently from the framework that renders it. If a route changes, a modal closes, or a request completes, define one clear owner for each state transition.

## 8. Common mistakes

### Treating `show` as fully visible

The show event starts the transition. Use `shown` when the transition has completed.

### Listening on the wrong element

Attach the listener to the component element that emits the event.

### Duplicate listeners

Repeated setup can cause a handler to run multiple times. Register once or clean up.

### Calling unsupported methods

Each plugin has its own public API. Verify the method for the installed version.

### Inserting untrusted HTML

Use safe text assignment for content derived from user or external data.

## 9. Exercises with solutions

### Exercise 1: Choose a lifecycle event

Which event should run code after a modal has finished opening?

**Solution:** `shown.bs.modal`.

### Exercise 2: Distinguish start and finish

What is the difference between `show.bs.modal` and `shown.bs.modal`?

**Solution:** `show` fires as opening begins, while `shown` fires after the opening transition completes.

### Exercise 3: Prevent a show action

What method can cancel a cancelable start event?

**Solution:** Call `event.preventDefault()` in the event listener, after verifying the event is cancelable.

### Exercise 4: Avoid duplicated output

A handler runs twice after clicking once. What setup problem might cause this?

**Solution:** The event listener may have been registered more than once. Ensure setup occurs once or remove the old listener.

### Exercise 5: Insert a name safely

How should trigger-provided text be placed into a modal title?

**Solution:** Assign it using `textContent`, not as a raw HTML string.

## 10. Solved coding challenge: run after a dialog closes

### Challenge

Create one modal instance. Show it from a button and write a status message after its closing transition finishes.

### Solution

```html
<button id="show-dialog" class="btn btn-primary" type="button">Open preferences</button>
<p id="dialog-status" role="status"></p>

<div class="modal fade" id="preferences-dialog" tabindex="-1"
  aria-labelledby="preferences-title" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h2 class="modal-title fs-5" id="preferences-title">Preferences</h2>
        <button class="btn-close" type="button" data-bs-dismiss="modal" aria-label="Close preferences"></button>
      </div>
      <div class="modal-body">Choose your display preferences.</div>
    </div>
  </div>
</div>

<script>
  const preferencesElement = document.getElementById('preferences-dialog');
  const preferencesDialog = bootstrap.Modal.getOrCreateInstance(preferencesElement);
  const statusElement = document.getElementById('dialog-status');

  document.getElementById('show-dialog').addEventListener('click', () => {
    preferencesDialog.show();
  });

  preferencesElement.addEventListener('hidden.bs.modal', () => {
    statusElement.textContent = 'Preferences dialog closed.';
  });
</script>
```

The instance is reused. The status updates after the modal is fully hidden, not at the start of the transition.

### Verification checklist

- Click the opener and confirm the modal appears.
- Close it and confirm the status updates after the transition.
- Click the opener multiple times and verify one event handler runs.
- Confirm status text is assigned safely and announced politely.

## Chapter checkpoint

You are ready to continue when you can choose a supported plugin method and select the lifecycle event that matches the timing your code needs.

## Quick recap

- Programmatic methods control plugin instances.
- Lifecycle events distinguish transition start from completion.
- Cancel only supported, cancelable events.
- Register handlers once and clean them up when needed.
- Use public APIs and assign dynamic text safely.

## References

- [Bootstrap JavaScript API](https://getbootstrap.com/docs/5.3/getting-started/javascript/)
