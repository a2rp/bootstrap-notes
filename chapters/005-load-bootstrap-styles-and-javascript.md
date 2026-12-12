# Chapter 005: Load Bootstrap Styles and JavaScript

## What you will learn

This chapter connects the files installed in Chapter 003 to the HTML page from Chapter 004. You will understand the difference between Bootstrap CSS and Bootstrap JavaScript, load a local copy, control resource order, and diagnose the common case where styles appear but interactive controls do not work.

## 1. CSS and JavaScript have different jobs

Bootstrap's CSS defines visual styles and layout behavior. It gives meaning to classes such as `container`, `row`, `btn`, and spacing utilities.

Bootstrap's JavaScript provides behavior for selected interactive components such as collapsible panels, dropdowns, modals, and carousels. A static card or a spacing utility does not need JavaScript to display.

Think about the page in layers:

```text
HTML            Content and structure
Bootstrap CSS   Layout and visual styles
Custom CSS      Project-specific visual changes
Bootstrap JS    Behavior for supported interactive components
Custom JS       Behavior specific to your application
```

If CSS is missing, the page usually still has content but loses Bootstrap's appearance. If JavaScript is missing, static components still look styled, but interactive components may not open or respond.

## 2. Load a locally installed copy in a plain HTML project

After installing Bootstrap as a project dependency, a simple static project can reference the package files directly when the development server serves the project folder:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Bootstrap Practice</title>

    <link rel="stylesheet" href="node_modules/bootstrap/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="css/styles.css">
  </head>
  <body>
    <main class="container py-4">
      <h1>Bootstrap is loaded</h1>
      <button class="btn btn-primary" type="button">A styled button</button>
    </main>

    <script src="node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
    <script src="js/app.js"></script>
  </body>
</html>
```

This example assumes that:

- The project has installed Bootstrap.
- The page is served from the project root.
- The server permits requests for files under `node_modules`.
- The installed package has the expected folder structure.

For larger projects, a build tool normally bundles dependencies rather than exposing the entire `node_modules` folder as public files.

## 3. Resource order matters

Load styles in this order:

1. Bootstrap's stylesheet.
2. Your custom stylesheet.

Your custom stylesheet can then add project styles and override toolkit defaults when the cascade allows it.

For scripts in a simple page, load Bootstrap's JavaScript bundle before custom code that uses its plugins:

```html
<script src="node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script src="js/app.js"></script>
```

The browser reads scripts in order unless you use attributes or module loading that change how they execute. If your custom script tries to call a Bootstrap plugin before Bootstrap's script has loaded, it may fail.

Using `defer` can also preserve order while allowing the browser to download scripts as the HTML is parsed:

```html
<script defer src="node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script defer src="js/app.js"></script>
```

Deferred classic scripts execute after the document has been parsed and in their document order. Do not mix `async` into this pattern when one script depends on another, because asynchronous scripts can execute in an unpredictable order.

## 4. Why use the bundle?

Some interactive components need a positioning dependency. The bundled JavaScript file includes the needed positioning code for the common Bootstrap plugin set. For a beginner project, using the bundle is a straightforward way to avoid loading a required dependency separately.

If you are optimizing a production build, you can choose a more selective setup. First get the simple version working, then reduce what you load based on the components the page actually uses.

## 5. Use a JavaScript build tool

When the project already uses a JavaScript bundler, import the package from your source code instead of writing paths into `node_modules` in the HTML.

Example entry file:

```js
import 'bootstrap/dist/css/bootstrap.min.css';
import 'bootstrap/dist/js/bootstrap.bundle.min.js';
import './styles.css';
```

Then the HTML loads the project entry file:

```html
<script type="module" src="/src/main.js"></script>
```

The bundler resolves package paths, combines or copies the required files, and serves the result during development. The exact file names and configuration depend on the chosen build tool.

If you only want CSS and do not use interactive plugins, import the stylesheet without the JavaScript bundle:

```js
import 'bootstrap/dist/css/bootstrap.min.css';
import './styles.css';
```

Do not load both the local script and a second copy from another source. Loading duplicate versions can register duplicate handlers and create confusing behavior.

## 6. Use a hosted copy carefully

A hosted copy can be convenient for a quick demonstration. When using one, select a specific version and copy the matching CSS and JavaScript references together. If an integrity hash is provided, preserve the matching hash and cross-origin setting so the browser can verify the file.

The order remains the same:

- CSS reference in the document head.
- Your custom CSS after Bootstrap CSS.
- JavaScript bundle before custom code that uses its plugins.

These notes avoid embedding hosted resource addresses. Use local dependencies for the practice exercises so the project does not depend on copied external URLs.

## 7. Static components and interactive components

### CSS-only examples

These patterns are generally visual and do not require a Bootstrap JavaScript plugin:

- Typography classes.
- Spacing and color utilities.
- Grid layout classes.
- A basic button style.
- A card with static content.

### JavaScript-enabled examples

These patterns need Bootstrap JavaScript when you rely on its built-in behavior:

- A dropdown that opens and closes.
- A modal dialog that shows and hides.
- A collapse panel controlled by a button.
- A carousel that advances between items.
- A dismissible alert using the built-in dismiss behavior.

Some components can also be controlled with your own JavaScript, but do not initialize a Bootstrap plugin and a custom behavior that both fight over the same element.

## 8. Test that CSS loaded

Use a visible style as a simple check:

```html
<button class="btn btn-primary" type="button">Style check</button>
```

If it appears as an ordinary browser button, check the stylesheet path. In developer tools:

1. Open the Network panel and reload the page.
2. Filter for CSS files.
3. Check whether the Bootstrap stylesheet request succeeded.
4. Inspect the computed styles for the button.
5. Confirm your custom stylesheet is loaded after Bootstrap.

Also check the Console for path errors and inspect the HTML link's relative path. Relative paths are resolved from the current page's location, not always from the editor's project root.

## 9. Test that JavaScript loaded

Create a small collapse panel to test the bundle:

```html
<button
  class="btn btn-primary"
  type="button"
  data-bs-toggle="collapse"
  data-bs-target="#lesson-details"
  aria-expanded="false"
  aria-controls="lesson-details">
  Show lesson details
</button>

<div class="collapse mt-3" id="lesson-details">
  <div class="card card-body">
    The collapse component is responding to the button.
  </div>
</div>
```

The `data-bs-toggle` and `data-bs-target` attributes connect the button to the panel. The accessible state attributes communicate the control relationship and state. If the styles work but clicking the control does nothing, inspect whether the correct JavaScript bundle loaded and whether the console reports an error.

## 10. Version matching

The CSS and JavaScript files should come from the same compatible Bootstrap release. Version mismatches can cause a class to look correct while an interactive component fails, or can change available options and attributes.

When troubleshooting, write down:

- Which Bootstrap package version is installed.
- Which CSS file is loaded.
- Which JavaScript file is loaded.
- Whether the page loads one copy or multiple copies.
- Whether the browser reports a resource or script error.

Then correct the mismatch before changing lots of markup.

## 11. Common loading problems

### A 404 for the stylesheet

The browser cannot find the file at the given path. Verify the folder name, package installation, server root, and relative path.

### The HTML page is nested in a subfolder

A path such as `node_modules/...` is relative to the HTML page. If the page is inside `pages/`, the correct path may need to go up one directory or be an absolute path from the server root.

### Bootstrap styles are overwritten

Inspect the computed property in the browser. Your own CSS might load later or use a more specific selector. Avoid adding `!important` everywhere; first understand which rule wins.

### A plugin reports an undefined method

The JavaScript may be missing, loaded after the code that calls it, duplicated, or from an incompatible release. Confirm the script and order before changing component markup.

### The dropdown opens behind another element

The JavaScript can be working while a stacking or positioning issue remains. Inspect the parent layout, overflow, and z-index. The bundle helps with positioning dependencies, but custom containers can still affect stacking.

## 12. Exercises with solutions

### Exercise 1: Match the resource to its role

Which file provides the visual styles for `btn btn-primary`, and which file provides the built-in behavior for a modal?

**Solution:** The CSS stylesheet provides the button's visual styles. The JavaScript bundle provides the built-in modal behavior.

### Exercise 2: Fix the stylesheet order

Which stylesheet should come first: your custom CSS or Bootstrap CSS?

**Solution:** Load Bootstrap CSS first and custom CSS second. This gives project rules a more predictable opportunity to override defaults, subject to the CSS cascade and specificity.

### Exercise 3: Diagnose a styled but inactive dropdown

The dropdown button looks correct, but clicking it does nothing. What should you check first?

**Solution:** Check that the Bootstrap JavaScript bundle is loaded, that the request succeeded, that it matches the CSS release, and that the markup uses the corresponding attributes. Then inspect the browser console.

### Exercise 4: Should a static card load JavaScript?

The page contains only text inside a card. Does that card need Bootstrap JavaScript?

**Solution:** No. The static card uses CSS for appearance. Load JavaScript only when the page uses a plugin or custom behavior that requires it.

### Exercise 5: Why avoid `async` for dependent scripts?

Why might `async` break a custom script that uses a Bootstrap plugin?

**Solution:** An asynchronous script can execute as soon as it finishes downloading, so the custom code may run before the Bootstrap bundle. Use ordered deferred scripts or a module/bundler setup that preserves dependency order.

## 13. Solved coding challenge: load CSS and test a collapse

### Challenge

Using a locally installed package in a plain HTML project, add Bootstrap CSS, add your own stylesheet after it, load the JavaScript bundle before your custom script, and create a button that shows and hides a details panel.

### Solution

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Collapse Practice</title>
    <link rel="stylesheet" href="node_modules/bootstrap/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="css/styles.css">
  </head>
  <body>
    <main class="container py-4">
      <h1>Lesson details</h1>
      <button
        class="btn btn-primary"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#details"
        aria-expanded="false"
        aria-controls="details">
        Toggle details
      </button>

      <div class="collapse mt-3" id="details">
        <div class="card card-body">
          This panel is controlled by the Bootstrap JavaScript plugin.
        </div>
      </div>
    </main>

    <script src="node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
    <script src="js/app.js"></script>
  </body>
</html>
```

The CSS files are in the head with the custom CSS after Bootstrap. The JavaScript bundle appears before the project's script. The button names its target panel, and the `aria-controls` attribute identifies the controlled region. This code assumes that the installed package and its local paths match the project setup.

### How to verify it

1. Confirm the page has no failed CSS or JavaScript requests.
2. Confirm the button receives Bootstrap's visual styling.
3. Activate the button with a mouse and with the keyboard.
4. Confirm the panel opens and closes.
5. Check the browser console for errors.

## Chapter checkpoint

You are ready for Chapter 006 if you can explain why CSS and JavaScript are separate, place resources in a sensible order, and diagnose the difference between an unstyled component and a styled component with missing behavior.

## Quick recap

- Bootstrap CSS styles layout and appearance; Bootstrap JavaScript powers selected interactions.
- Install a package and load it into a page are separate steps.
- Load custom CSS after toolkit CSS and dependent scripts in the correct order.
- Use one compatible Bootstrap version for both CSS and JavaScript.
- Static components often need only CSS; interactive plugins need JavaScript.
- Use browser developer tools to inspect failed requests, computed styles, and script errors.

## References

- [Bootstrap JavaScript](https://getbootstrap.com/docs/5.3/getting-started/javascript/)
