# Chapter 064: Test Responsive Layouts Across Viewports

## What you will learn

You will create a responsive test matrix, check Bootstrap layouts at meaningful widths, test real content and interactions, and distinguish a breakpoint problem from a general layout problem.

## 1. Why responsive testing matters

A responsive layout adapts to available space, but it can still fail with long text, large images, zoom, keyboard navigation, or touch. A layout that looks correct at one desktop width may overflow or become difficult to use on a phone.

Test the complete task, not only the page appearance.

## 2. Choose test widths around breakpoints

Bootstrap uses breakpoint values to apply responsive classes. Test just below and just above breakpoints used by the page, as well as a narrow phone, a typical tablet, and a wide desktop. The exact breakpoint values depend on the version and customization used by the project.

Example test set:

| Scenario | What to check |
| --- | --- |
| Narrow phone | Single-column flow, no horizontal page overflow |
| Large phone | Navigation and buttons fit without collisions |
| Tablet portrait | Grid transitions and card widths |
| Tablet landscape | Navigation and multi-column density |
| Desktop | Content width, whitespace, and line length |
| Zoomed view | Reflow, readable text, reachable controls |

Use actual viewport measurements rather than relying only on device names.

## 3. Inspect layout at multiple widths

Use browser responsive tools to change viewport size and inspect the layout. Check containers, grid columns, gutters, sticky headers, fixed panels, and overlays. Look for horizontal scroll on the whole page, clipped content, and controls that overlap.

Do not fix every issue by adding another breakpoint. Often a flexible width, wrapping, or simpler content arrangement is enough.

## 4. Test realistic content

Use long names, translated labels, large numbers, empty states, and validation messages. A component that fits with short sample text may overflow with real data. Test images with different aspect ratios and tables with many columns.

Avoid using only placeholder copy with identical text lengths. Varied content reveals more layout problems.

## 5. Test interactions at each width

- Open the navbar and dropdowns on a phone-width viewport.
- Use modals and offcanvas panels with small screens and zoom.
- Submit forms and inspect error feedback.
- Check carousel controls and captions.
- Confirm buttons remain reachable and large enough to use.
- Test keyboard flow as well as touch and pointer input.

## 6. Test accessibility and browser differences

Check keyboard focus, labels, landmarks, current states, and dynamic announcements. Test more than one browser engine when the audience requires it. Check system text scaling, reduced motion, and light or dark themes if supported.

Device emulation is useful but cannot fully replace testing on a real phone or tablet. Touch, font rendering, viewport behavior, and browser chrome can differ.

## 7. Build a repeatable checklist

Record the page, viewport, browser, content state, and issue found. Keep a short repeatable test plan for each project. Re-run it after changing breakpoints, layout CSS, navigation, forms, or JavaScript behavior.

## 8. Common mistakes

### Testing only one desktop width

Include narrow widths and widths near the breakpoints the page uses.

### Testing empty or short content only

Long labels and error messages often expose overflow and alignment defects.

### Checking only screenshots

Test clicks, keyboard operations, focus, and screen reader relationships.

### Assuming emulation is identical to a device

Test on real hardware when touch and browser viewport behavior matter.

### Adding breakpoints before diagnosing

Find whether the issue is caused by fixed width, overflow, content size, or an incorrect grid assumption.

## 9. Exercises with solutions

### Exercise 1: Test a breakpoint

Where should you test if a navigation changes at the large breakpoint?

**Solution:** Test just below and just above the large breakpoint, as well as the narrow and wide ends of the supported range.

### Exercise 2: Find content stress cases

Name two content examples that can reveal a form layout problem.

**Solution:** A long translated label and a multi-sentence validation error. Long names or values are also useful.

### Exercise 3: Verify a mobile navbar

What should you test besides its initial collapsed appearance?

**Solution:** Open and close it with touch and keyboard, check focus and state, and confirm links remain reachable.

### Exercise 4: Diagnose horizontal overflow

What should you inspect before adding a breakpoint?

**Solution:** Look for fixed widths, large media, long unbreakable text, wide tables, or grid columns that exceed the container.

### Exercise 5: Evaluate device emulation

Does emulator testing fully replace real-device testing?

**Solution:** No. Use emulation for repeatable viewport checks and real devices when touch or browser behavior matters.

## 10. Solved coding challenge: responsive test plan

### Challenge

Create a repeatable test plan for a page with a responsive navbar, a two-column form, a modal, and a data table.

### Solution

1. Test a narrow phone, a width around each used breakpoint, and a wide desktop.
2. Check that the navbar collapses and opens by touch and keyboard.
3. Confirm the form stacks on small screens and labels and errors remain readable.
4. Open the modal at narrow width and high zoom, then verify focus and dismissal.
5. Scroll the wide table horizontally without creating page-wide overflow.
6. Navigate the page with keyboard only and confirm focus order.
7. Repeat with long labels, long names, and a visible validation error.
8. Record browser, viewport, content, and any defect so the test can be repeated.

This plan tests dimensions, content variation, and interaction rather than relying on one screenshot.

### Verification checklist

- Record exact viewport widths and browser used.
- Test content variation and error states.
- Operate all controls by keyboard and touch.
- Confirm no clipped content or page-wide horizontal overflow.
- Re-run the plan after responsive CSS changes.

## Chapter checkpoint

You are ready to continue when you can test the page near its breakpoints, with realistic content, and through its full interaction flow.

## Quick recap

- Test narrow, medium, wide, and breakpoint-adjacent widths.
- Use realistic long content and error states.
- Check layout and interaction, not screenshots alone.
- Use emulation and real devices where appropriate.
- Keep test steps repeatable and record findings.

## References

- [Bootstrap responsive breakpoints](https://getbootstrap.com/docs/5.3/layout/breakpoints/)
