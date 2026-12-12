# Chapter 022: Customize Bootstrap with CSS

## What you will learn

You will add project-specific styles without editing dependency files, understand the cascade and specificity, create reusable component classes, customize responsive details, and debug why a CSS override is not taking effect.

## 1. Keep custom CSS in your project

Bootstrap provides defaults. Your project can add its own stylesheet for brand colors, unique layouts, and component details.

```text
project/
  css/
    styles.css       Your CSS
  node_modules/      Installed dependencies
```

Do not edit CSS files inside `node_modules`. A package install can replace them. Keep custom rules in your own stylesheet or customize Sass source through a repeatable build process.

## 2. Load stylesheets in a useful order

Load Bootstrap first and your project stylesheet after it:

```html
<head>
  <!-- Bootstrap stylesheet loaded here -->
  <link rel="stylesheet" href="css/styles.css">
</head>
```

When two selectors have equal specificity and are in the same cascade layer, the later rule generally wins. But source order is only one part of the cascade. Origin, importance, cascade layers, specificity, and scope can also decide which declaration applies.

## 3. Create a project class instead of rewriting every default

Give a component a class that describes its role:

```html
<article class="card lesson-card">
  <div class="card-body">
    <h2 class="card-title">Grid foundations</h2>
    <p class="card-text">Learn to build a responsive layout.</p>
  </div>
</article>
```

```css
.lesson-card {
  border-color: #c8d8d3;
  border-radius: 0.75rem;
}

.lesson-card .card-title {
  color: #145c4f;
}
```

The base card classes provide common component behavior. The project class adds a course-specific appearance. This keeps the customization local and easier to understand.

## 4. Understand the cascade

The cascade decides which CSS declaration wins when several rules set the same property. A simple debugging process is:

1. Confirm the stylesheet loaded.
2. Confirm the selector matches the element.
3. Find the property in browser developer tools.
4. Check whether the rule is crossed out or overridden.
5. Compare the winning rule's source, layer, importance, specificity, and order.

Example:

```css
.btn {
  background-color: navy;
}

.lesson-page .btn {
  background-color: darkgreen;
}
```

The second selector is more specific because it includes two class selectors. It can win even if its stylesheet was loaded earlier, depending on cascade layers and importance. Avoid solving every conflict by making selectors longer and longer.

## 5. Learn basic specificity

Specificity ranks selector strength. A rough beginner guide:

- Type selectors such as `button` are low specificity.
- Class, attribute, and pseudo-class selectors such as `.lesson-card` are stronger.
- ID selectors such as `#main-action` are stronger still.
- Inline styles and `!important` can override normal rules but make maintenance harder.

Prefer class selectors for reusable styles. Avoid using IDs for styling when the component may be reused.

## 6. Avoid `!important` as a shortcut

This may appear to fix a conflict:

```css
.lesson-card {
  margin-top: 2rem !important;
}
```

But future rules now need to compete with another important declaration. Before using `!important`:

- Check if a utility class is already setting the value.
- Check selector specificity and source order.
- Check whether the Bootstrap rule uses an important declaration.
- Scope the custom rule to the component.
- Remove contradictory classes.

Use `!important` only when there is a clear reason, such as a narrowly scoped utility override where the project convention requires it.

## 7. Customize colors with CSS variables

Use custom properties for repeated brand values:

```css
:root {
  --course-brand: #145c4f;
  --course-surface: #f4f8f6;
}

.course-heading {
  color: var(--course-brand);
}

.course-panel {
  background-color: var(--course-surface);
}
```

This creates one source of truth. If the project has a theme switch, the values can be redefined under a theme selector. Chapter 021 covers this approach in more detail.

## 8. Scope styles to avoid accidental changes

Avoid broad rules that affect every element of a type:

```css
button {
  border-radius: 2rem;
}
```

This may change every button in the application, including form controls and plugin-generated controls. Scope the style to the intended component:

```css
.course-page .lesson-action {
  border-radius: 2rem;
}
```

```html
<button class="btn btn-primary lesson-action" type="button">Start lesson</button>
```

Scoped styles reduce surprises in unrelated parts of the app.

## 9. Customize responsive behavior

Use Bootstrap responsive utilities for common changes and custom media queries for project-specific rules:

```css
.course-intro {
  max-width: 42rem;
}

@media (min-width: 992px) {
  .course-intro {
    max-width: 50rem;
  }
}
```

Choose the threshold based on where the content needs a change. If Bootstrap breakpoints are customized, make the custom CSS threshold match the project configuration.

Example HTML:

```html
<section class="container">
  <div class="course-intro">
    <h1>Build a responsive page</h1>
    <p>Keep long text at a comfortable measure.</p>
  </div>
</section>
```

## 10. Customize component states

Interactive elements have different states, including hover, focus, active, and disabled. Customize them without removing important feedback:

```css
.lesson-action:hover {
  filter: brightness(0.92);
}

.lesson-action:focus-visible {
  outline: 3px solid #163e8c;
  outline-offset: 3px;
}
```

Always preserve visible keyboard focus. Test each state against the actual background and theme.

## 11. Use Sass when customization is global

CSS is useful for local additions and overrides. Sass is useful when changing Bootstrap's source variables, configuring generated utilities, or compiling a design system with a different theme. Sass changes require a build step.

Use CSS for:

- A unique page component.
- A small brand detail.
- A scoped responsive adjustment.
- Runtime theme values stored as custom properties.

Use Sass when:

- Bootstrap variables must be set before its source is compiled.
- The project needs to generate a customized set of utilities.
- Many components share a design system configuration.

The Sass chapter covers the build setup and variable ordering.

## 12. Debug an override step by step

Suppose a button remains blue when your custom CSS requests green:

1. Open developer tools and select the button.
2. Confirm `styles.css` appears in the loaded stylesheets.
3. Search the Styles panel for `background-color`.
4. Check whether your rule matches the element.
5. Check the rule that wins and why.
6. Remove conflicting utility classes or adjust the intended selector.
7. Reload and test hover, focus, and disabled states.

Example conflicting markup:

```html
<button class="btn btn-primary custom-green" type="button">Continue</button>
```

The `btn-primary` class sets a background, while `custom-green` may also set one. If your custom rule loses, inspect the cascade before adding `!important`.

## 13. Common customization mistakes

### Editing a dependency file

Keep project changes in your own stylesheet or Sass source.

### Writing a very broad selector

Scope the rule to the component or page that needs it.

### Using an ID selector to win specificity

It can make later overrides harder. Prefer a clear component class and remove conflicting rules.

### Changing a control's appearance without its states

Check hover, focus, active, disabled, validation, and dark-mode states.

### Overriding every default

Begin with Bootstrap defaults and change only what the project needs. This keeps maintenance simpler.

## 14. Exercises with solutions

### Exercise 1: Choose the file to edit

Where should a project-specific card border rule live: inside `node_modules` or the project's stylesheet?

**Solution:** Put it in the project's stylesheet so dependency updates do not overwrite it.

### Exercise 2: Equal specificity

If two normal rules have the same specificity and are in the same cascade layer, what usually determines the winner?

**Solution:** The later declaration in source order usually wins.

### Exercise 3: Avoid a broad selector

You need to round only the course action buttons. Should you style all `button` elements or add a course-specific class?

**Solution:** Add a course-specific class and scope the rule to that class.

### Exercise 4: Diagnose a rule that does not apply

Name three checks when a custom CSS rule appears ineffective.

**Solution:** Check that the stylesheet loaded, the selector matches the element, and another rule is not winning due to specificity, importance, layer, or order.

### Exercise 5: Preserve keyboard feedback

What should be checked after customizing a button's focus appearance?

**Solution:** Confirm keyboard focus remains clearly visible with sufficient contrast and is not clipped by a parent.

## 15. Solved coding challenge: brand a lesson card

### Challenge

Create a card with a project-specific accent, brand-colored title, and a link styled as a button. Keep custom rules scoped to this card and preserve a visible keyboard focus outline.

### Solution

```html
<article class="card lesson-card">
  <div class="card-body">
    <h2 class="h5 card-title">Accessible forms</h2>
    <p class="card-text">Build labels, controls, and useful feedback.</p>
    <a class="btn btn-primary lesson-card__action" href="forms.html">Study forms</a>
  </div>
</article>
```

```css
:root {
  --lesson-accent: #145c4f;
}

.lesson-card {
  border-top: 0.25rem solid var(--lesson-accent);
}

.lesson-card .card-title {
  color: var(--lesson-accent);
}

.lesson-card__action:focus-visible {
  outline: 3px solid #163e8c;
  outline-offset: 3px;
}
```

The custom class scopes the accent to lesson cards. The title uses the shared token. The link remains a link because it navigates. The keyboard focus outline remains visible.

### How to verify it

- Change the token once and confirm both card accents update.
- Confirm unrelated cards are not affected.
- Tab to the action and inspect its focus indicator.
- Check the component at narrow and wide widths.

## Chapter checkpoint

You are ready for Chapter 023 if you can explain why custom CSS should be scoped, describe the cascade checks for an override, and distinguish local CSS additions from global Sass configuration.

## Quick recap

- Keep custom rules in project files, not in installed dependencies.
- Load your stylesheet after Bootstrap, but remember that order is only one part of the cascade.
- Scope styles with reusable component classes.
- Use CSS variables for repeated theme values.
- Inspect specificity and winning declarations before reaching for `!important`.
- Preserve keyboard focus and test every interactive state after customization.

## References

- [Bootstrap customization overview](https://getbootstrap.com/docs/5.3/customize/overview/)
