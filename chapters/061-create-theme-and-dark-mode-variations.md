# Chapter 061: Create Theme and Dark Mode Variations

## What you will learn

You will apply Bootstrap color modes, use theme-aware component utilities, create a simple theme switch, and check contrast and consistency across light and dark surfaces.

## 1. What a color mode changes

A color mode changes a coordinated set of colors, such as page background, text, borders, form controls, and component surfaces. Dark mode is not simply a black background. Every component and interactive state needs sufficient contrast and clear focus.

Bootstrap color-mode support depends on the release and build configuration. Check the version in your project before relying on an attribute or utility.

## 2. Apply a dark color mode

In Bootstrap releases that support color modes, a `data-bs-theme` attribute can set the mode for a document or a subtree:

```html
<html lang="en" data-bs-theme="dark">
  <body>
    <main class="container py-4">
      <section class="card">
        <div class="card-body">
          <h1 class="card-title">Dark theme course card</h1>
          <p class="card-text">Theme-aware colors adapt to the active mode.</p>
        </div>
      </section>
    </main>
  </body>
</html>
```

The attribute can also be applied to a component subtree when only one region should use a different mode. Avoid mixing modes without a clear visual reason.

## 3. Use theme-aware colors

Prefer semantic color utilities and CSS variables that adapt to the active mode. A surface such as `bg-body` and text such as `text-body` can follow the current theme in supported versions. Avoid hardcoding black text on every component if the page should support both modes.

When using a custom color, define and test a matching foreground, border, and focus style for each supported mode. Verify disabled, hover, active, and invalid states too.

## 4. Define a small custom theme

Use CSS custom properties for reusable design decisions:

```css
:root {
  --course-accent: #2457c5;
  --course-surface: #f4f6fb;
}

[data-bs-theme="dark"] {
  --course-accent: #a9c3ff;
  --course-surface: #202632;
}

.course-panel {
  color: var(--bs-body-color);
  background-color: var(--course-surface);
  border-color: var(--bs-border-color);
}
```

Bootstrap exposes CSS variables for many theme values in supported releases. Use the variables available to your version and provide contrast that works with your chosen surfaces.

## 5. Add a theme switch

A theme switch should clearly state its current setting and update the mode deliberately:

```html
<label class="form-check form-switch">
  <input class="form-check-input" id="theme-toggle" type="checkbox" role="switch">
  <span class="form-check-label">Use dark theme</span>
</label>

<script>
  const themeToggle = document.getElementById('theme-toggle');
  themeToggle.addEventListener('change', () => {
    document.documentElement.setAttribute(
      'data-bs-theme',
      themeToggle.checked ? 'dark' : 'light'
    );
  });
</script>
```

In a complete application, initialize the control from the current theme, consider the user's system preference, and persist the preference only if that matches the product behavior. Avoid showing a switch state that disagrees with the active theme.

## 6. Respect system preference when appropriate

The browser can report the operating system's preferred color scheme. An application can use that preference as an initial value, then let the user override it. If a user's explicit choice is stored, it should generally take precedence over the system preference. Update the page before showing content where possible to reduce a visible flash between themes.

## 7. Test both modes

- Check body text and small secondary text.
- Check buttons, links, borders, and focus rings.
- Check forms, validation feedback, tables, and code blocks.
- Check images and overlays that assume a light or dark surface.
- Confirm disabled and active states remain distinguishable.
- Test the switch with keyboard and screen reader output.

## 8. Common mistakes

### Dark mode equals inverted colors

Choose intentional surface and text colors rather than blindly reversing every value.

### Hardcoded colors conflict with the theme

Use semantic theme-aware utilities or define custom variables for each mode.

### Switch state does not match the page

Initialize the checkbox from the active theme and update both together.

### Low contrast in one mode

Test text, borders, focus states, and validation colors in every supported mode.

### Preference flashes after load

Apply the initial theme early when the application uses a saved or system preference.

## 9. Exercises with solutions

### Exercise 1: Set the page mode

What attribute can select dark mode in Bootstrap releases with color-mode support?

**Solution:** `data-bs-theme="dark"` on the document or an appropriate subtree.

### Exercise 2: Choose a color strategy

Why should semantic colors be preferred over fixed black text in a theme-aware interface?

**Solution:** Semantic theme values can adapt with the active color mode, while fixed black may have poor contrast on a dark surface.

### Exercise 3: Synchronize a toggle

What should happen when a user checks the dark-theme switch?

**Solution:** Set the theme attribute to dark and keep the switch's checked state aligned with the page.

### Exercise 4: Respect user preference

Which should generally take priority if the user explicitly selected a theme and the system preference differs?

**Solution:** The user's explicit selection.

### Exercise 5: Test custom accents

Which states should be reviewed besides the default button color?

**Solution:** Hover, focus, active, disabled, and any error or selected states in both modes.

## 10. Solved coding challenge: theme-aware panel

### Challenge

Create a panel whose background changes with the color mode, whose text uses a theme-aware variable, and whose accent changes between light and dark modes.

### Solution

```html
<section class="course-panel p-4 border rounded">
  <h2>Weekly goal</h2>
  <p>Complete two lessons this week.</p>
  <button class="btn btn-primary" type="button">View lessons</button>
</section>
```

```css
:root {
  --course-panel-bg: #f3f6ff;
  --course-panel-accent: #214da8;
}

[data-bs-theme="dark"] {
  --course-panel-bg: #1e2736;
  --course-panel-accent: #a9c3ff;
}

.course-panel {
  color: var(--bs-body-color);
  background: var(--course-panel-bg);
  border-color: var(--bs-border-color);
}

.course-panel h2 {
  color: var(--course-panel-accent);
}
```

The component uses CSS variables for custom colors and Bootstrap variables for body text and borders. Test that the heading and button remain legible in both modes.

### Verification checklist

- Toggle the document's theme attribute between light and dark.
- Confirm the panel background, text, border, and accent update.
- Check button hover, focus, disabled, and active states.
- Verify the theme switch label and checked state match the active mode.

## Chapter checkpoint

You are ready to continue when you can apply a color mode, define theme-aware custom values, and verify contrast and control states in both modes.

## Quick recap

- A color mode changes coordinated surface and text values.
- `data-bs-theme` is available in Bootstrap releases with color-mode support.
- Use semantic variables and test custom color combinations.
- Keep the theme switch state synchronized with the page.
- Test every interactive state in each supported mode.

## References

- [Bootstrap color modes](https://getbootstrap.com/docs/5.3/customize/color-modes/)
