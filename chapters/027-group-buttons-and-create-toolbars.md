# Chapter 027: Group Buttons and Create Toolbars

## What you will learn

You will group related buttons, build a toolbar from several groups, create vertical groups, choose appropriate accessible labels, and distinguish action groups from groups of form choices.

## 1. When to group buttons

Group buttons when they are closely related choices or actions. Examples include:

- Text alignment controls.
- A set of related view options.
- Previous and next navigation.
- A compact group of page actions.

Do not group unrelated actions only to save space. Grouping communicates that controls belong together.

## 2. Create a basic button group

Use `btn-group` around related buttons:

```html
<div class="btn-group" role="group" aria-label="Text alignment">
  <button class="btn btn-outline-secondary" type="button">Left</button>
  <button class="btn btn-outline-secondary" type="button">Center</button>
  <button class="btn btn-outline-secondary" type="button">Right</button>
</div>
```

The `role="group"` identifies the relationship, and `aria-label` gives the group a name. Each button still has its own accessible name.

## 3. Use a visible group label when possible

If a label is visible in the interface, associate the group with it using `aria-labelledby`:

```html
<h2 id="view-label">Choose a view</h2>
<div class="btn-group" role="group" aria-labelledby="view-label">
  <button class="btn btn-outline-primary" type="button">List</button>
  <button class="btn btn-outline-primary" type="button">Cards</button>
</div>
```

This avoids duplicating the group name as hidden text. Choose a label that describes the group purpose.

## 4. Create a toolbar from multiple groups

Use `btn-toolbar` to group button groups into a toolbar:

```html
<div class="btn-toolbar" role="toolbar" aria-label="Document actions">
  <div class="btn-group me-2" role="group" aria-label="File actions">
    <button class="btn btn-outline-secondary" type="button">New</button>
    <button class="btn btn-outline-secondary" type="button">Open</button>
    <button class="btn btn-outline-secondary" type="button">Save</button>
  </div>
  <div class="btn-group" role="group" aria-label="Text formatting">
    <button class="btn btn-outline-secondary" type="button">Bold</button>
    <button class="btn btn-outline-secondary" type="button">Italic</button>
  </div>
</div>
```

The toolbar has an overall accessible name. Each sub-group also has a name. Use `gap` or margin to keep groups visually distinct.

## 5. Create a vertical button group

Add the vertical variant when related actions should stack:

```html
<div class="btn-group-vertical" role="group" aria-label="Lesson navigation">
  <a class="btn btn-outline-primary" href="intro.html">Introduction</a>
  <a class="btn btn-outline-primary" href="grid.html">Grid</a>
  <a class="btn btn-outline-primary" href="forms.html">Forms</a>
</div>
```

These are anchors because they navigate. The vertical group is useful for a compact local navigation area, but a large or complex navigation may be clearer as a labeled navigation list.

## 6. Adjust group size

Button group sizing uses the button size class on the group:

```html
<div class="btn-group btn-group-sm" role="group" aria-label="Small display choices">
  <button class="btn btn-outline-secondary" type="button">Day</button>
  <button class="btn btn-outline-secondary" type="button">Week</button>
</div>
```

Use size variants consistently across the group. Always check that controls remain easy to target and text remains readable.

## 7. Group related form choices

Button-like choices can be built with radio or checkbox inputs styled as buttons. The input provides form semantics and state:

```html
<fieldset>
  <legend class="h6">Choose a display mode</legend>
  <div class="btn-group" role="group" aria-label="Display mode">
    <input class="btn-check" type="radio" name="display-mode" id="mode-list" autocomplete="off" checked>
    <label class="btn btn-outline-primary" for="mode-list">List</label>

    <input class="btn-check" type="radio" name="display-mode" id="mode-grid" autocomplete="off">
    <label class="btn btn-outline-primary" for="mode-grid">Grid</label>
  </div>
</fieldset>
```

The inputs share the same `name`, so only one radio can be selected. Each input has a unique `id`, and its label's `for` attribute points to that input. The fieldset and legend provide a semantic group name.

For multiple independent choices, use checkboxes with distinct names:

```html
<fieldset>
  <legend class="h6">Choose topics</legend>
  <div class="btn-group" role="group" aria-label="Topics">
    <input class="btn-check" type="checkbox" id="topic-grid">
    <label class="btn btn-outline-primary" for="topic-grid">Grid</label>
    <input class="btn-check" type="checkbox" id="topic-forms">
    <label class="btn btn-outline-primary" for="topic-forms">Forms</label>
  </div>
</fieldset>
```

Use a real `fieldset` and `legend` for a group of form choices. A visual button group alone does not provide all of the form grouping semantics.

## 8. Build a toggle group for actions carefully

For action buttons that toggle state, expose the current state:

```html
<div class="btn-group" role="group" aria-label="Text emphasis">
  <button class="btn btn-outline-secondary" type="button" aria-pressed="false">Bold</button>
  <button class="btn btn-outline-secondary" type="button" aria-pressed="false">Italic</button>
</div>
```

Application code must update the pressed state and visual styling when each button changes. Do not set `aria-pressed` permanently to false if the control can become active.

Button groups do not automatically create every keyboard interaction pattern used by complex widgets. Native buttons remain individually reachable with the keyboard. If you implement arrow-key navigation or roving focus, follow the expected interaction model and test it carefully.

## 9. Keep groups responsive

A long toolbar can wrap on small screens:

```html
<div class="d-flex flex-wrap gap-2">
  <div class="btn-group" role="group" aria-label="History">
    <button class="btn btn-outline-secondary" type="button">Undo</button>
    <button class="btn btn-outline-secondary" type="button">Redo</button>
  </div>
  <div class="btn-group" role="group" aria-label="View">
    <button class="btn btn-outline-secondary" type="button">List</button>
    <button class="btn btn-outline-secondary" type="button">Grid</button>
  </div>
</div>
```

The outer flex wrapper can wrap the groups. Test the toolbar at narrow widths so controls do not become too small or overlap.

## 10. Common mistakes

### Missing a group name

Add a visible label with `aria-labelledby` or an accessible label with `aria-label`.

### Grouping unrelated controls

Use separate groups and clear spacing when controls serve different purposes.

### Using buttons for navigation

Use anchors for destinations. Button appearance does not change the element's behavior.

### Using a button group instead of a fieldset

Form choices need proper labels and group semantics. Use `fieldset` and `legend` when they represent one question.

### Forgetting unique input identifiers

Each radio or checkbox needs a unique `id` connected to its label.

### Assuming the group implements keyboard behavior

The group primarily provides layout and styling. Interactive state and specialized keyboard behavior may need implementation.

## 11. Exercises with solutions

### Exercise 1: Name a group

How can you give a button group an accessible name when no visible heading exists?

**Solution:** Add `role="group"` and an `aria-label` that describes its purpose.

### Exercise 2: Choose link or button

A vertical group moves between three lesson pages. Which element should each control use?

**Solution:** Use anchors with real `href` destinations because the items navigate.

### Exercise 3: Radio or checkbox

The user must select exactly one of List or Grid. Which input type should be used?

**Solution:** Use radio inputs with the same `name` value.

### Exercise 4: Multiple choices

The user can select any combination of topics. Which input type should be used?

**Solution:** Use checkboxes, each with a unique `id` and associated label.

### Exercise 5: Toggle state

What should application code update when a toggle button changes state?

**Solution:** Update its visual state and its `aria-pressed` value together.

## 12. Solved coding challenge: accessible view selector

### Challenge

Create a labeled control group that lets a learner select either List or Cards. Only one option may be selected. Associate each label with its input and add a responsive layout around the group.

### Solution

```html
<fieldset class="border-0 p-0">
  <legend class="h6 mb-2">Lesson display</legend>
  <div class="btn-group">
    <input class="btn-check" type="radio" name="lesson-display" id="display-list" checked>
    <label class="btn btn-outline-primary" for="display-list">List</label>

    <input class="btn-check" type="radio" name="lesson-display" id="display-cards">
    <label class="btn btn-outline-primary" for="display-cards">Cards</label>
  </div>
</fieldset>
```

The fieldset groups the choices and the legend names the question. Both radio inputs share a name, so selecting one deselects the other. Each label is connected to its input. The Bootstrap classes provide the button-like appearance.

### How to verify it

- Click each label and confirm its radio input becomes selected.
- Use the keyboard to reach and change the radio choice.
- Confirm the group has a visible legend.
- Confirm each input and label pair has a unique identifier.

## Chapter checkpoint

You are ready for Chapter 028 if you can build a named button group, distinguish grouped actions from grouped form choices, and connect radio and checkbox labels correctly.

## Quick recap

- Use `btn-group` for related controls and `btn-toolbar` for multiple groups.
- Name groups for assistive technology.
- Use anchors for navigation and buttons for actions.
- Use fieldset and legend for related form choices.
- Radio inputs with the same name make a single-choice group; checkboxes allow multiple choices.
- Keep toggle state synchronized and test keyboard access.

## References

- [Bootstrap button groups](https://getbootstrap.com/docs/5.3/components/button-group/)
