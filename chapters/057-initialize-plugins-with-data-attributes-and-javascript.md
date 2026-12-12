# Chapter 057: Initialize Plugins with Data Attributes and JavaScript

## What you will learn

You will use Bootstrap data attributes for simple interactions, initialize opt-in components in JavaScript, and keep configuration and targets consistent.

## 1. Two ways to configure behavior

Bootstrap plugins can be configured declaratively with `data-bs-*` attributes or through JavaScript constructors. Data attributes are convenient for a simple interaction directly described in markup. JavaScript is useful for setup that depends on application state, events, or dynamically created elements.

Do not set the same option in several places without understanding which value takes precedence. Keep configuration easy to locate and review.

## 2. Configure a collapse with data attributes

```html
<button type="button" class="btn btn-primary"
  data-bs-toggle="collapse" data-bs-target="#extra-info"
  aria-controls="extra-info" aria-expanded="false">
  Show more
</button>
<div class="collapse" id="extra-info">Additional details.</div>
```

The button declares the interaction and identifies the target. The target ID must be unique. ARIA state and control relationships should describe the initial state.

## 3. Configure a plugin with JavaScript

```js
const element = document.getElementById('notice-toast');
const toast = new bootstrap.Toast(element, {
  autohide: false
});

toast.show();
```

The constructor receives the element and an options object. The instance exposes methods such as `show()` for that plugin. Check the API supported by the installed version before using methods or options.

## 4. Initialize all opt-in triggers

Some components are intentionally not initialized automatically. Find the desired elements and create an instance for each:

```js
const tooltipElements = document.querySelectorAll('[data-bs-toggle="tooltip"]');

tooltipElements.forEach((element) => {
  new bootstrap.Tooltip(element);
});
```

Run initialization only after the Bootstrap bundle and matching elements are available. If the page is rendered in parts, initialize newly inserted elements when they are added.

## 5. Read options from markup or code

An option may be expressed in markup using a `data-bs-*` attribute or in the JavaScript options object. Use the name and data type expected by the plugin. For example, string values such as `"false"` are not always equivalent to Boolean `false` in custom JavaScript. Prefer the documented option form for the installed release.

Keep option values consistent. If both markup and JavaScript define an option, verify the precedence rules instead of assuming the value you expect wins.

## 6. Avoid duplicate instances

Before creating an instance repeatedly, check whether one already exists or store the instance for reuse:

```js
const element = document.getElementById('help-dialog');
const dialog = bootstrap.Modal.getOrCreateInstance(element);
dialog.show();
```

Instance retrieval helpers and method names can vary by plugin and version. Use the matching component's API. When elements are removed, dispose instances if needed.

## 7. Use data attributes safely

Data attributes are part of HTML and should contain configuration, not executable script. Never insert untrusted user text into an HTML string and treat it as trusted markup. When building UI from data, create DOM elements and assign text content safely.

Keep selectors simple and avoid interpolating untrusted text into CSS selectors. IDs should be unique and generated from trusted application state.

## 8. Common mistakes

### Bundle is unavailable

The constructor fails if the Bootstrap bundle has not loaded first.

### Initialization runs too early

Wait until target elements exist.

### Wrong data attribute prefix

Bootstrap 5 uses the `data-bs-` prefix for component attributes.

### Option has the wrong type

Use the value format expected by the specific plugin and version.

### Duplicate plugin instance creation

Store or retrieve an instance rather than constructing repeatedly without cleanup.

### Data attribute target points nowhere

Match the selector to one unique element and test it after page rendering.

## 9. Exercises with solutions

### Exercise 1: Select a configuration method

Which method is suitable for a simple button that toggles one collapse panel?

**Solution:** Data attributes are suitable when the behavior needs no additional application logic.

### Exercise 2: Initialize an opt-in plugin

When should a tooltip instance be created?

**Solution:** After the Bootstrap bundle loads and the tooltip element exists.

### Exercise 3: Match the target

What must `data-bs-target="#help-panel"` match?

**Solution:** A unique element with `id="help-panel"`.

### Exercise 4: Avoid repeated creation

What can an application do if a modal instance may already exist?

**Solution:** Store and reuse the instance or use the supported get-or-create helper for that plugin.

### Exercise 5: Keep user content safe

How should untrusted text be inserted into an element?

**Solution:** Use safe text assignment such as `textContent`, not string concatenation into executable or trusted HTML.

## 10. Solved coding challenge: initialize page tooltips

### Challenge

Initialize each tooltip trigger on a page exactly once after the elements exist. Explain what to do when the application adds another trigger later.

### Solution

```js
function initializeTooltips(root = document) {
  root.querySelectorAll('[data-bs-toggle="tooltip"]').forEach((element) => {
    bootstrap.Tooltip.getOrCreateInstance(element);
  });
}

initializeTooltips();
```

Call the function after the bundle and initial page markup are ready. When the application inserts a new section, call `initializeTooltips(newSection)` so only triggers within that section are initialized. Dispose instances before removing a section if the application's lifecycle requires cleanup.

### Verification checklist

- Confirm the Bootstrap bundle is loaded before the function runs.
- Call initialization twice and verify no duplicate behavior is created.
- Add a tooltip trigger dynamically and initialize its containing region.
- Remove dynamic regions and clean up instances when necessary.

## Chapter checkpoint

You are ready to continue when you can choose declarative attributes or JavaScript initialization and explain how you avoid duplicate instances.

## Quick recap

- Data attributes describe simple plugin behavior in markup.
- JavaScript constructors configure and control plugin instances.
- Initialize opt-in plugins only after the bundle and elements are available.
- Reuse or retrieve instances and clean them up when elements are removed.
- Keep selectors and user-provided content safe.

## References

- [Bootstrap JavaScript](https://getbootstrap.com/docs/5.3/getting-started/javascript/)
