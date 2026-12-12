# Chapter 028: Show Feedback with Alerts and Dismissible Messages

## What you will learn

You will create Bootstrap alert messages, select a semantic color variant, use appropriate live-region behavior, add a heading and links, and make an alert dismissible when that is useful.

## 1. What is an alert?

An alert is a visible message that communicates feedback, a notice, or an important status. Examples include:

- A successful save confirmation.
- A warning that a change is not yet submitted.
- An error that prevents a task from completing.
- A neutral notice about scheduled maintenance.

Use an alert when a message deserves attention. Do not turn every paragraph into an alert, or the page will lose its visual hierarchy.

## 2. Create a basic alert

Add `alert` and a contextual variant:

```html
<div class="alert alert-primary" role="alert">
  A new lesson is available.
</div>
```

Common variants include `alert-primary`, `alert-success`, `alert-warning`, `alert-danger`, `alert-info`, `alert-light`, and `alert-dark`. The exact colors depend on the project's theme.

The text must explain the message. Color alone is not enough to communicate its meaning.

## 3. Choose an appropriate semantic role

Use `role="alert"` when newly inserted content is important and should be announced promptly by assistive technology. It is an assertive live region, so it can interrupt current announcements.

For a routine update that should be announced politely, use a status region:

```html
<div class="alert alert-success" role="status">
  Your profile was saved.
</div>
```

Do not add `role="alert"` to a message that is present at page load and does not need an assertive announcement. Choose the role based on how the message appears and how urgent it is.

## 4. Add a heading and description

```html
<div class="alert alert-danger" role="alert">
  <h2 class="h5 alert-heading">Payment could not be completed</h2>
  <p class="mb-0">Check the card details or choose another payment method.</p>
</div>
```

The heading summarizes the issue. The paragraph explains what the user can do next. The message remains understandable without seeing the red color.

## 5. Include a link when there is a next step

```html
<div class="alert alert-warning" role="status">
  Your email address is not verified.
  <a class="alert-link" href="verify-email.html">Verify it now</a>.
</div>
```

The link label explains its destination. Do not rely on the alert color to signal the required action.

## 6. Make an alert dismissible

A dismissible alert includes a close button and the required Bootstrap JavaScript behavior:

```html
<div class="alert alert-warning alert-dismissible fade show" role="alert">
  Your draft has unsaved changes.
  <button
    type="button"
    class="btn-close"
    data-bs-dismiss="alert"
    aria-label="Close">
  </button>
</div>
```

The `data-bs-dismiss` attribute connects the close button to Bootstrap's alert plugin. The JavaScript bundle must be loaded. The button needs an accessible name, supplied here with `aria-label` because the close icon has no visible text.

Dismissal removes the alert from the page. If the information is essential, do not make dismissal the only way to continue or recover it.

## 7. Use dismissal thoughtfully

Dismissible alerts can be useful for temporary notices. Consider:

- Should the message remain until the user acts?
- Can the user recover the message after closing it?
- Is the close control easy to find and operate by keyboard?
- Should dismissing the alert move focus?
- Does the alert contain an action the user needs to complete?

Do not dismiss an error automatically before the user has time to read or act on it. If a message is critical, keep it visible or provide a persistent record.

## 8. Use several alerts in a page region

Group related feedback near the form or page area it concerns:

```html
<section aria-labelledby="form-feedback-title">
  <h2 class="visually-hidden" id="form-feedback-title">Form feedback</h2>
  <div class="alert alert-success" role="status">Changes saved.</div>
  <div class="alert alert-info" role="status">Your next review is due in two weeks.</div>
</section>
```

Avoid stacking too many alerts at the top of the page. Put feedback near the relevant content and use a page-level summary for multiple form errors when necessary.

## 9. Alerts and form validation

An alert can summarize a group of errors, while each field still needs a specific error message:

```html
<div class="alert alert-danger" role="alert">
  Correct the highlighted fields before continuing.
</div>

<label for="email" class="form-label">Email address</label>
<input class="form-control is-invalid" id="email" type="email" aria-describedby="email-error">
<div class="invalid-feedback" id="email-error">Enter an email address in a valid format.</div>
```

The alert gives a summary. The field feedback explains the specific correction. The `aria-describedby` relationship associates the message with the input.

## 10. Avoid alert overload

Use an alert for a message that changes what the user should notice or do. A muted timestamp or ordinary supporting paragraph usually does not need an alert component.

Ask:

- Is this message important now?
- Does it need to be announced to assistive technology?
- Is the message near the affected content?
- Is there a clear next action?
- Will the alert remain long enough to read?

## 11. Common alert mistakes

### Using color as the only signal

Write a clear message that states success, warning, or error.

### Using an assertive role for every notice

`role="alert"` can interrupt screen reader output. Use it for urgent, newly inserted messages, and use a status role for routine updates.

### Adding a close icon without an accessible name

Give the button a concise label such as `aria-label="Close"`.

### Dismissing important information automatically

Keep critical messages visible long enough to read and provide a way to recover essential information.

### Forgetting the JavaScript dependency

The dismiss button needs the Bootstrap JavaScript plugin. Without it, the alert will not close through the data attribute.

## 12. Exercises with solutions

### Exercise 1: Select the role

A routine "Saved" message appears after a form submission. Which role is often appropriate: `alert` or `status`?

**Solution:** `status` is often appropriate for a routine update that should be announced politely.

### Exercise 2: Add a message heading

What does an alert heading contribute?

**Solution:** It summarizes the message so users can quickly understand the issue or result before reading its detail.

### Exercise 3: Label a close control

Why does an icon-only close button need an accessible name?

**Solution:** The icon alone may not have a useful text name for assistive technology. An `aria-label` can identify the control's action.

### Exercise 4: Dismissibility

Should a required account-security notice automatically disappear after a short delay?

**Solution:** No. Essential information should remain available or be recoverable. Do not remove it before the user can read and act on it.

### Exercise 5: Alert or paragraph

A page displays a regular publication date under an article title. Does it usually need an alert component?

**Solution:** No. It is ordinary supporting information, not urgent feedback.

## 13. Solved coding challenge: form save feedback

### Challenge

Create a polite success message after a profile form is saved. Include a heading, a description, and a link to return to the account page. Make the message understandable without color.

### Solution

```html
<section class="alert alert-success" role="status" aria-labelledby="saved-title">
  <h2 class="h5 alert-heading" id="saved-title">Profile saved</h2>
  <p>Your updated name and contact details are now in your account.</p>
  <a class="alert-link" href="account.html">Return to your account</a>
</section>
```

The status role announces a routine update without the assertive interruption of an alert role. The heading and description explain what happened, and the link provides a next step. The message remains meaningful without its green background.

### How to verify it

- Confirm the message appears only after the save succeeds.
- Check that it is announced once and does not interrupt unnecessarily.
- Confirm the link has a meaningful destination label.
- Check text contrast against the alert background.

## Chapter checkpoint

You are ready for Chapter 029 if you can choose between an alert and a status role, write a message that explains its meaning without color, and add an accessible dismiss button.

## Quick recap

- Alerts provide noticeable feedback for important messages.
- Use a semantic color variant, but include clear text.
- Use `role="alert"` for urgent announcements and `role="status"` for routine updates.
- Dismissible alerts need the JavaScript plugin and an accessible close label.
- Keep important messages available long enough to read and act on.
- Put field-level validation feedback next to the relevant control.

## References

- [Bootstrap alerts](https://getbootstrap.com/docs/5.3/components/alerts/)
