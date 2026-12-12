# Chapter 046: Use Input Groups and Floating Labels

## What you will learn

You will combine a control with a prefix, suffix, or button using input groups, then create floating labels while preserving clear accessible labels.

## 1. What an input group does

An input group places related text or a button directly beside an input. It is useful for a currency prefix, a domain suffix, or a button that acts on the field. Keep the add-on meaningfully connected to the input.

## 2. Add a text prefix or suffix

```html
<label class="form-label" for="price">Course price</label>
<div class="input-group mb-3">
  <span class="input-group-text">$</span>
  <input class="form-control" id="price" name="price" type="number" min="0">
  <span class="input-group-text">USD</span>
</div>
```

The label still identifies the input. The add-on provides context about units. Do not rely on a currency symbol alone when the currency could be ambiguous.

## 3. Add a button

```html
<label class="form-label" for="invite-code">Invite code</label>
<div class="input-group mb-3">
  <input class="form-control" id="invite-code" name="code" type="text">
  <button class="btn btn-outline-secondary" type="button">Check code</button>
</div>
```

The button should have an action label and an appropriate type. Inside a form, `type="button"` prevents it from submitting the form by default. Use `type="submit"` only when submitting is its actual function.

## 4. Make add-ons understandable

Text add-ons may be read next to their fields, but verify the accessible name and instructions in context. A placeholder is not a replacement for a label. If an add-on changes the field's meaning or gives critical instructions, include that information in a visible label or description connected with `aria-describedby`.

```html
<label class="form-label" for="site-name">Site name</label>
<div class="input-group">
  <span class="input-group-text">portal.</span>
  <input class="form-control" id="site-name" name="siteName"
    aria-describedby="site-name-help">
  <span class="input-group-text">.example.test</span>
</div>
<div class="form-text" id="site-name-help">Enter only the name between the two parts.</div>
```

## 5. Create a floating label

```html
<div class="form-floating mb-3">
  <input class="form-control" id="account-email" name="email"
    type="email" placeholder="name@example.test">
  <label for="account-email">Email address</label>
</div>
```

The label remains in the markup and moves when the control has a value or focus. The placeholder is required for the floating-label pattern to work, but the visible label still provides the field name. Use a short placeholder that does not compete with the label.

For a select control, place the select before its label inside `.form-floating`:

```html
<div class="form-floating">
  <select class="form-select" id="timezone" name="timezone">
    <option value="">Choose a time zone</option>
    <option value="utc">UTC</option>
    <option value="local">Local time</option>
  </select>
  <label for="timezone">Time zone</label>
</div>
```

Textarea controls can also use floating labels. Set a height that leaves enough room for users to type and read the content.

## 6. Combine validation and descriptions

Input groups and floating labels can be combined with validation, but maintain the relationships between labels, controls, and messages. Ensure invalid feedback is visible and does not become clipped by the group layout. Test with long messages and narrow screens.

## 7. Accessibility and responsive checks

- Keep a programmatic label for every input.
- Ensure input add-ons do not replace the label.
- Make button add-ons keyboard-operable and clearly named.
- Connect detailed help and errors with `aria-describedby`.
- Confirm floating labels remain visible with entered values and zoom.
- Check add-on contrast and control borders at all supported themes.
- Keep long groups from overflowing narrow screens.

## 8. Common mistakes

### Add-on used as the only label

Provide a label that identifies the field itself.

### Placeholder missing from floating input

Floating label styles rely on a placeholder attribute, even if the label is the visible field name.

### Placeholder text treated as a label

Placeholder text can disappear and does not replace the label element.

### Button submits unexpectedly

Use `type="button"` for an add-on that performs a separate action.

### Long field or message clipped

Test the input group with realistic content and validation feedback at narrow widths.

## 9. Exercises with solutions

### Exercise 1: Label a currency field

Does the `$` add-on remove the need for a label?

**Solution:** No. The input still needs a label such as “Course price.”

### Exercise 2: Set button behavior

What type should a “Check code” add-on button use if it should not submit the form?

**Solution:** `type="button"`.

### Exercise 3: Set up a floating label

Which two elements belong inside `.form-floating` for a text input?

**Solution:** Put the input first with a placeholder attribute, then a label whose `for` matches the input ID.

### Exercise 4: Connect helper text

What can connect an explanatory hint to the input?

**Solution:** Give the hint an ID and reference it with the input's `aria-describedby`.

### Exercise 5: Keep a select label visible

Where should the select and label appear inside `.form-floating`?

**Solution:** Place the select first and the label after it, with matching ID and `for` values.

## 10. Solved coding challenge: search field with action

### Challenge

Create a labeled course search field with a search button in the same input group. Ensure the button does not submit a surrounding form accidentally.

### Solution

```html
<form>
  <label class="form-label" for="course-search">Search courses</label>
  <div class="input-group">
    <input class="form-control" id="course-search" name="q" type="search"
      aria-describedby="search-help">
    <button class="btn btn-primary" type="button">Search</button>
  </div>
  <div class="form-text" id="search-help">Enter a course title or topic.</div>
</form>
```

The label names the input, helper text explains expected content, and the button has an explicit type. Application code can connect the button to the search behavior.

### Verification checklist

- Confirm the label focuses the search input.
- Activate the button with a keyboard.
- Verify helper text is associated with the input.
- Check the group at narrow widths and with long text.

## Chapter checkpoint

You are ready to continue when you can add contextual text or actions beside a field and create a floating label without losing its accessible name.

## Quick recap

- Input groups combine an input with related text or a button.
- Add-ons do not replace field labels.
- Floating labels still require a real label and placeholder attribute.
- Use explicit button types and connect help text accessibly.
- Test narrow layouts, validation messages, and focus behavior.

## References

- [Bootstrap input group](https://getbootstrap.com/docs/5.3/forms/input-group/)
