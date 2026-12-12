# Chapter 065: Debug Common Layout and Component Problems

## What you will learn

You will inspect layout problems systematically, debug inactive Bootstrap components, check the cascade and asset loading, and create a small reproducible test case.

## 1. Describe the problem before changing code

Write down what you expected, what actually happened, and where it happens. Include the viewport size, browser, component, and steps to reproduce. A precise report helps identify whether the issue is layout, styling, JavaScript, content, or a browser difference.

Change one thing at a time. Randomly adding classes or `!important` makes the underlying problem harder to find.

## 2. Inspect the rendered element

Use browser developer tools to inspect the element and its computed styles. Check which rule supplies the final property, whether another selector overrides it, and whether a parent sets width, overflow, position, or display.

For a grid issue, inspect the container, row, columns, gutters, and computed widths. For a stacking issue, inspect positioning contexts and z-index values on relevant ancestors.

## 3. Check the cascade and stylesheet order

Bootstrap styles should load before intentional custom overrides. If a custom declaration does not apply, inspect selector specificity, source order, media queries, and whether the stylesheet loaded successfully.

Prefer a targeted custom class over a broad selector. Avoid escalating specificity repeatedly. Use `!important` only when there is a deliberate reason and the value cannot be handled cleanly another way.

## 4. Debug an inactive interactive component

If a dropdown, modal, collapse, or tab looks correct but does not work:

1. Confirm the Bootstrap JavaScript bundle is loaded.
2. Confirm CSS and JavaScript versions are compatible.
3. Check the browser console for errors.
4. Verify data attributes use the correct `data-bs-` names.
5. Check target selectors and unique IDs.
6. Confirm initialization runs after the elements exist.
7. Ensure no other script cancels or replaces the interaction.

## 5. Debug layout overflow

When the page scrolls horizontally, inspect large images, fixed-width children, long unbroken strings, negative margins, and wide tables. Find the element extending beyond the viewport before changing the parent. Use responsive images, wrapping, a responsive table wrapper, or a more suitable grid width.

Avoid adding `overflow: hidden` to the whole page as a quick fix. It can clip content, focus rings, and menus without resolving the cause.

## 6. Debug missing or unexpected styles

- Check the network panel for failed CSS or JavaScript requests.
- Confirm the built file contains the class or component styles.
- Check that the class name is spelled correctly.
- Verify a CSS purge step did not remove a dynamically generated class.
- Confirm the custom stylesheet loads after Bootstrap when it overrides it.
- Check whether a media query is active at the current viewport.

## 7. Use the console and network tools

JavaScript errors can stop later setup code. Read the first relevant error and inspect the file and line. Check network responses for missing files, incorrect content types, or stale assets. Clear cache only when stale caching is suspected, then repeat the exact steps.

Do not paste secrets or private user data into public diagnostics. Use a small sanitized reproduction instead.

## 8. Make a minimal reproduction

Create a small page that contains only the failing component and the styles or scripts needed to reproduce it. Remove unrelated code one piece at a time. A minimal reproduction makes it easier to see whether the issue comes from markup, a Bootstrap version, custom CSS, or application logic.

## 9. Common mistakes

### Adding `!important` immediately

First inspect the cascade, specificity, and stylesheet order.

### Hiding overflow without finding its source

Find the oversized child and fix its sizing or wrapping behavior.

### Debugging only the visual output

Check console errors, network requests, keyboard behavior, and component state.

### IDs duplicated across components

Use unique IDs so triggers target the intended elements.

### Changing many things at once

Make one testable change and observe its effect.

## 10. Exercises with solutions

### Exercise 1: Find the active style

Where can you see which CSS declaration wins for an element?

**Solution:** Inspect the computed styles in browser developer tools and trace the winning rule to its selector and stylesheet.

### Exercise 2: Diagnose a modal that does not open

Name three checks before rewriting the modal markup.

**Solution:** Confirm the JavaScript bundle loads, verify the target ID and selector, and check the console for errors. Also verify the toggle attribute and version compatibility.

### Exercise 3: Diagnose horizontal scroll

Name three possible causes of page-wide horizontal overflow.

**Solution:** A fixed-width image, an unbroken long string, or a wide table without a responsive wrapper. Fixed-width children and negative margins are also possible.

### Exercise 4: Fix a custom rule that loses

What should you inspect before increasing selector specificity?

**Solution:** Check stylesheet order, active media queries, selector specificity, and whether the file loaded.

### Exercise 5: Reduce a bug report

What is a minimal reproduction?

**Solution:** A small page containing only the markup, styles, and scripts needed to reproduce the problem.

## 11. Solved coding challenge: debug a collapsed menu

### Challenge

A navbar toggler is visible, but clicking it does not open the menu. Write a diagnostic sequence that identifies common causes without blindly changing layout styles.

### Solution

1. Check the console for JavaScript errors.
2. Confirm the Bootstrap bundle loaded successfully and matches the CSS version.
3. Confirm the button uses `data-bs-toggle="collapse"`.
4. Confirm the button target matches the menu ID exactly.
5. Search for duplicate IDs.
6. Check that the script runs after the markup is available.
7. Test the minimal navbar without unrelated application scripts.
8. If it still fails, inspect whether another handler prevents the event or changes the DOM.

This sequence checks runtime setup and relationships before touching the responsive layout.

### Verification checklist

- Reproduce the failure consistently.
- Record viewport and browser.
- Inspect console and network errors.
- Change one cause at a time.
- Confirm the fix at both narrow and wide widths.

## Chapter checkpoint

You are ready to continue when you can isolate a Bootstrap issue, inspect the browser evidence, and verify one targeted fix.

## Quick recap

- State expected and actual behavior before editing.
- Inspect computed styles, script errors, network requests, and selectors.
- Check the bundle, version, data attributes, and IDs for inactive plugins.
- Find the real source of overflow rather than clipping it.
- Reduce complex failures to a minimal reproduction.

## References

- [Bootstrap getting started](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
