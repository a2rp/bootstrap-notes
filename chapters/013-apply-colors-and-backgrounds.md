# Chapter 013: Apply Colors and Backgrounds

## What you will learn

You will apply text and background color utilities, choose semantic colors that communicate status, use subtle background treatments, and check contrast so content remains readable.

## 1. Color supports meaning and hierarchy

Color can help people identify an action, status, or content group. It should support clear text rather than replace it.

For example, a success message should state what happened:

```html
<div class="alert alert-success" role="status">
  Your account settings were saved.
</div>
```

The green treatment helps signal success. The words explain the result. If the color is removed or cannot be perceived, the message still makes sense.

## 2. Use text color utilities

Bootstrap provides utility classes for common theme colors:

```html
<p class="text-primary">Primary text</p>
<p class="text-success">Success text</p>
<p class="text-danger">Error</p>
<p class="text-warning">Warning text</p>
<p class="text-muted">Secondary text</p>
```

These colors come from the loaded version and its theme configuration. Do not assume every theme shade has enough contrast on every background. Check the actual foreground and background combination.

Use color to support meaning, but include a label or icon when status matters:

```html
<p class="text-danger">
  <strong>Error:</strong> Enter a valid email address.
</p>
```

## 3. Set background colors

Background utilities can create visual regions:

```html
<section class="bg-light p-4">A light content panel</section>
<section class="bg-primary text-white p-4">A primary banner</section>
<section class="bg-dark text-white p-4">A dark section</section>
```

When a background is dark, choose a readable foreground color. Do not add a background class and assume the default text color will always contrast with it.

For a color panel that should also communicate a status, use the appropriate component pattern when it fits:

```html
<div class="alert alert-warning" role="alert">
  Your draft has not been submitted.
</div>
```

## 4. Combine text and background colors deliberately

The `text-bg-*` helper can select a contrasting foreground color for a background utility in supported versions:

```html
<span class="badge text-bg-primary">New</span>
<span class="badge text-bg-success">Complete</span>
```

Always verify the result in the project's actual version and theme. A helper can choose a default foreground, but custom theme colors or changed variables may affect contrast.

For a plain background and explicit text color:

```html
<div class="bg-dark text-white p-3">
  <h2>Evening study session</h2>
  <p class="mb-0">Review one solved example at a time.</p>
</div>
```

## 5. Use semantic color names consistently

Theme colors often include names such as primary, secondary, success, danger, warning, info, light, and dark. Treat them as roles in a theme, not as exact color values.

Example mapping:

| Role | Example use |
| --- | --- |
| Primary | Main action or selected item. |
| Secondary | Supporting action or less prominent content. |
| Success | A completed or successful result. |
| Danger | A destructive action or serious error. |
| Warning | A caution that needs attention. |
| Info | Supporting information. |
| Light or dark | Neutral surface and foreground treatments. |

The best design uses these roles consistently. If every button uses a different color without a reason, users cannot learn what each color means.

## 6. Check color contrast

Text must be distinguishable from its background. Thin text, small text, and muted colors are especially easy to make too faint.

When checking a color pair:

1. Identify the text color and its actual background.
2. Check normal, hover, focus, disabled, and error states.
3. Test the combination in a contrast checker or accessibility inspection tool.
4. Do not assume a color passes because it looks clear on your monitor.
5. Avoid communicating status through color alone.

Example of a weak message:

```html
<p class="text-danger">Error</p>
```

This red dot does not explain what happened. A clearer version uses a text label:

```html
<p class="text-danger">Error</p>
```

## 7. Add subtle backgrounds for grouping

Backgrounds can visually group related information:

```html
<section class="bg-light p-4 rounded">
  <h2>Practice task</h2>
  <p class="mb-0">Create a two-column page layout.</p>
</section>
```

Use a border or spacing as well when the boundary needs to be clear. Do not use background color as the only clue that items belong together if the relationship is important.

Card example:

```html
<article class="card bg-light">
  <div class="card-body">
    <h2 class="card-title">Layout practice</h2>
    <p class="card-text">Build a responsive row and two columns.</p>
  </div>
</article>
```

## 8. Use opacity with care

Opacity utilities can fade an element:

```html
<div class="opacity-50">Less prominent content</div>
```

Opacity affects the entire element, including its text and children. It can reduce readability and contrast. If only the background should be translucent, use a background color with alpha support or a separate background layer rather than fading the whole content block.

Do not make essential instructions faint just to create hierarchy. Use font weight, spacing, or a different surface color when those choices preserve readability better.

## 9. Add gradients when the design benefits

Gradient utilities can create a transition between colors in supported Bootstrap versions:

```html
<header class="bg-primary bg-gradient text-white p-4">
  <h1>Course highlights</h1>
</header>
```

The gradient modifies the appearance of the background color. Keep text readable across the entire gradient. A gradient is decorative and should not carry information by itself.

For a custom gradient, use your own stylesheet:

```css
.course-banner {
  color: white;
  background: linear-gradient(120deg, #17324d, #287b78);
}
```

```html
<header class="course-banner p-4 rounded-3">
  <h1>Learn at your own pace</h1>
</header>
```

## 10. Use theme variables for repeated colors

For a project with repeated brand colors, define custom properties in your stylesheet:

```css
:root {
  --course-brand: #176b5b;
  --course-surface: #f3f7f6;
}

.course-heading {
  color: var(--course-brand);
}

.course-panel {
  background-color: var(--course-surface);
}
```

This keeps repeated colors consistent and makes updates easier. Bootstrap also exposes theme variables, but modifying those variables through Sass or CSS depends on the release and how the styles are loaded. Later chapters cover customization.

## 11. Color and interaction states

Interactive controls can have normal, hover, focus, active, and disabled states. The color should not be the only indicator that a control has keyboard focus.

```html
<a class="btn btn-primary" href="lessons.html">Browse lessons</a>
```

Keep the browser or toolkit focus indicator visible. If you customize it, make sure keyboard users can clearly locate the focused control.

For validation, include specific text in addition to color:

```html
<label class="form-label" for="email">Email address</label>
<input class="form-control is-invalid" id="email" type="email" aria-describedby="email-error">
<div class="invalid-feedback" id="email-error">Enter a valid email address.</div>
```

The invalid style reinforces the message, while the text and relationship explain the issue.

## 12. Common color mistakes

### Color is the only status signal

Add text, an icon with an accessible label, or another clear cue.

### Low contrast on a colored background

Check the exact foreground and background pair, including states.

### Using opacity on the whole content block

This fades text and child elements too. Use a translucent surface layer if only the background should fade.

### Overusing the primary color

If every element is primary, the main action no longer stands out. Reserve color roles for meaningful hierarchy.

### Applying color utilities without checking the theme

Theme colors can be customized. Test the actual styles shipped with the project.

## 13. Exercises with solutions

### Exercise 1: Make a status understandable without color

Write a success message that communicates its meaning in text.

**Solution:**

```html
<div class="alert alert-success" role="status">
  Your password was updated successfully.
</div>
```

### Exercise 2: Choose a color role

Which semantic role is appropriate for a message that warns the learner not to close the page before saving?

**Solution:** A warning role is appropriate, with a direct text explanation.

### Exercise 3: Avoid fading text

You want a translucent decorative background behind readable text. Should you apply `opacity-50` to the parent containing both the background and text?

**Solution:** No. That fades the text and child elements too. Use a translucent background color or a separate background layer.

### Exercise 4: Improve an error indicator

Why is a red border alone not enough to explain an invalid field?

**Solution:** Some users may not perceive the color, and the border does not state what needs fixing. Add a text error and connect it to the input.

### Exercise 5: Check a gradient

What should you verify when white text sits on a gradient banner?

**Solution:** Check that the text has sufficient contrast over every part of the gradient, including responsive or changed theme states.

## 14. Solved coding challenge: accessible status panel

### Challenge

Create a panel that announces a successful save. Use a semantic success component, include a clear heading and description, and make sure the message remains understandable without color.

### Solution

```html
<section class="alert alert-success" role="status" aria-labelledby="save-title">
  <h2 class="h5 alert-heading" id="save-title">Changes saved</h2>
  <p class="mb-0">
    Your profile details are up to date. You can continue editing or return to your dashboard.
  </p>
</section>
```

The success color reinforces the status, but the heading says that changes were saved. The description provides context. The status role can announce the update to assistive technology. The content remains meaningful if the color is unavailable.

### How to verify it

- Read only the text and confirm it explains the result.
- Check the contrast of the text against the component background.
- Confirm the message appears at the appropriate time and is not announced repeatedly without need.
- Test the appearance in any customized theme.

## Chapter checkpoint

You are ready for Chapter 014 if you can choose a semantic color role, explain why color alone is not enough for status, and identify why applying opacity to a parent can harm readability.

## Quick recap

- Text and background utilities provide fast theme-based color treatments.
- Use semantic color roles consistently and pair color with clear text.
- Check contrast for actual foreground, background, and interaction states.
- Opacity affects the entire element and its children.
- Gradients are decorative and must retain readable contrast.
- Use custom properties for repeated project colors and test customized themes.

## References

- [Bootstrap colors](https://getbootstrap.com/docs/5.3/utilities/colors/)
