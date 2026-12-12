# Chapter 045: Validate Forms and Show Feedback

## What you will learn

You will combine browser constraints with Bootstrap validation styles, show field-specific feedback, and make errors understandable to both visual and assistive technology users.

## 1. What validation does

Validation checks whether submitted values meet the rules for a form. It can catch a missing email, a password that is too short, or a required choice that was not made. Good validation explains how to fix a problem. Browser validation improves feedback, but the server must validate data independently because client-side checks can be bypassed.

## 2. Use built-in HTML constraints

```html
<form>
  <label class="form-label" for="contact-email">Email</label>
  <input class="form-control" id="contact-email" name="email"
    type="email" required>
  <button class="btn btn-primary mt-3" type="submit">Continue</button>
</form>
```

`required` and the email type let the browser check basic constraints. Add `min`, `max`, `minlength`, `maxlength`, and `pattern` only when those rules match the product requirements. Do not invent restrictive formats without explaining them.

## 3. Show Bootstrap validation states

Bootstrap supports browser validation styling through the `.was-validated` class on a form:

```html
<form class="needs-validation" novalidate>
  <div class="mb-3">
    <label class="form-label" for="required-name">Name</label>
    <input class="form-control" id="required-name" name="name" required>
    <div class="invalid-feedback">Enter your name to continue.</div>
  </div>
  <button class="btn btn-primary" type="submit">Submit</button>
</form>
```

The `novalidate` attribute prevents the browser's default popup messages so the page can show its own Bootstrap feedback. Add `.was-validated` only after a submit attempt, not immediately on page load.

## 4. Add the submit handler

```html
<script>
  document.querySelectorAll('.needs-validation').forEach((form) => {
    form.addEventListener('submit', (event) => {
      if (!form.checkValidity()) {
        event.preventDefault();
        event.stopPropagation();
      }
      form.classList.add('was-validated');
    });
  });
</script>
```

`checkValidity()` evaluates the HTML constraints. Invalid forms are not submitted by this handler, and Bootstrap displays feedback after `.was-validated` is added. A real application should also handle successful submission and server responses.

## 5. Show a field-specific invalid state

When the application already knows a field is invalid, apply `.is-invalid` and connect an explanatory message:

```html
<label class="form-label" for="username">Username</label>
<input class="form-control is-invalid" id="username" name="username"
  aria-describedby="username-error" aria-invalid="true">
<div class="invalid-feedback" id="username-error">
  This username is already in use. Choose another one.
</div>
```

The error explains the problem and a helpful next step. `aria-describedby` associates the message with the input, and `aria-invalid` communicates its state. Remove the invalid state when the value becomes valid.

## 6. Show a valid state when useful

The `.is-valid` and `.valid-feedback` styles can show a confirmed valid value. Use positive validation feedback only when it helps, such as after a server confirms that a username is available. Avoid adding green borders to every field before the user has interacted with the form.

```html
<input class="form-control is-valid" id="invite-code" value="READY-25"
  aria-describedby="invite-code-status">
<div class="valid-feedback" id="invite-code-status">Code accepted.</div>
```

## 7. Create a summary for multiple errors

For a long form, a summary at the top can tell the user how many problems exist and link to each field. Move focus to the summary or the first invalid field after submission when appropriate. Keep the field-level message in place as well.

Error text should say what is wrong and how to fix it. Avoid generic messages such as “Invalid input” when a specific instruction is possible. Do not rely on red color alone.

## 8. Accessibility and validation checks

- Keep labels visible and associated with controls.
- Show errors in text, not only color or an icon.
- Connect error details with `aria-describedby`.
- Set `aria-invalid="true"` for fields currently known to be invalid.
- Do not show every error before the user tries to submit.
- Keep focus in a useful place after an unsuccessful submission.
- Validate data again on the server.

## 9. Common mistakes

### Adding validation styles before interaction

Wait until submit or another meaningful validation event before displaying all errors.

### Missing feedback relationship

Give the message an ID and connect it with `aria-describedby`.

### Error message does not help

Explain the problem and the correction the user can make.

### Red color is the only cue

Include text and semantic state so the error is understandable without color.

### Trusting client validation

Repeat validation on the server before accepting data.

## 10. Exercises with solutions

### Exercise 1: Explain `novalidate`

Why might a form use `novalidate` while still using `required`?

**Solution:** It prevents browser popup bubbles so custom Bootstrap feedback can be shown, while the constraints remain available to `checkValidity()`.

### Exercise 2: Connect error text

An error has `id="email-error"`. What should the input use?

**Solution:** `aria-describedby="email-error"`.

### Exercise 3: Explain server validation

Why does a form still need server-side validation?

**Solution:** Client checks can be disabled or bypassed. The server must validate before accepting or processing the submitted data.

### Exercise 4: Improve a vague error

Change “Invalid value” for a required email field into a useful message.

**Solution:** “Enter an email address, such as learner@example.test.” Use an example format appropriate to the product.

### Exercise 5: Choose when to show errors

Should all fields appear invalid immediately when the page first loads?

**Solution:** Usually no. Show validation after submission or a relevant interaction so users are not confronted with errors before they begin.

## 11. Solved coding challenge: validated enrollment form

### Challenge

Create a required name and email form with Bootstrap validation feedback. Prevent invalid submission, add `.was-validated` after submit, and explain that the server must validate too.

### Solution

```html
<form class="needs-validation" novalidate>
  <div class="mb-3">
    <label class="form-label" for="student-name">Name</label>
    <input class="form-control" id="student-name" name="name" required>
    <div class="invalid-feedback">Enter your name.</div>
  </div>
  <div class="mb-3">
    <label class="form-label" for="student-email">Email</label>
    <input class="form-control" id="student-email" name="email" type="email" required>
    <div class="invalid-feedback">Enter a valid email address.</div>
  </div>
  <button class="btn btn-primary" type="submit">Enroll</button>
</form>

<script>
  document.querySelectorAll('.needs-validation').forEach((form) => {
    form.addEventListener('submit', (event) => {
      if (!form.checkValidity()) {
        event.preventDefault();
        event.stopPropagation();
      }
      form.classList.add('was-validated');
    });
  });
</script>
```

The browser checks required fields and email format. Bootstrap feedback appears after submission is attempted. The server must still validate the name and email before saving enrollment.

### Verification checklist

- Submit the empty form and confirm the messages appear.
- Enter an invalid email and submit again.
- Enter valid values and confirm browser constraints pass.
- Verify every error is associated with its field and explains a correction.
- Confirm server-side validation handles the submitted data.

## Chapter checkpoint

You are ready to continue when you can show a useful error after an attempted submission and explain the role of both browser and server validation.

## Quick recap

- HTML constraints provide a useful first validation layer.
- `.was-validated` enables Bootstrap validation styles after interaction.
- `.is-invalid` can show a known field-level error.
- Associate error text with the control and explain a fix.
- Server-side validation remains essential.

## References

- [Bootstrap validation](https://getbootstrap.com/docs/5.3/forms/validation/)
