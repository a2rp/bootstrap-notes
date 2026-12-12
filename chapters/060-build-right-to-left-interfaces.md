# Chapter 060: Build Right-to-Left Interfaces

## What you will learn

You will configure a right-to-left page, load the appropriate Bootstrap styles, prefer logical spacing and alignment utilities, and test mixed-direction content.

## 1. What right-to-left means

Some writing systems flow from right to left. A page direction affects text order, alignment, and the meaning of inline start and end. Do not treat right-to-left support as a simple text alignment change. Controls, icons, navigation, and spacing must be checked in context.

## 2. Set the document direction and language

```html
<html lang="ar" dir="rtl">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Course page</title>
  </head>
  <body>
    <main class="container py-4">
      <h1>واجهة التعلم</h1>
      <p>تقدم هذه الصفحة محتوى تعليميا منظما.</p>
    </main>
  </body>
</html>
```

Set the correct language and direction on the document when most of the page uses that writing direction. Use `dir="auto"` for user-entered text when its direction is unknown.

## 3. Load the right-to-left Bootstrap build

Bootstrap provides a right-to-left stylesheet build for supported releases. Use that build instead of the standard left-to-right CSS when the page is primarily RTL. Keep JavaScript from the matching Bootstrap version. Verify which CSS build your installed version provides.

Do not load left-to-right and right-to-left builds together without a deliberate strategy. Their rules may conflict. If a site supports multiple directions, choose the correct stylesheet or direction-aware layout at the application level.

## 4. Prefer logical spacing utilities

Logical utilities use start and end instead of left and right:

```html
<div class="ms-3 me-2">Spacing follows the current text direction.</div>
```

`ms` means margin start and `me` means margin end. In an RTL context, the physical sides adapt. Apply the same principle to padding and text alignment with logical utility names supported by the current Bootstrap version.

Avoid hardcoding physical `left` or `right` in custom CSS when the intent is start or end. Logical CSS properties such as `margin-inline-start` adapt to writing direction.

## 5. Handle icons and directional controls

Some icons represent an action and should remain unchanged, while others indicate a direction and may need to flip. Review arrows, chevrons, breadcrumbs, progress flow, and previous/next controls. Do not mirror logos or icons whose meaning is not directional.

Use labels such as “Previous” and “Next” that express navigation meaning. Do not assume a screen position alone identifies an action.

## 6. Mix RTL and LTR text

Technical content may include English words, code, email addresses, dates, or numbers within RTL text. Use appropriate direction isolation so punctuation and mixed text render in a sensible order:

```html
<p dir="rtl">اسم المستخدم: <bdi>learner42</bdi></p>
<p dir="rtl">الأمر: <code dir="ltr">npm run build</code></p>
```

`bdi` isolates text whose direction is unknown. Set a known LTR direction on code fragments when that improves readability.

## 7. Test layout and forms

- Check navigation, breadcrumbs, dropdown placement, and button groups.
- Verify form labels, input order, and validation messages.
- Review table reading order and numeric alignment.
- Check icons that convey direction.
- Test a page with both RTL and LTR content.
- Verify focus, reading order, and responsive layout.

## 8. Common mistakes

### Only applying `text-align: right`

This changes alignment but does not set document direction or adapt layout behavior.

### Using the wrong stylesheet build

Load the RTL CSS build for an RTL page and keep versions aligned.

### Hardcoded left and right spacing

Prefer logical start and end utilities or logical CSS properties.

### Mirroring every icon

Only directional icons should be considered for flipping.

### Mixed text displays punctuation strangely

Isolate embedded strings with `bdi` or set the known direction of code and identifiers.

## 9. Exercises with solutions

### Exercise 1: Set page direction

What attribute sets the document's text direction to right-to-left?

**Solution:** `dir="rtl"` on the `<html>` element when the page is primarily RTL.

### Exercise 2: Choose a logical margin

Which utility means margin at the start side?

**Solution:** `ms-*`, such as `ms-3`.

### Exercise 3: Isolate an unknown username

Which element can isolate user text whose direction is unknown?

**Solution:** `<bdi>`.

### Exercise 4: Decide whether to flip an icon

Should a logo always be mirrored for RTL?

**Solution:** No. Flip only icons whose meaning depends on direction.

### Exercise 5: Diagnose a page that only aligns right

What else besides text alignment should be configured?

**Solution:** Set the document direction and language, load the appropriate RTL stylesheet, and inspect logical spacing, controls, and icons.

## 10. Solved coding challenge: RTL course card

### Challenge

Build an RTL course card with a title, a start-aligned action, logical spacing, and an English code fragment that remains readable left to right.

### Solution

```html
<html lang="ar" dir="rtl">
  <body>
    <article class="card">
      <div class="card-body">
        <h1 class="card-title">مقدمة في بناء الصفحات</h1>
        <p class="card-text">ابدأ المشروع باستخدام الأمر <code dir="ltr">npm run dev</code>.</p>
        <a class="btn btn-primary mt-3" href="lesson.html">ابدأ الدرس</a>
      </div>
    </article>
  </body>
</html>
```

Use the RTL Bootstrap stylesheet build in the page head. The document direction establishes the reading flow, while the code fragment explicitly uses LTR direction.

### Verification checklist

- Load the correct RTL stylesheet build.
- Check that start and end spacing adapt as expected.
- Review the placement and meaning of navigation icons.
- Confirm English code and user identifiers render in a readable order.
- Test keyboard focus and a narrow viewport.

## Chapter checkpoint

You are ready to continue when you can set direction at the document level, use logical layout rules, and inspect mixed-direction content.

## Quick recap

- RTL affects reading flow and layout, not just text alignment.
- Set the correct `lang` and `dir` attributes.
- Load the matching right-to-left CSS build.
- Prefer logical start and end spacing.
- Isolate mixed-direction text and test all controls.

## References

- [Bootstrap RTL](https://getbootstrap.com/docs/5.3/getting-started/rtl/)
