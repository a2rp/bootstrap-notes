# Chapter 056: Understand Bootstrap JavaScript Plugins

## What you will learn

You will identify which Bootstrap components need JavaScript, understand the data API and component instances, and choose between declarative markup and direct JavaScript control.

## 1. What a JavaScript plugin adds

Bootstrap CSS styles components, while JavaScript plugins add behavior such as opening a dropdown, switching a tab panel, or dismissing an alert. A static button may look correct even when its behavior script is missing, so test interaction separately from appearance.

Common interactive plugins include alert, button, carousel, collapse, dropdown, modal, offcanvas, scrollspy, tab, toast, and tooltip. Not every component needs JavaScript. Cards, badges, and many utility classes are primarily styling.

## 2. Load a compatible JavaScript bundle

Use the JavaScript bundle that matches the Bootstrap CSS version. The bundle includes the positioning library needed by components such as dropdowns and tooltips. Keep version numbers aligned to avoid mismatched behavior.

Bootstrap 5 does not require jQuery for its plugins. Use the native JavaScript API and data attributes. Load scripts in an order that makes the Bootstrap namespace available before application code initializes components.

## 3. Use the data API

Many plugins can be activated through HTML attributes:

```html
<button type="button" data-bs-toggle="collapse" data-bs-target="#lesson-extra"
  aria-controls="lesson-extra" aria-expanded="false">
  Show details
</button>
<div class="collapse" id="lesson-extra">More lesson information.</div>
```

The attribute describes which behavior to activate, and the selector identifies the target. This keeps simple interactions declarative. Always ensure targets and IDs match.

## 4. Create an instance with JavaScript

Use the JavaScript API when you need to configure or control a plugin directly:

```html
<script>
  const dialogElement = document.getElementById('confirm-dialog');
  const dialog = new bootstrap.Modal(dialogElement);

  document.getElementById('open-dialog').addEventListener('click', () => {
    dialog.show();
  });
</script>
```

The element must exist and the Bootstrap bundle must already be loaded. Reuse the instance instead of creating a new one every time a control is clicked.

## 5. Know when to use data attributes or JavaScript

Use data attributes for a straightforward toggle that needs no custom application logic. Use JavaScript when you need to respond to a completed save, set options at runtime, coordinate multiple controls, or listen for component lifecycle events.

Keep application state as the source of truth. Do not let a plugin's visible state silently conflict with state in your framework or application.

## 6. Understand plugin lifecycle

Interactive components commonly have transitions. A request to show a panel may begin before the panel is fully visible. Use lifecycle events when application behavior must run before or after a transition. Do not assume that a method call means the transition has completed.

Use the plugin methods and events supported by the installed version. Avoid depending on undocumented internal properties.

## 7. Initialize opt-in plugins

Some components, such as tooltips and popovers, require explicit initialization:

```js
document.querySelectorAll('[data-bs-toggle="tooltip"]')
  .forEach((element) => new bootstrap.Tooltip(element));
```

Run initialization after the bundle loads and the matching elements exist. If your application replaces elements dynamically, initialize new elements and dispose of instances that are no longer used.

## 8. Common integration problems

### Bundle not loaded

Visual CSS works, but interactive controls do nothing. Check script loading and runtime errors.

### CSS and JavaScript versions differ

Align versions to avoid conflicting markup or APIs.

### Target selector is invalid

Check spelling, IDs, and whether the target exists when the interaction runs.

### Duplicate initialization

Do not create repeated plugin instances for the same element without a reason. Reuse, retrieve, or dispose instances using the supported API.

### Framework state conflicts

Coordinate component visibility with the framework's state rather than changing the DOM behind the framework's back.

## 9. Exercises with solutions

### Exercise 1: Identify visual versus behavior layer

What provides the style for a button, and what makes a dropdown open?

**Solution:** Bootstrap CSS styles the button; the dropdown JavaScript plugin provides opening behavior.

### Exercise 2: Select a setup method

Should a simple collapse toggle with no custom logic use data attributes or a new click handler?

**Solution:** Data attributes are sufficient for the basic interaction.

### Exercise 3: Diagnose a visible but inactive control

What should you inspect if a modal button looks correct but does nothing?

**Solution:** Confirm the matching JavaScript bundle is loaded, the target ID matches, and the console has no errors.

### Exercise 4: Choose an initialization timing

When should an opt-in tooltip be initialized?

**Solution:** After the Bootstrap bundle has loaded and after the tooltip elements exist in the document.

### Exercise 5: Avoid stale instances

What should an application consider when removing a dynamically created tooltip element?

**Solution:** Dispose of its plugin instance using the supported API so resources and event handlers are cleaned up.

## 10. Solved coding challenge: programmatic modal

### Challenge

Create one modal instance and show it after a button click. Do not instantiate a new modal on every click.

### Solution

```html
<button id="show-help" class="btn btn-primary" type="button">Show help</button>

<div class="modal fade" id="help-dialog" tabindex="-1" aria-labelledby="help-title">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h2 class="modal-title fs-5" id="help-title">Help</h2>
        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close help"></button>
      </div>
      <div class="modal-body">Review the current lesson instructions.</div>
    </div>
  </div>
</div>

<script>
  const helpDialog = new bootstrap.Modal(document.getElementById('help-dialog'));
  document.getElementById('show-help').addEventListener('click', () => helpDialog.show());
</script>
```

The instance is created once after the bundle and elements are available. The button reuses it each time.

### Verification checklist

- Load CSS and JavaScript from matching Bootstrap versions.
- Confirm the bundle loads before the script creates the instance.
- Click the button repeatedly and check that the same modal works.
- Check the console for errors and verify the dialog can be closed.

## Chapter checkpoint

You are ready to continue when you can explain the difference between Bootstrap styling and plugin behavior, and choose a suitable initialization method.

## Quick recap

- CSS styles components; JavaScript plugins provide interactive behavior.
- Data attributes handle many straightforward interactions.
- JavaScript instances allow configuration, methods, and event handling.
- Initialize opt-in plugins after the elements and bundle exist.
- Keep versions aligned and manage dynamic component instances.

## References

- [Bootstrap JavaScript](https://getbootstrap.com/docs/5.3/getting-started/javascript/)
