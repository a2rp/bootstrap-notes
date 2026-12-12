# Chapter 069: Build a Validated Contact Form Project

## Project goal

Build a responsive contact form with required fields, browser constraints, Bootstrap validation feedback, and a clear status message. This project demonstrates front-end feedback only. A real application must validate and process submissions on a server.

## 1. Prepare the project

```text
contact-form/
  index.html
  styles.css
  assets/
    bootstrap.min.css
    bootstrap.bundle.min.js
```

Use matching local Bootstrap assets. No Bootstrap JavaScript plugin is required for the validation example itself, but the project can still load the bundle if the site uses other interactive components.

## 2. Create the contact form

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Contact the course team</title>
    <link rel="stylesheet" href="assets/bootstrap.min.css">
    <link rel="stylesheet" href="styles.css">
  </head>
  <body class="bg-body-tertiary">
    <main class="container py-5">
      <div class="row justify-content-center">
        <div class="col-12 col-md-10 col-lg-8 col-xl-7">
          <section class="card shadow-sm" aria-labelledby="contact-title">
            <div class="card-body p-4 p-lg-5">
              <p class="text-primary fw-semibold mb-2">WE ARE HERE TO HELP</p>
              <h1 id="contact-title" class="h2">Send a message</h1>
              <p id="form-intro" class="text-body-secondary">
                Share your question and the team will follow up.
              </p>

              <div id="form-summary" class="alert alert-danger d-none" role="alert" tabindex="-1">
                Check the highlighted fields and correct the information before continuing.
              </div>
              <p id="form-status" class="visually-hidden" role="status" aria-live="polite"></p>

              <form id="contact-form" class="needs-validation" novalidate aria-describedby="form-intro">
                <div class="row g-3">
                  <div class="col-12 col-sm-6">
                    <label class="form-label" for="contact-name">Name</label>
                    <input class="form-control" id="contact-name" name="name" type="text"
                      autocomplete="name" required minlength="2" aria-describedby="name-error">
                    <div class="invalid-feedback" id="name-error">Enter a name with at least 2 characters.</div>
                  </div>
                  <div class="col-12 col-sm-6">
                    <label class="form-label" for="contact-email">Email address</label>
                    <input class="form-control" id="contact-email" name="email" type="email"
                      autocomplete="email" required aria-describedby="email-error">
                    <div class="invalid-feedback" id="email-error">Enter a valid email address.</div>
                  </div>
                  <div class="col-12">
                    <label class="form-label" for="contact-topic">Topic</label>
                    <select class="form-select" id="contact-topic" name="topic" required
                      aria-describedby="topic-error">
                      <option value="">Choose a topic</option>
                      <option value="course">Course content</option>
                      <option value="account">Account question</option>
                      <option value="other">Something else</option>
                    </select>
                    <div class="invalid-feedback" id="topic-error">Choose a topic.</div>
                  </div>
                  <div class="col-12">
                    <label class="form-label" for="contact-message">Message</label>
                    <textarea class="form-control" id="contact-message" name="message"
                      rows="5" required minlength="10" aria-describedby="message-help message-error"></textarea>
                    <div class="form-text" id="message-help">Write at least 10 characters. Do not include sensitive information.</div>
                    <div class="invalid-feedback" id="message-error">Write a message with at least 10 characters.</div>
                  </div>
                  <div class="col-12">
                    <div class="form-check">
                      <input class="form-check-input" id="contact-consent" name="consent"
                        type="checkbox" required aria-describedby="consent-error">
                      <label class="form-check-label" for="contact-consent">
                        I agree to be contacted about this message.
                      </label>
                      <div class="invalid-feedback" id="consent-error">Select this option before continuing.</div>
                    </div>
                  </div>
                  <div class="col-12 d-flex flex-column flex-sm-row gap-2">
                    <button class="btn btn-primary" type="submit">Review message</button>
                    <button class="btn btn-outline-secondary" type="reset">Clear form</button>
                  </div>
                </div>
              </form>
            </div>
          </section>
        </div>
      </div>
    </main>

    <script>
      const contactForm = document.getElementById('contact-form');
      const formSummary = document.getElementById('form-summary');
      const formStatus = document.getElementById('form-status');

      contactForm.addEventListener('submit', (event) => {
        event.preventDefault();
        contactForm.classList.add('was-validated');

        if (!contactForm.checkValidity()) {
          formSummary.classList.remove('d-none');
          formSummary.focus();
          formStatus.textContent = 'The form has errors. Review the highlighted fields.';
          return;
        }

        formSummary.classList.add('d-none');
        formStatus.textContent = 'The example form passed browser checks. It has not been sent to a server.';
      });

      contactForm.addEventListener('reset', () => {
        contactForm.classList.remove('was-validated');
        formSummary.classList.add('d-none');
        formStatus.textContent = '';
      });
    </script>
  </body>
</html>
```

The submit handler intentionally does not send data. It reports a local demonstration result. Connect the form to a secure server endpoint before presenting it as a working contact form.

## 3. Understand validation behavior

- `required` checks that a value is supplied.
- `type="email"` checks a basic email format.
- `minlength` checks a text length constraint.
- `.was-validated` enables Bootstrap's validation styles after submission.
- `.invalid-feedback` explains a field-specific correction.
- `checkValidity()` determines whether browser constraints pass.

The browser's checks improve user feedback but are not a security boundary. Server code must validate type, length, permissions, and expected values before processing.

## 4. Keep the form responsive and accessible

The name and email fields share a row from the small breakpoint, while other fields use the full width. Each input has a visible label. Error text is connected to its control, and the summary receives focus after an invalid submit so keyboard users are informed.

Test that error text appears in a useful order and does not get clipped. Use color as a supporting signal, not the only explanation.

## 5. Test the form

1. Submit with all fields blank and confirm the summary and field messages appear.
2. Enter a one-character name and an invalid email.
3. Leave the topic at its prompt and verify it is rejected.
4. Enter a short message and leave consent unchecked.
5. Correct every field and confirm the example status says it passed browser checks, not that it was sent.
6. Press Clear and confirm validation states reset.
7. Test at phone width and with keyboard only.

## 6. Common project issues

### Errors show before submit

Add `.was-validated` only after a submission attempt.

### Message appears only by color

Keep visible error text and connect it to the affected field.

### Form reports success without sending

Describe the result honestly. A local check is not a server submission.

### Input value trusted on the server

Validate all fields again on the server before storage or action.

### Reset leaves old status text

Reset validation classes, summary visibility, and status content along with native field values.

## 7. Project exercises with solutions

### Exercise 1: Add a phone field

How should a telephone field be declared and labeled?

**Solution:** Add a unique ID, `type="tel"`, a meaningful `name`, and a visible label whose `for` matches the ID. Add a format constraint only if the expected format is clearly described.

### Exercise 2: Connect an error

What should an input use if its error element has `id="email-error"`?

**Solution:** Include `aria-describedby="email-error"` on the input.

### Exercise 3: Report several errors

What should the summary do after invalid submission?

**Solution:** Become visible, explain that fields need correction, and receive focus or provide links to the invalid fields.

### Exercise 4: Secure the endpoint

Where must the form values be checked before being accepted?

**Solution:** On the server, even if browser constraints pass.

## 8. Solved coding challenge: add a character limit

### Challenge

Limit the message to 500 characters and provide visible guidance. Keep the limit understandable and enforce it on both client and server.

### Solution

Update the textarea and helper text:

```html
<textarea class="form-control" id="contact-message" name="message"
  rows="5" required minlength="10" maxlength="500"
  aria-describedby="message-help message-error"></textarea>
<div class="form-text" id="message-help">
  Write 10 to 500 characters. Do not include sensitive information.
</div>
<div class="invalid-feedback" id="message-error">
  Write a message between 10 and 500 characters.
</div>
```

The browser constraint blocks values outside the length range and the visible instructions tell users about the limit. The server must enforce the same rule independently.

## Final review

- Labels, hints, errors, and summary are connected.
- Invalid and valid states are tested with keyboard and touch.
- The form does not claim a server submission unless one occurs.
- Server-side validation and secure processing are planned.
- The layout works at phone and desktop widths.

## Quick recap

- Browser validation gives immediate feedback but is not security.
- Show field-specific messages after a submit attempt.
- Associate help and errors with their controls.
- Tell users honestly whether the form was sent or only checked locally.
- Validate and process values on a server in a real application.

## References

- [Bootstrap forms and validation](https://getbootstrap.com/docs/5.3/forms/validation/)
