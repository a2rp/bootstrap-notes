# Chapter 062: Choose and Use Icons Accessibly

## What you will learn

You will choose an icon source, treat decorative icons as decorative, name icon-only controls, size and align icons with text, and avoid relying on icon shape or color alone.

## 1. Bootstrap does not include a default icon set

Bootstrap's core styles provide components and utilities, but an icon collection is a separate asset. A project may use inline SVG, an icon font, or a dedicated icon package. Add only the icons needed and keep their licensing and update requirements clear in the project.

## 2. Treat decorative icons as hidden from assistive technology

If nearby visible text already states the same meaning, mark the icon as decorative:

```html
<a class="btn btn-primary" href="lessons.html">
  <svg aria-hidden="true" focusable="false" width="16" height="16" viewBox="0 0 16 16">
    <path d="M2 2h12v12H2z"></path>
  </svg>
  View lessons
</a>
```

The visible label names the link, so the SVG does not need a second spoken name. `aria-hidden="true"` prevents decorative content from adding noise.

## 3. Give icon-only controls an accessible name

An icon-only control must still communicate its action:

```html
<button class="btn btn-outline-secondary" type="button" aria-label="Copy code">
  <svg aria-hidden="true" focusable="false" width="18" height="18" viewBox="0 0 18 18">
    <path d="M6 2h9v11H6zM3 5v11h9"></path>
  </svg>
</button>
```

Use `aria-label` on the button, or add visually hidden text inside it. Describe the action, such as “Copy code”, rather than the icon shape, such as “Two squares”.

## 4. Use an icon as meaningful content

If an icon communicates information without nearby text, provide a text alternative. For inline SVG, a `<title>` can name the graphic in suitable contexts, or visible text can explain it. Do not add a separate screen reader label to every icon when the control already has an accessible name.

## 5. Align and size icons

Icons should align with the text baseline and not expand the button's click target unpredictably. Use utilities or a small custom class for consistent inline spacing:

```html
<a class="d-inline-flex align-items-center gap-2" href="download.html">
  <span class="download-icon" aria-hidden="true">↓</span>
  <span>Download notes</span>
</a>
```

Use consistent dimensions and stroke weight. Avoid using emoji as a replacement for a designed icon when platform differences could change meaning or alignment.

## 6. Direction and color

Some icons indicate direction, such as a back arrow, and may need adaptation in right-to-left interfaces. Other icons such as a star or a magnifying glass should not be mirrored. Check the meaning of each icon in context.

Do not communicate status through icon color alone. Pair icons with visible text or a programmatic label. Check contrast on all theme surfaces.

## 7. Keep icons usable and performant

- Use the smallest necessary icon set or assets.
- Avoid loading a complete icon font if the project needs only a few icons.
- Ensure controls remain large enough to target and operate.
- Keep focus indicators visible around icon-only buttons.
- Ensure decorative SVGs do not receive keyboard focus.
- Check how icons render at zoom and high-density screens.

## 8. Common mistakes

### Icon-only button has no name

Add visible text, a visually hidden label, or an `aria-label` on the control.

### Decorative icon is announced redundantly

Hide it from assistive technology when a nearby label already explains the action.

### Name describes appearance instead of purpose

Say “Open settings” instead of “Gear icon”.

### Emoji used as a precise control icon

Emoji appearance and meaning vary between platforms. Use a consistent icon asset and a clear text name.

### Directional icon is not reviewed in RTL

Check direction-dependent icons in both writing directions.

## 9. Exercises with solutions

### Exercise 1: Hide a duplicate icon

The button says “Search” and also shows a magnifying glass. Should the icon be announced separately?

**Solution:** Usually no. Mark it decorative with `aria-hidden="true"` because the visible label already names the action.

### Exercise 2: Name an icon-only control

What should a button containing only a copy glyph use?

**Solution:** An accessible name such as `aria-label="Copy code"` or visually hidden text.

### Exercise 3: Describe a meaningful status

How should an error icon communicate a failed action?

**Solution:** Pair it with text such as “Could not save changes” or an accessible status message. Do not rely on a red icon alone.

### Exercise 4: Choose an icon source

Does Bootstrap core automatically provide an icon library?

**Solution:** No. Icons are separate assets or a separate icon package.

### Exercise 5: Review RTL behavior

Which icons need review when direction changes?

**Solution:** Icons whose meaning depends on direction, such as back and forward arrows. Decorative or nondirectional shapes generally should not be mirrored.

## 10. Solved coding challenge: accessible copy button

### Challenge

Create a compact copy button with an SVG icon, no redundant icon announcement, and an accessible name that describes its action.

### Solution

```html
<button class="btn btn-outline-secondary" type="button" aria-label="Copy example code">
  <svg aria-hidden="true" focusable="false" width="18" height="18" viewBox="0 0 18 18">
    <path d="M6 2h9v11H6zM3 5v11h9"></path>
  </svg>
</button>
```

The button name describes the action and object. The SVG is decorative, so it is hidden from assistive technology and cannot receive focus.

### Verification checklist

- Navigate to the button with a keyboard and confirm visible focus.
- Inspect its accessible name and confirm it says “Copy example code”.
- Confirm the SVG is not announced separately.
- Test click target size, contrast, and alignment at zoom.

## Chapter checkpoint

You are ready to continue when you can decide whether an icon is decorative or meaningful and provide the right accessible name for its context.

## Quick recap

- Bootstrap's core styles do not provide an icon collection.
- Hide decorative icons when nearby text already names the action.
- Give icon-only controls a purpose-based accessible name.
- Pair meaningful status icons with text and do not rely on color alone.
- Check alignment, focus, direction, contrast, and asset size.

## References

- [Bootstrap Icons](https://icons.getbootstrap.com/)
