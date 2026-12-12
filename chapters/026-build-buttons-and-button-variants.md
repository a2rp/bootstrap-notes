# Chapter 026: Build Buttons and Button Variants

## What you will learn

You will create Bootstrap buttons, choose a visual variant, set button types correctly, use sizes and outline styles, represent active and disabled states, and preserve clear keyboard feedback.

## 1. Add the base button class

Add `btn` to an interactive element to apply the base Bootstrap button styling:

```html
<button class="btn" type="button">Default button</button>
```

The base class provides shared padding, border, and interaction styling. Add a variant class to communicate its visual importance or state.

## 2. Choose a button variant

Common variants include primary, secondary, success, danger, warning, info, light, and dark:

```html
<button class="btn btn-primary" type="button">Save</button>
<button class="btn btn-secondary" type="button">Cancel</button>
<button class="btn btn-success" type="button">Confirm</button>
<button class="btn btn-danger" type="button">Delete</button>
```

The exact colors and contrast depend on the project's theme. Use the variants consistently:

- Primary for the main action in a group.
- Secondary for a supporting action.
- Danger for a destructive action that needs clear intent.
- Success, warning, or info when the visual role matches the message.

Do not use color alone to indicate what a button does. Use a meaningful label such as "Delete draft" instead of relying on a red color to communicate the action.

## 3. Use outline variants

Outline styles have a border-forward appearance:

```html
<button class="btn btn-outline-primary" type="button">Learn more</button>
<button class="btn btn-outline-secondary" type="button">Back</button>
```

An outline button can work well as a secondary action next to a filled primary action:

```html
<div class="d-flex flex-wrap gap-2">
  <button class="btn btn-primary" type="button">Save changes</button>
  <button class="btn btn-outline-secondary" type="button">Cancel</button>
</div>
```

Check text contrast and hover/focus states against the actual background.

## 4. Choose the correct HTML element

Use a `<button>` for an action, such as opening a dialog, submitting a form, or applying a filter:

```html
<button class="btn btn-primary" type="button">Open settings</button>
```

Use an `<a>` when the action navigates to a new location:

```html
<a class="btn btn-primary" href="settings.html">Go to settings</a>
```

The `.btn` classes can style both elements. The HTML meaning still matters for keyboard behavior, browser features, and assistive technology.

## 5. Set the button type

Buttons inside a form default to submit behavior if no type is specified. Set the type deliberately:

```html
<button class="btn btn-primary" type="submit">Create account</button>
<button class="btn btn-outline-secondary" type="button">Preview</button>
<button class="btn btn-danger" type="reset">Clear form</button>
```

- `type="submit"` submits the form.
- `type="button"` performs no form submission by default and can be wired to an action.
- `type="reset"` restores controls to their initial values, which should be used only when that behavior is intended.

Forgetting `type="button"` on a non-submit button inside a form can submit the form unexpectedly.

## 6. Change button size

Bootstrap provides size variants:

```html
<button class="btn btn-primary btn-lg" type="button">Large action</button>
<button class="btn btn-primary" type="button">Regular action</button>
<button class="btn btn-primary btn-sm" type="button">Small action</button>
```

Choose a size that supports the interface. Small buttons may be difficult to tap on mobile devices. A button's visual size should not shrink its interactive target below a comfortable size.

For a full-width button in a narrow form:

```html
<button class="btn btn-primary w-100" type="submit">Continue</button>
```

Use full width when it clarifies the action and fits the form layout. It is not necessary for every button.

## 7. Represent disabled buttons correctly

Use the HTML `disabled` attribute for a button that cannot currently be activated:

```html
<button class="btn btn-primary" type="button" disabled>
  Submit unavailable
</button>
```

The attribute changes behavior as well as appearance. Do not merely lower opacity if the action must not run.

For an anchor styled as a button, there is no native `disabled` attribute. If navigation is unavailable, it may be better to show explanatory text instead of a dead link. If an element must look disabled, remove its destination and implement appropriate keyboard and accessibility behavior rather than relying on CSS alone.

## 8. Show an active or selected state

A button can represent a selected state:

```html
<button class="btn btn-primary active" type="button" aria-pressed="true">
  Grid view
</button>
```

For a toggle button, keep `aria-pressed` synchronized with its actual state:

```html
<button class="btn btn-outline-primary" type="button" aria-pressed="false">
  Favorite
</button>
```

When activated, application code should update both the visual class and the `aria-pressed` value. A static `active` class does not create toggle behavior by itself.

## 9. Keep labels clear and specific

Button text should describe the action:

```html
<button class="btn btn-primary" type="submit">Save profile</button>
<button class="btn btn-danger" type="button">Delete draft</button>
```

Avoid vague labels such as "OK" or "Click here" when a clearer action label fits. For destructive actions, name the object being affected and consider whether a confirmation step is appropriate.

## 10. Preserve focus and interaction states

Buttons should have visible hover and focus feedback. Keyboard users need to see which control is focused. Do not remove the browser or framework focus indicator unless you replace it with a clearer one.

```css
.course-action:focus-visible {
  outline: 3px solid #163e8c;
  outline-offset: 3px;
}
```

```html
<button class="btn btn-primary course-action" type="button">Open lesson</button>
```

Test the focus outline against the button color and nearby background. Check that a parent container does not clip it.

## 11. Use button classes on different elements carefully

Bootstrap button classes can style a button, anchor, or input:

```html
<button class="btn btn-primary" type="button">Action</button>
<a class="btn btn-primary" href="guide.html">Navigate</a>
<input class="btn btn-primary" type="submit" value="Send form">
```

Prefer a button or anchor with visible text over an input submit when you need more flexible content or an accessible label. Always choose the element based on behavior, then apply the style.

## 12. Common button mistakes

### Forgetting `type="button"` inside a form

It may submit the form by default. Set `type` deliberately.

### Styling a link as a button but using `href="#"`

Use a real destination for navigation. Use a button for an action. A placeholder link can jump the page and confuse users.

### Using disabled styling without disabled behavior

A gray button may still activate. Use the actual disabled state when appropriate.

### Removing focus outlines

Keep a visible keyboard focus indicator.

### Using too many primary actions

If every button is primary, the most important action no longer stands out. Establish a clear hierarchy.

### Using only an icon without a name

Provide visible text or an accessible label for icon-only buttons.

## 13. Exercises with solutions

### Exercise 1: Action or navigation?

Choose an element for each task:

1. Submit a signup form.
2. Navigate to a help page.

**Solution:** Use a submit button for the form and an anchor link for navigation.

```html
<button class="btn btn-primary" type="submit">Create account</button>
<a class="btn btn-outline-secondary" href="help.html">Read help</a>
```

### Exercise 2: Avoid an accidental submit

A preview button is inside a form and should not submit it. What attribute should it have?

**Solution:** `type="button"`.

### Exercise 3: Choose a destructive action style

Which kind of variant is a sensible visual starting point for deleting a saved draft, and what else should the label do?

**Solution:** A danger variant can communicate a destructive action. The label should name the action and object, such as "Delete saved draft," so meaning is not conveyed by color alone.

### Exercise 4: Make a real disabled state

How should a button that cannot currently be activated be marked?

**Solution:** Use the HTML `disabled` attribute on the button, and explain why the action is unavailable when that helps the user.

### Exercise 5: Toggle state

Does adding the `active` class make a button toggle when clicked?

**Solution:** No. The class only changes appearance. JavaScript or a component plugin must update the state, and `aria-pressed` should stay synchronized for a toggle button.

## 14. Solved coding challenge: account action group

### Challenge

Create a form with a primary submit button, a non-submit preview button, and a navigation link to help. Make the controls wrap on narrow screens, use a clear visual hierarchy, and keep focus visible.

### Solution

```html
<form class="account-form">
  <label class="form-label" for="display-name">Display name</label>
  <input class="form-control mb-3" id="display-name" name="displayName" required>

  <div class="d-flex flex-wrap align-items-center gap-2">
    <button class="btn btn-primary course-action" type="submit">Save profile</button>
    <button class="btn btn-outline-secondary course-action" type="button">Preview</button>
    <a class="ms-md-auto" href="help.html">Profile help</a>
  </div>
</form>
```

```css
.course-action:focus-visible {
  outline: 3px solid #163e8c;
  outline-offset: 3px;
}
```

The submit button has explicit form behavior. Preview is explicitly a non-submit button. Help is an anchor because it navigates. The controls wrap on narrow widths and have a clear hierarchy.

### How to verify it

- Activate Preview and confirm the form does not submit.
- Submit the form and confirm its expected validation behavior.
- Tab through each control and confirm focus is visible.
- Resize the page and confirm the controls wrap without horizontal scrolling.
- Confirm the destructive or primary color choices are not the only way the actions are distinguished.

## Chapter checkpoint

You are ready for Chapter 027 if you can choose the correct HTML element and type for an action, explain how a disabled state differs from faded appearance, and preserve keyboard focus feedback.

## Quick recap

- Use `btn` plus a variant class for Bootstrap button styles.
- Choose `<button>` for actions and `<a>` for navigation.
- Set button types deliberately, especially inside forms.
- Use the actual disabled state rather than opacity alone.
- Keep toggle state and `aria-pressed` synchronized.
- Make labels specific, maintain action hierarchy, and keep focus visible.

## References

- [Bootstrap buttons](https://getbootstrap.com/docs/5.3/components/buttons/)
