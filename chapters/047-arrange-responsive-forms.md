# Chapter 047: Arrange Responsive Forms

## What you will learn

You will use Bootstrap's grid and spacing utilities to organize form fields, keep related labels and controls together, and adapt a form for different viewport widths.

## 1. Start with a simple vertical form

Stacked fields are often easiest to scan and work well on small screens:

```html
<form>
  <div class="mb-3">
    <label class="form-label" for="first-name">First name</label>
    <input class="form-control" id="first-name" name="firstName">
  </div>
  <div class="mb-3">
    <label class="form-label" for="last-name">Last name</label>
    <input class="form-control" id="last-name" name="lastName">
  </div>
</form>
```

Use vertical layout when fields need substantial instructions or when users may zoom. Do not force a multi-column form simply to reduce its height.

## 2. Use the grid for related fields

Place related columns inside a `.row`, and put each field group inside a column. The grid becomes responsive at the breakpoint you choose:

```html
<form>
  <div class="row g-3">
    <div class="col-12 col-md-6">
      <label class="form-label" for="given-name">First name</label>
      <input class="form-control" id="given-name" name="givenName">
    </div>
    <div class="col-12 col-md-6">
      <label class="form-label" for="family-name">Last name</label>
      <input class="form-control" id="family-name" name="familyName">
    </div>
    <div class="col-12">
      <label class="form-label" for="contact-email">Email</label>
      <input class="form-control" id="contact-email" name="email" type="email">
    </div>
  </div>
</form>
```

On narrow screens each field spans the row. From the medium breakpoint, first and last name share a row. The `g-3` utility sets row and column gaps.

## 3. Use responsive column widths

Bootstrap's 12-column grid can combine widths at different breakpoints. For example, `col-12 col-lg-4` makes a field full width at small sizes and one third width at large sizes. Use widths that preserve enough space for labels, values, and error messages.

Do not make an email field extremely narrow just because the grid allows it. Realistic content and validation messages need room.

## 4. Align labels beside fields

For a compact form on a wide screen, labels can sit in one column and controls in another. Stack them on smaller screens:

```html
<form>
  <div class="row mb-3">
    <label for="profile-name" class="col-sm-3 col-form-label">Display name</label>
    <div class="col-sm-9">
      <input class="form-control" id="profile-name" name="displayName">
    </div>
  </div>
  <div class="row mb-3">
    <label for="profile-bio" class="col-sm-3 col-form-label">Short bio</label>
    <div class="col-sm-9">
      <textarea class="form-control" id="profile-bio" name="bio" rows="3"></textarea>
    </div>
  </div>
</form>
```

The label's `for` must still match the control ID. `col-form-label` aligns a label with its control. Test the stacked state on a narrow screen.

## 5. Group related controls

Use fieldsets and legends for related radio buttons or checkboxes. The responsive grid should not split a label from its control or obscure the group relationship.

```html
<fieldset class="mb-3">
  <legend class="fs-6">Contact preference</legend>
  <div class="row g-2">
    <div class="col-sm-6 form-check">
      <input class="form-check-input" type="radio" id="contact-email-option" name="contact" value="email">
      <label class="form-check-label" for="contact-email-option">Email</label>
    </div>
    <div class="col-sm-6 form-check">
      <input class="form-check-input" type="radio" id="contact-phone-option" name="contact" value="phone">
      <label class="form-check-label" for="contact-phone-option">Phone</label>
    </div>
  </div>
</fieldset>
```

Test the actual placement of checkboxes and labels, since custom layout rules can change their alignment.

## 6. Adapt actions and buttons

Keep primary form actions easy to find. On wide screens, buttons may sit beside each other. On a narrow layout, allow buttons to wrap or stack with enough spacing. Avoid ordering the visual layout differently from the DOM order unless keyboard navigation remains clear.

Use a clear primary submit action and a secondary cancel action. Make button purpose understandable without relying on color alone.

## 7. Responsive design checks

- Test at narrow, medium, and wide viewport sizes.
- Keep labels with their associated controls.
- Check long help and error messages in every column width.
- Make sure controls do not overflow their grid columns.
- Check zoom and text resizing.
- Preserve a logical reading and keyboard order.
- Prefer stacked fields when a two-column layout becomes crowded.

## 8. Common mistakes

### Column placed outside a row

Grid columns should normally be direct children of a `.row`.

### Field groups without gaps

Use spacing utilities such as `g-3` or `mb-3` so controls do not run together.

### Label IDs do not match

Every label `for` must match a unique control ID.

### Two columns at every size

Use breakpoint classes so narrow layouts can stack.

### Visual order differs from keyboard order

Keep DOM order logical and test tab sequence after responsive changes.

## 9. Exercises with solutions

### Exercise 1: Stack on small screens

Which class combination makes a field full width below medium and half width from medium upward?

**Solution:** `col-12 col-md-6`.

### Exercise 2: Add grid gaps

Which class on a row adds a consistent gutter between columns?

**Solution:** A class such as `g-3`.

### Exercise 3: Align a horizontal label

Which class can align a label with its control in a horizontal form row?

**Solution:** `col-form-label`.

### Exercise 4: Find the semantic issue

Two radio buttons represent one choice but have different names. What is wrong?

**Solution:** They are treated as separate groups. Give both controls the same `name` and different values.

### Exercise 5: Choose a layout

A field has a long helper and error message. Should it be forced into a narrow column?

**Solution:** No. Give it enough width or let it span the full row so instructions remain readable.

## 10. Solved coding challenge: responsive contact fields

### Challenge

Arrange name fields side by side from medium screens, keep email full width, and stack every field on a phone. Use accessible labels and spacing.

### Solution

```html
<form>
  <div class="row g-3">
    <div class="col-12 col-md-6">
      <label class="form-label" for="contact-first">First name</label>
      <input class="form-control" id="contact-first" name="firstName">
    </div>
    <div class="col-12 col-md-6">
      <label class="form-label" for="contact-last">Last name</label>
      <input class="form-control" id="contact-last" name="lastName">
    </div>
    <div class="col-12">
      <label class="form-label" for="contact-address">Email address</label>
      <input class="form-control" id="contact-address" name="email" type="email">
    </div>
  </div>
  <button class="btn btn-primary mt-3" type="submit">Send message</button>
</form>
```

At small widths, each field spans the entire row. At medium widths, names share a row, while email remains full width. The grid gap provides consistent spacing.

### Verification checklist

- Check the form at phone and desktop widths.
- Confirm the tab order follows the visual reading order.
- Enter long values and inspect helper or error text.
- Verify labels still activate the correct controls.

## Chapter checkpoint

You are ready to continue when you can use the grid to create a form that stacks cleanly on phones and keeps related fields aligned on larger screens.

## Quick recap

- Start with a simple vertical form when it is clearest.
- Use `.row`, responsive columns, and gutters for layout.
- Keep labels and controls associated at every breakpoint.
- Preserve logical DOM and keyboard order.
- Test real values, long messages, and zoom.

## References

- [Bootstrap form layout](https://getbootstrap.com/docs/5.3/forms/layout/)
