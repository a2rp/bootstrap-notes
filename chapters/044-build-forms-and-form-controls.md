# Chapter 044: Build Forms and Form Controls

## What you will learn

You will build a structured form with Bootstrap classes, connect labels to inputs, choose suitable controls, and group fields so a form is easy to understand and complete.

## 1. Start with a semantic form

```html
<form action="/enroll" method="post">
  <div class="mb-3">
    <label class="form-label" for="learner-name">Name</label>
    <input class="form-control" id="learner-name" name="name" type="text">
  </div>
  <button class="btn btn-primary" type="submit">Enroll</button>
</form>
```

The `form` groups related controls. A label's `for` value must match the input's unique `id`. The `name` attribute is the key used when form data is submitted. Bootstrap classes style the controls but do not replace HTML semantics.

## 2. Choose an input type

Use an input type that matches the expected value:

```html
<label class="form-label" for="email">Email address</label>
<input class="form-control" id="email" name="email" type="email" autocomplete="email">

<label class="form-label" for="start-date">Start date</label>
<input class="form-control" id="start-date" name="startDate" type="date">

<label class="form-label" for="hours">Weekly hours</label>
<input class="form-control" id="hours" name="hours" type="number" min="1" max="40">
```

Types help browsers present appropriate controls and basic validation. They do not guarantee that submitted data is valid or safe. Validate on the server as well.

## 3. Add a multiline text area

```html
<div class="mb-3">
  <label class="form-label" for="goal">Learning goal</label>
  <textarea class="form-control" id="goal" name="goal" rows="4"></textarea>
</div>
```

Use a textarea for longer text. Set a useful number of visible rows and provide instructions if there is a length limit.

## 4. Create a select menu

```html
<div class="mb-3">
  <label class="form-label" for="level">Experience level</label>
  <select class="form-select" id="level" name="level">
    <option value="">Choose a level</option>
    <option value="beginner">Beginner</option>
    <option value="intermediate">Intermediate</option>
    <option value="advanced">Advanced</option>
  </select>
</div>
```

The `form-select` class styles a select control. Choose an initial option that makes the expected choice clear. For a required selection, combine a suitable empty option with the `required` attribute and useful validation feedback.

## 5. Use checkboxes for independent choices

Checkboxes are useful when users may select multiple options:

```html
<fieldset class="mb-3">
  <legend class="fs-6">Topics of interest</legend>
  <div class="form-check">
    <input class="form-check-input" type="checkbox" id="topic-layout" name="topics" value="layout">
    <label class="form-check-label" for="topic-layout">Responsive layout</label>
  </div>
  <div class="form-check">
    <input class="form-check-input" type="checkbox" id="topic-forms" name="topics" value="forms">
    <label class="form-check-label" for="topic-forms">Forms</label>
  </div>
</fieldset>
```

Use a `fieldset` and `legend` to name a related group. Every checkbox needs its own ID and label. Reusing a `name` with different values is common for a group of choices.

## 6. Use radio buttons for one choice

Radio buttons allow one selection from a group. Give related radio controls the same `name` and unique values:

```html
<fieldset class="mb-3">
  <legend class="fs-6">Preferred pace</legend>
  <div class="form-check">
    <input class="form-check-input" type="radio" name="pace" id="pace-steady" value="steady">
    <label class="form-check-label" for="pace-steady">Steady</label>
  </div>
  <div class="form-check">
    <input class="form-check-input" type="radio" name="pace" id="pace-intensive" value="intensive">
    <label class="form-check-label" for="pace-intensive">Intensive</label>
  </div>
</fieldset>
```

Different names would allow both choices to be selected, which would not match this question.

## 7. Add range and file controls

```html
<label class="form-label" for="confidence">Confidence: 3</label>
<input class="form-range" id="confidence" name="confidence" type="range" min="1" max="5" value="3">

<label class="form-label" for="attachment">Attach a project file</label>
<input class="form-control" id="attachment" name="attachment" type="file">
```

Use a range input when approximate selection is suitable, and display its current value if the exact choice matters. Tell users which file types or sizes are accepted. Validate uploaded files on the server.

## 8. Organize a complete form

Group related fields together, use concise labels, and place instructions near the control they explain. Avoid using placeholder text as a label. For long forms, divide content into meaningful sections with headings or fieldsets.

```html
<div class="mb-3">
  <label class="form-label" for="display-name">Display name</label>
  <input class="form-control" id="display-name" name="displayName" type="text"
    aria-describedby="name-help">
  <div class="form-text" id="name-help">This name appears on your learner profile.</div>
</div>
```

`aria-describedby` connects additional help text to the input. It does not replace the visible label.

## 9. Accessibility and form behavior

- Associate every control with a label.
- Group related choices with `fieldset` and `legend`.
- Use unique IDs and meaningful names.
- Keep keyboard focus visible and in a logical order.
- Tell users which fields are required and why.
- Do not communicate errors by color alone.
- Validate submitted data on the server, even if the browser also checks it.

## 10. Common mistakes

### Placeholder used as the only label

Placeholder text disappears during entry and is not a reliable label. Add a `<label>`.

### Duplicate IDs

Every `id` must be unique so labels and descriptions connect to the right control.

### Radio choices with different names

Radio controls in the same single-choice group must share a `name`.

### Checkbox used for one-of-many selection

Use radios when only one option may be selected.

### Relying on browser validation alone

Validate on the server because clients can bypass browser checks.

## 11. Exercises with solutions

### Exercise 1: Connect a label

The input uses `id="phone"`. What should its label's `for` attribute be?

**Solution:** `for="phone"`.

### Exercise 2: Choose checkbox or radio

The user may select several topics. Which control is suitable?

**Solution:** Checkboxes.

### Exercise 3: Choose radio or select

The user must choose exactly one learning pace from two visible options. Which control is suitable?

**Solution:** Radio buttons with the same `name`.

### Exercise 4: Group related choices

Which elements give a checkbox group a shared label?

**Solution:** A `fieldset` containing the controls and a `legend` describing the group.

### Exercise 5: Explain `name`

Why does an input need a `name` attribute for form submission?

**Solution:** The name is the key under which the input value is submitted.

## 12. Solved coding challenge: course enrollment form

### Challenge

Build a short enrollment form with a name, email, course select, two independent topic checkboxes, and a submit button. Connect every label and group the checkboxes.

### Solution

```html
<form action="/enroll" method="post">
  <div class="mb-3">
    <label class="form-label" for="enroll-name">Name</label>
    <input class="form-control" id="enroll-name" name="name" type="text" required>
  </div>
  <div class="mb-3">
    <label class="form-label" for="enroll-email">Email</label>
    <input class="form-control" id="enroll-email" name="email" type="email" required>
  </div>
  <div class="mb-3">
    <label class="form-label" for="enroll-course">Course</label>
    <select class="form-select" id="enroll-course" name="course" required>
      <option value="">Choose a course</option>
      <option value="layout">Responsive layout</option>
      <option value="forms">Forms</option>
    </select>
  </div>
  <fieldset class="mb-3">
    <legend class="fs-6">Topics of interest</legend>
    <div class="form-check">
      <input class="form-check-input" type="checkbox" id="interest-grid" name="interests" value="grid">
      <label class="form-check-label" for="interest-grid">Grid</label>
    </div>
    <div class="form-check">
      <input class="form-check-input" type="checkbox" id="interest-forms" name="interests" value="forms">
      <label class="form-check-label" for="interest-forms">Forms</label>
    </div>
  </fieldset>
  <button class="btn btn-primary" type="submit">Enroll</button>
</form>
```

Every control has a unique ID and associated label. The checkboxes share a name because they submit multiple values for one field, while each has its own value.

### Verification checklist

- Click each label and confirm it focuses or toggles its control.
- Use Tab and arrow keys to navigate controls.
- Confirm the select has an understandable initial prompt.
- Check that the form can be submitted and that server-side validation exists.

## Chapter checkpoint

You are ready to continue when you can choose suitable controls, connect labels, and group related selections semantically.

## Quick recap

- Bootstrap form classes style native controls.
- Labels, IDs, and names have different jobs and should be set correctly.
- Use checkboxes for multiple choices and radios for one choice.
- Group related controls with fieldsets and legends.
- Browser checks help users, but server-side validation is still required.

## References

- [Bootstrap forms](https://getbootstrap.com/docs/5.3/forms/overview/)
