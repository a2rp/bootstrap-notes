# Chapter 063: Improve Page Performance and Load Only What You Need

## What you will learn

You will reduce unnecessary CSS, JavaScript, images, and fonts, load assets responsibly, and measure page performance before and after changes.

## 1. Performance is part of user experience

A page that takes too long to load or respond can be difficult to use, especially on a slow connection or a low-powered device. Start by measuring the page and identifying the largest costs. Do not remove useful features based on guesses.

## 2. Load only the Bootstrap assets you need

For a simple site, a compiled Bootstrap stylesheet may be enough. Add the JavaScript bundle only if the page uses interactive plugins. If the project uses Sass or a module build, include only the components and utilities needed, while preserving dependencies and styles used by the markup.

Removing unused CSS is risky if class names are generated dynamically. Configure build tools with the full set of template and script files so required classes are retained. Test every page after purging or tree-shaking styles.

## 3. Avoid duplicate and conflicting assets

- Do not load multiple Bootstrap versions on the same page.
- Do not include both a full bundle and separate plugin files unnecessarily.
- Avoid repeating stylesheets in nested layouts.
- Remove duplicate icon fonts or libraries.
- Keep custom overrides organized so unused rules can be identified.

## 4. Optimize images

Images often account for a large share of page bytes. Resize images close to their rendered dimensions, compress them appropriately, and use modern formats where supported with a fallback strategy. Add `width` and `height` so space can be reserved. Lazy load images that are below the fold, but do not delay the main image that should appear immediately.

Use responsive image sources when different screens need different file sizes. Always keep meaningful alternative text or empty alt for decorative images.

## 5. Load JavaScript responsibly

Load scripts with appropriate `defer` or module behavior so page parsing is not blocked unnecessarily. Ensure code runs only after required elements exist. Avoid initializing plugins repeatedly and avoid loading JavaScript for components a page never uses.

Do not remove the Bootstrap bundle when active components depend on it. Verify that dropdowns, modals, and other plugins still work after optimization.

## 6. Reduce font and CSS overhead

Use a small number of font families and weights. Subset large font files when the build supports it. Avoid large inline CSS blocks that duplicate an existing stylesheet. Keep critical first-screen styling available without making the rest of the page unnecessarily large.

If using Sass, compile production CSS and review the output size. Do not assume that writing fewer Sass lines automatically produces a smaller file.

## 7. Cache and compress production assets

Use the hosting platform's supported compression and caching configuration. Version or fingerprint built assets so browsers can cache them safely while new releases invalidate old files. Keep private or personalized responses from being cached publicly.

These deployment settings depend on the server and hosting environment, so test the actual production response.

## 8. Measure and improve iteratively

Record a baseline before changing the page. Measure initial load, layout shift, and interaction responsiveness using browser performance tools or an automated audit. Test on a throttled connection and a smaller device profile. Change one category at a time, then compare results.

Prioritize issues that affect real user tasks. A few milliseconds saved in a noncritical feature may matter less than a large hero image or blocking script.

## 9. Common mistakes

### Removing CSS without checking dynamic classes

Build tools may fail to see classes created by JavaScript. Preserve them explicitly and test all pages.

### Loading plugins that are never used

Include the JavaScript needed for the current page's interactions only.

### Lazy loading the main visual

The primary above-the-fold image should not be delayed without a strong reason.

### Optimizing without a baseline

Measure before and after. Otherwise it is difficult to know whether a change helped.

### Caching personalized data publicly

Cache policy must protect private content and vary according to the application's data.

## 10. Exercises with solutions

### Exercise 1: Select JavaScript assets

A page uses only Bootstrap grid and typography. Does it need the Bootstrap JavaScript bundle?

**Solution:** Usually not, because it uses no interactive Bootstrap plugin.

### Exercise 2: Find a likely large asset

What should you inspect first if a page transfers many megabytes before rendering?

**Solution:** Inspect image sizes and other large network assets, then optimize the largest contributors.

### Exercise 3: Preserve generated classes

Why can CSS purging break a page with classes assembled dynamically in JavaScript?

**Solution:** The build scanner may not recognize dynamically constructed class names and can remove their styles.

### Exercise 4: Choose what to lazy load

Should a below-the-fold gallery image be lazy loaded?

**Solution:** Often yes. Keep the important first-screen image available promptly.

### Exercise 5: Evaluate a performance change

What two measurements should be compared around an optimization?

**Solution:** A baseline before the change and a result after it, using the same page and test conditions.

## 11. Solved coding challenge: performance review plan

### Challenge

Create a practical plan for reducing the transfer and runtime cost of a Bootstrap landing page without breaking its behavior.

### Solution

1. Record a page-load and interaction baseline.
2. Inspect the network panel and identify the largest assets.
3. Resize and compress images, add dimensions, and lazy load below-the-fold media.
4. Remove duplicate stylesheets and include JavaScript only for used plugins.
5. If purging CSS, scan all templates and scripts and preserve dynamic classes.
6. Build production assets and compare size and performance to the baseline.
7. Test navigation, forms, dropdowns, modals, and responsive states.
8. Check the actual production server's compression and cache behavior.

This plan measures first, changes the largest contributors, and verifies both performance and functionality.

### Verification checklist

- Compare asset sizes before and after.
- Confirm required styles and plugins remain present.
- Check all interactive components after bundling.
- Test with slow network and small viewport settings.
- Review cache headers without exposing private responses.

## Chapter checkpoint

You are ready to continue when you can identify the assets a page needs and measure whether an optimization helped without breaking functionality.

## Quick recap

- Measure before optimizing.
- Include only the CSS and JavaScript needed for the page.
- Optimize images and fonts, and load offscreen media responsibly.
- Preserve classes used dynamically.
- Verify production caching and repeat functional tests.

## References

- [Bootstrap download options](https://getbootstrap.com/docs/5.3/getting-started/download/)
