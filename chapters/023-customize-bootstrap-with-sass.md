# Chapter 023: Customize Bootstrap with Sass

## What you will learn

You will understand what Sass adds to CSS, install a Sass compiler, override Bootstrap variables in the correct order, compile a custom stylesheet, and know when Sass is more appropriate than ordinary project CSS.

## 1. What is Sass?

Sass is a CSS preprocessor. It adds features such as variables, maps, functions, mixins, and nesting. A compiler turns Sass source into CSS that the browser can use.

Browsers do not interpret Sass directly. The workflow is:

```text
Sass source file -> Sass compiler -> CSS output -> browser
```

For example, Sass:

```scss
$brand: #145c4f;

.course-title {
  color: $brand;
}
```

Compiles to CSS:

```css
.course-title {
  color: #145c4f;
}
```

Bootstrap's Sass source lets a project customize framework values before the final CSS is generated.

## 2. When to use Sass

Sass is useful when:

- You want to change Bootstrap's global theme variables before compilation.
- You want to customize maps such as theme colors, breakpoints, or spacing values.
- You want to control which Bootstrap components are included in the generated CSS.
- You want to generate a reusable design system.

Ordinary CSS is often simpler when:

- You are adding a small page-specific rule.
- You are changing one component in one place.
- Your project has no build step and does not need global framework customization.
- You want a runtime theme change using CSS custom properties.

Do not add a Sass build just because a framework supports it. Use it when the project needs compile-time configuration.

## 3. Sass syntax differs from CSS variables

Sass variables begin with `$` and are resolved during compilation:

```scss
$brand: #145c4f;

.link {
  color: $brand;
}
```

CSS custom properties begin with `--` and are evaluated by the browser at runtime:

```css
:root {
  --brand: #145c4f;
}

.link {
  color: var(--brand);
}
```

Use Sass variables for build-time configuration. Use CSS custom properties when values need to inherit, change by theme, or update at runtime.

## 4. Install a Sass compiler

In a Node.js project, install Sass as a development dependency:

```sh
npm install --save-dev sass
```

The Sass compiler can then build a `.scss` file into `.css`. The exact script depends on the project structure. A simple `package.json` script might be:

```json
{
  "scripts": {
    "build:css": "sass scss/custom.scss css/custom.css",
    "watch:css": "sass --watch scss/custom.scss:css/custom.css"
  }
}
```

Run one compilation:

```sh
npm run build:css
```

Watch for changes during development:

```sh
npm run watch:css
```

The browser loads the compiled CSS file, not the `.scss` source.

## 5. Install Bootstrap as a package

Add Bootstrap to the project if it is not already installed:

```sh
npm install bootstrap@5
```

The examples in this chapter use the Bootstrap 5 Sass source layout. Bootstrap's Sass import system and variable names are release-specific. Check the package version before using the file paths and override order below.

## 6. Override a variable before importing the framework

Bootstrap variables often use `!default`, which means Bootstrap assigns its default only when the variable has not already been set. A custom variable can be defined before the framework's variables are imported.

Create `scss/custom.scss`:

```scss
// Load functions used by Bootstrap's Sass source.
@import "../node_modules/bootstrap/scss/functions";

// Set defaults before the Bootstrap variable file is imported.
$primary: #145c4f;
$border-radius: 0.75rem;

// Import the Bootstrap framework after the overrides.
@import "../node_modules/bootstrap/scss/bootstrap";
```

The order is important:

1. Import required functions.
2. Set variable overrides.
3. Import Bootstrap Sass.
4. Add optional project Sass after the framework.

If the framework variables are imported first, the defaults may already have been assigned and an override can have no effect or may be too late for generated styles.

## 7. Compile and load the generated CSS

Run the compiler:

```sh
npm run build:css
```

Then include the output file in the HTML:

```html
<head>
  <link rel="stylesheet" href="css/custom.css">
</head>
```

The `custom.css` file is generated output. Keep `custom.scss` as the source of truth. Depending on the project, generated CSS may be committed or created during the build. Follow one consistent project convention.

## 8. Customize the theme color map

Bootstrap creates color classes from Sass maps. In a compatible Bootstrap 5 setup, the primary theme color is set before Bootstrap builds the map:

```scss
@import "../node_modules/bootstrap/scss/functions";

$primary: #145c4f;
$secondary: #5c6470;
$success: #26734d;

@import "../node_modules/bootstrap/scss/bootstrap";
```

The generated CSS can then use the configured theme values for buttons, links, and other components. Verify each foreground and background combination for contrast after changing colors.

Some customizations require editing a Sass map rather than a standalone variable. Map names and merge requirements depend on the framework release. Use the package's own source structure as the guide, and make map changes before the framework uses those maps to generate CSS.

## 9. Add a custom theme color

In Bootstrap 5, adding a theme color usually involves extending the theme color map before the relevant utility and component styles are generated:

```scss
@import "../node_modules/bootstrap/scss/functions";

$course-colors: (
  "course": #7541a8
);

@import "../node_modules/bootstrap/scss/variables";
@import "../node_modules/bootstrap/scss/variables-dark";

// Merge before maps and utilities use the theme color map.
$theme-colors: map-merge($theme-colors, $course-colors);

@import "../node_modules/bootstrap/scss/maps";
@import "../node_modules/bootstrap/scss/mixins";
@import "../node_modules/bootstrap/scss/root";
@import "../node_modules/bootstrap/scss/utilities";
@import "../node_modules/bootstrap/scss/reboot";
@import "../node_modules/bootstrap/scss/type";
@import "../node_modules/bootstrap/scss/containers";
@import "../node_modules/bootstrap/scss/grid";
@import "../node_modules/bootstrap/scss/buttons";
@import "../node_modules/bootstrap/scss/utilities/api";
```

This partial-import pattern requires more care than changing a standalone variable. It uses a Bootstrap 5 Sass structure and includes only a small set of framework pieces for illustration. A complete project may require additional dependencies and component imports. For a beginner project, change existing variables first. Add a new map color only when the project needs generated classes for that role, and verify the resulting CSS.

## 10. Include only selected Bootstrap Sass parts

For a small production stylesheet, a project may import only the Bootstrap Sass parts it uses. This can reduce unused CSS, but components have dependencies on shared functions, variables, maps, mixins, and other components.

A simplified order looks like:

```scss
@import "functions";
// Set variable overrides here.
@import "variables";
@import "variables-dark";
// Modify maps before they are consumed.
@import "maps";
@import "mixins";
@import "root";

// Include selected components after their requirements.
@import "reboot";
@import "type";
@import "containers";
@import "grid";
@import "buttons";
@import "forms";
@import "utilities";
@import "utilities/api";
```

This is a conceptual outline, not a complete import recipe for every version. Component dependencies and the recommended import sequence can change. Start from the package's Sass entry file and remove only parts you understand.

## 11. Use mixins for repeated responsive rules

Sass mixins can generate repeated CSS patterns. Bootstrap includes mixins for responsive breakpoints and other common tasks. Their names and usage depend on the version.

A simple project mixin:

```scss
@mixin focus-ring($color) {
  outline: 3px solid $color;
  outline-offset: 3px;
}

.lesson-link:focus-visible {
  @include focus-ring(#163e8c);
}
```

The mixin keeps a repeated rule consistent. Do not create a mixin for a style used only once unless it clearly improves readability.

## 12. Build only what you need

Start with the full Bootstrap Sass import while learning. Once the project works, you can investigate selective imports or generated utility customization.

The steps are:

1. Confirm the full build compiles.
2. Identify components and utility families the application uses.
3. Remove one unused group at a time.
4. Rebuild and test every page.
5. Check for missing styles and JavaScript-dependent components.

Do not remove a Sass import based only on a class name. A component may depend on shared styles from another file.

## 13. Common Sass problems

### Override has no effect

Check whether the variable is declared before the framework imports its defaults. Then confirm the generated CSS was rebuilt and the browser loads the new output.

### Sass import cannot be found

Check the file path, package installation, current working directory, and the compiler's load paths.

### The page still uses the old style

Confirm the correct output file is linked, the build succeeded, and the browser did not cache an older file.

### Selective imports fail to compile

A component may require functions, variables, maps, or mixins that were not imported. Start from the framework entry point and retain its required setup.

### A changed theme color has poor contrast

Check button text, links, alerts, badges, borders, and focus indicators. A Sass build can create new combinations, but it does not guarantee they are readable.

## 14. Exercises with solutions

### Exercise 1: Source or output?

Which file should you edit: `custom.scss` or the generated `custom.css`?

**Solution:** Edit `custom.scss`. Rebuild the CSS output afterward. Direct edits to generated CSS can be overwritten.

### Exercise 2: Correct override order

Should a Bootstrap Sass variable override appear before or after the framework variable defaults are imported?

**Solution:** Before the defaults are imported, after required functions if the release's setup requires them first.

### Exercise 3: Browser or compiler?

Can the browser load a Sass file directly as its stylesheet?

**Solution:** No. The Sass source must be compiled to CSS, and the page loads the resulting CSS file.

### Exercise 4: Choose CSS or Sass

You need one unique border style for a single project card. Is Sass required?

**Solution:** No. A small scoped CSS rule is simpler. Sass is useful for build-time framework configuration or reusable compile-time patterns.

### Exercise 5: Diagnose a stale color

You changed `$primary`, but the browser still shows the old color. Name three checks.

**Solution:** Confirm the override comes before Bootstrap's defaults, rerun the Sass build, and verify the page loads the generated CSS file that was just created.

## 15. Solved coding challenge: compile a custom primary theme

### Challenge

Install Sass and Bootstrap, define a custom primary color and border radius before the Bootstrap Sass source, compile one CSS file, and load it from the page.

### Solution

Install dependencies:

```sh
npm install bootstrap@5
npm install --save-dev sass
```

Add a build command to `package.json`:

```json
{
  "scripts": {
    "build:css": "sass scss/custom.scss css/custom.css"
  }
}
```

Create `scss/custom.scss`:

```scss
@import "../node_modules/bootstrap/scss/functions";

$primary: #145c4f;
$border-radius: 0.75rem;

@import "../node_modules/bootstrap/scss/bootstrap";
```

Compile and load the result:

```sh
npm run build:css
```

```html
<link rel="stylesheet" href="css/custom.css">
```

The variables are set before Bootstrap consumes its defaults. The browser receives the compiled CSS, not the Sass source.

### How to verify it

- Confirm the package install completed successfully.
- Confirm the Sass command creates `css/custom.css`.
- Confirm the page loads that generated file.
- Inspect a primary button and a rounded component.
- Check color contrast for text and focus states.
- Keep the Sass and generated CSS version aligned with the project's Bootstrap package.

## Chapter checkpoint

You are ready for Chapter 024 if you can explain the Sass compile step, place variable overrides before framework defaults, and tell when ordinary CSS is simpler than Sass.

## Quick recap

- Sass is compiled into CSS before the browser uses it.
- Sass variables are build-time values; CSS custom properties are runtime values.
- Bootstrap Sass overrides must appear in the correct version-specific import order.
- Keep custom source in `.scss` files and regenerate output after changes.
- Start with a full import before attempting selective component imports.
- Test generated styles, theme contrast, and JavaScript-dependent components after customization.

## References

- [Bootstrap Sass customization](https://getbootstrap.com/docs/5.3/customize/sass/)
