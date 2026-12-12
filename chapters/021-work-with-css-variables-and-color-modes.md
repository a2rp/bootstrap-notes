# Chapter 021: Work with CSS Variables and Color Modes

## What you will learn

You will define and use CSS custom properties, understand inheritance and fallbacks, create a small set of design tokens, and organize light and dark color values without scattering hex codes throughout a stylesheet.

## 1. What is a CSS custom property?

A CSS custom property, often called a CSS variable, stores a value under a reusable name. Its name begins with two hyphens:

```css
:root {
  --brand-color: #176b5b;
}

.page-title {
  color: var(--brand-color);
}
```

The `:root` selector makes the property available across the document. The `var()` function reads the property's value.

If the brand color changes, update it once instead of searching for the same color in many rules.

## 2. Use fallbacks

The `var()` function can include a fallback value:

```css
.notice {
  color: var(--notice-text, #1f2937);
}
```

If `--notice-text` is not defined, the browser uses the fallback color. A fallback is helpful for optional theme properties, but it does not replace checking that the intended variable exists in the current theme.

## 3. Custom properties inherit

Custom properties inherit from parent elements unless a more specific element defines a value. This makes scoped themes possible:

```css
:root {
  --surface: #ffffff;
  --text: #202124;
}

.dark-panel {
  --surface: #202124;
  --text: #ffffff;
}

.theme-panel {
  color: var(--text);
  background: var(--surface);
}
```

```html
<section class="theme-panel">Light surface by default</section>
<section class="dark-panel theme-panel">Dark surface in this region</section>
```

The second section overrides the variables on the element and its descendants. This is one way to theme a component without changing the entire page.

## 4. Create design tokens

Design tokens are named values for repeated design choices, such as brand colors, surfaces, spacing, radii, and shadows.

```css
:root {
  --color-brand: #176b5b;
  --color-text: #202124;
  --color-surface: #ffffff;
  --color-surface-muted: #f3f7f6;
  --space-card: 1.25rem;
  --radius-card: 0.75rem;
}

.course-card {
  color: var(--color-text);
  background: var(--color-surface);
  border-radius: var(--radius-card);
  padding: var(--space-card);
}

.course-card a {
  color: var(--color-brand);
}
```

Token names should describe their role, not only their raw value. `--color-brand` is easier to understand than `--dark-green` if the brand shade later changes.

## 5. Scope variables to a component

Variables can be local to a component:

```css
.button-primary {
  --button-bg: #176b5b;
  --button-text: #ffffff;
  background-color: var(--button-bg);
  color: var(--button-text);
}

.button-primary:hover {
  --button-bg: #125447;
}
```

Changing a variable in a state selector updates only the value in that component context. This can be easier to maintain than duplicating all declarations in each state.

Bootstrap itself may expose CSS custom properties for some components and themes. The exact variable names are version-specific. Inspect the styles shipped by the project before relying on a particular built-in variable.

## 6. Bootstrap CSS variables and theme values

Modern Bootstrap releases expose CSS custom properties in many component contexts. For example, a component may use variables for its text color, background, border, or spacing. Custom properties let the browser use theme values at runtime without recompiling Sass for every small adjustment.

The exact variable names depend on the version. Do not invent a name based on a class label. Inspect the computed styles or the compiled CSS for the installed release.

Use your own project tokens when you want a stable internal naming scheme:

```css
:root {
  --app-brand: #176b5b;
}

.app-link {
  color: var(--app-brand);
}
```

If you decide to map your tokens to framework variables, document that relationship in the project's styles.

## 7. Create a light and dark theme

Define semantic color roles, then assign different values for each theme:

```css
:root,
[data-theme="light"] {
  --page-bg: #ffffff;
  --page-text: #202124;
  --panel-bg: #f3f7f6;
  --link-color: #145c4f;
}

[data-theme="dark"] {
  --page-bg: #171a1c;
  --page-text: #f5f5f5;
  --panel-bg: #252a2d;
  --link-color: #8adbc8;
}

body {
  color: var(--page-text);
  background-color: var(--page-bg);
}

.theme-panel {
  background-color: var(--panel-bg);
}

a {
  color: var(--link-color);
}
```

Apply a theme attribute to the page:

```html
<html lang="en" data-theme="dark">
```

The semantic token names stay the same. Only their values change. This keeps component CSS simpler.

## 8. Use framework color modes when supported

Some Bootstrap releases support color modes that can be selected with an attribute such as `data-bs-theme`. The exact feature and component coverage depends on the version.

Example pattern in a compatible release:

```html
<div data-bs-theme="dark">
  <div class="card">
    <div class="card-body">The card uses a dark color mode.</div>
  </div>
</div>
```

Check the installed version before using a mode attribute. A familiar attribute name in one release may not be recognized by an older release.

When changing a theme, test every surface and state, including form controls, dialogs, dropdowns, links, disabled text, and focus outlines.

## 9. Respect user color preferences

CSS can read a user's operating system preference:

```css
@media (prefers-color-scheme: dark) {
  :root {
    --page-bg: #171a1c;
    --page-text: #f5f5f5;
  }
}
```

This can provide a default theme. A user-controlled theme toggle may also be useful, but it should remember the choice only when the application has a clear persistence strategy. Avoid flashing an unreadable theme during initial page loading.

## 10. Contrast must be checked in every mode

A color pair that is readable in light mode may be weak in dark mode. Check:

- Body text and page background.
- Link color and surface.
- Button text and button background.
- Placeholder text and input background.
- Border and surface.
- Focus indicator and nearby colors.
- Disabled states and error messages.

Do not invert colors mechanically. Choose values that preserve contrast and meaning in each mode.

## 11. CSS variables versus Sass variables

CSS custom properties exist in the browser at runtime and can change by selector, state, or theme. Sass variables are processed during compilation and are not present in the browser unless they are emitted as CSS custom properties.

| CSS custom property | Sass variable |
| --- | --- |
| Can be changed by selector and inherited at runtime | Resolved during Sass compilation |
| Useful for theme switching in the browser | Useful for configuring a compiled design system |
| Written as `--name` and read with `var()` | Written with `$name` in Sass source |
| Visible in computed styles when emitted | Usually absent from the final CSS as a variable |

The Sass customization chapter explains build-time changes. Use the approach that matches when the value needs to change.

## 12. Common mistakes

### Scattering the same hex value everywhere

Use a semantic token so one design decision has one source of truth.

### Choosing token names based only on current color

Names such as `--brand` or `--surface` describe purpose and survive color changes better than `--dark-green`.

### Assuming a Bootstrap variable name exists

Variable names differ by version. Inspect the installed files and computed styles.

### Forgetting dark mode controls and feedback

Cards may look fine while inputs, borders, or error messages become unreadable. Check all components and states.

### Using a custom theme without contrast checks

Theme switching does not guarantee accessible contrast. Test every foreground/background pair.

## 13. Exercises with solutions

### Exercise 1: Define and use a variable

Create a custom property named `--brand` and use it for a link color.

**Solution:**

```css
:root {
  --brand: #176b5b;
}

a {
  color: var(--brand);
}
```

### Exercise 2: Add a fallback

How do you provide a fallback text color if `--text-color` is not defined?

**Solution:**

```css
color: var(--text-color, #202124);
```

### Exercise 3: Scope a variable

Where can you override a custom property so that only one panel and its children use the new value?

**Solution:** Define the custom property on the panel element or one of its ancestors. Descendants inherit that value unless they override it.

### Exercise 4: Runtime or compile time?

Which is better suited to switching a surface color when a user toggles dark mode in the browser: a CSS custom property or a Sass variable?

**Solution:** A CSS custom property is well suited because its value can change at runtime through a theme selector.

### Exercise 5: Check a dark theme

Name three interface elements to inspect after adding a dark theme.

**Solution:** Check body text, links, and form controls. Also inspect borders, alerts, disabled states, and keyboard focus indicators.

## 14. Solved coding challenge: theme-aware study panel

### Challenge

Create a study panel that uses semantic custom properties for text, surface, border, and accent. Provide both light and dark values and write a card that uses the tokens.

### Solution

```css
:root,
[data-theme="light"] {
  color-scheme: light;
  --study-text: #202124;
  --study-surface: #ffffff;
  --study-border: #c9d2d0;
  --study-accent: #145c4f;
}

[data-theme="dark"] {
  color-scheme: dark;
  --study-text: #f4f6f5;
  --study-surface: #202628;
  --study-border: #53615e;
  --study-accent: #8adbc8;
}

.study-panel {
  color: var(--study-text);
  background: var(--study-surface);
  border: 1px solid var(--study-border);
  border-radius: 0.75rem;
  padding: 1.25rem;
}

.study-panel a {
  color: var(--study-accent);
}
```

```html
<section class="study-panel" data-theme="dark" aria-labelledby="panel-title">
  <h2 id="panel-title">Practice task</h2>
  <p>Review the grid chapter and build a two-column example.</p>
  <a href="grid.html">Open the grid lesson</a>
</section>
```

The variables describe semantic roles. The theme attribute selects the dark values for the panel and its descendants. In a real application, ensure the selector scope matches where the theme is applied and test all resulting color pairs.

### How to verify it

- Change the theme attribute and confirm the panel updates.
- Check that text, link, border, and background remain distinguishable.
- Confirm form controls and focus outlines also have theme-aware styles if present.
- Confirm the theme does not rely on color alone to communicate state.

## Chapter checkpoint

You are ready for Chapter 022 if you can define a reusable CSS custom property, explain inheritance, and describe the difference between runtime CSS variables and compile-time Sass variables.

## Quick recap

- CSS custom properties store reusable values and are read with `var()`.
- Custom properties inherit and can be scoped to a component or theme.
- Semantic design tokens make themes easier to maintain.
- Light and dark themes need contrast checks for every component and state.
- Framework variable names and color mode support depend on the installed version.
- CSS variables change at runtime; Sass variables are resolved during compilation.

## References

- [Bootstrap CSS variables](https://getbootstrap.com/docs/5.3/customize/css-variables/)
