# Chapter 034: Build Collapsible Sections and Accordions

## What you will learn

You will create collapsible content, build a Bootstrap accordion, connect each control to the correct panel, and decide whether multiple sections may stay open at once.

## 1. Collapse and accordion concepts

A collapse hides or reveals a region of content. An accordion is a group of related collapsible sections that commonly allows one panel to stay open at a time. Use these patterns for secondary details, frequently asked questions, or compact settings. Do not hide information that a visitor must notice immediately.

## 2. Make one collapsible section

```html
<button class="btn btn-outline-primary" type="button"
  data-bs-toggle="collapse" data-bs-target="#lesson-details"
  aria-expanded="false" aria-controls="lesson-details">
  Show lesson details
</button>

<div class="collapse mt-3" id="lesson-details">
  <div class="card card-body">
    This lesson introduces the grid and responsive breakpoints.
  </div>
</div>
```

The button's target points to the panel ID. `aria-controls` names that panel and `aria-expanded` reports whether it is open. Bootstrap updates the expanded state as the user activates the control. The collapse plugin needs Bootstrap JavaScript.

## 3. Build an accordion group

```html
<div class="accordion" id="course-faq">
  <div class="accordion-item">
    <h2 class="accordion-header" id="faq-heading-one">
      <button class="accordion-button" type="button"
        data-bs-toggle="collapse" data-bs-target="#faq-panel-one"
        aria-expanded="true" aria-controls="faq-panel-one">
        What should I know first?
      </button>
    </h2>
    <div id="faq-panel-one" class="accordion-collapse collapse show"
      aria-labelledby="faq-heading-one" data-bs-parent="#course-faq">
      <div class="accordion-body">
        Start with basic HTML structure and simple CSS selectors.
      </div>
    </div>
  </div>

  <div class="accordion-item">
    <h2 class="accordion-header" id="faq-heading-two">
      <button class="accordion-button collapsed" type="button"
        data-bs-toggle="collapse" data-bs-target="#faq-panel-two"
        aria-expanded="false" aria-controls="faq-panel-two">
        Do I need JavaScript?
      </button>
    </h2>
    <div id="faq-panel-two" class="accordion-collapse collapse"
      aria-labelledby="faq-heading-two" data-bs-parent="#course-faq">
      <div class="accordion-body">
        JavaScript is needed for the accordion interaction plugin.
      </div>
    </div>
  </div>
</div>
```

The first item starts open because its panel has `show` and its button does not have `collapsed`. Its `aria-expanded` value is `true`. The second starts closed, so it has `collapsed` and `aria-expanded="false"`.

## 4. Decide whether panels close each other

The `data-bs-parent` attribute connects a panel to its accordion container. With the same parent selector on each panel, opening one panel closes another in that group. If you omit the parent relationship, panels can generally be opened independently. Choose the behavior that suits the content and make it predictable.

Keep all IDs unique on the page. Every button target, `aria-controls`, `aria-labelledby`, and parent selector must point to the intended element.

## 5. Use proper heading structure

Place each accordion button inside a heading element at a level that fits the page outline. The heading gives the question or section a navigable structure. Do not choose a heading level only because its default font size looks right. Use CSS classes for visual sizing.

The button should contain a concise title. Put the expandable answer in the associated panel. Avoid interactive controls inside the heading button.

## 6. Create an always-open accordion style

An accordion container can be styled without forcing panels to close one another. For independent panels, omit `data-bs-parent`:

```html
<div class="accordion" id="independent-topics">
  <div class="accordion-item">
    <h2 class="accordion-header" id="topic-heading-a">
      <button class="accordion-button collapsed" type="button"
        data-bs-toggle="collapse" data-bs-target="#topic-panel-a"
        aria-expanded="false" aria-controls="topic-panel-a">
        Topic A
      </button>
    </h2>
    <div id="topic-panel-a" class="accordion-collapse collapse"
      aria-labelledby="topic-heading-a">
      <div class="accordion-body">Details for Topic A.</div>
    </div>
  </div>
</div>
```

Each panel can remain open while another opens. This is useful when learners may compare several groups at once.

## 7. Consider content and accessibility

- Give each control clear visible text that describes the content it reveals.
- Keep focus visible when the control is reached by keyboard.
- Verify the expanded state changes as the panel opens and closes.
- Make sure hidden content is not accidentally focusable while collapsed.
- Test the interaction with keyboard and touch input.
- Keep important instructions visible if users need them before taking an action.

Bootstrap provides much of the interaction and state handling, but the page author must provide meaningful labels, correct relationships, and useful content.

## 8. Common mistakes

### Target and ID do not match

`data-bs-target="#panel-a"` must point to an element with `id="panel-a"`.

### Initial state is inconsistent

An initially open panel needs `show`, an uncollapsed button, and `aria-expanded="true"`. A closed panel should begin with the matching closed state.

### Duplicate IDs

Repeated IDs can make controls open the wrong panel. Give every panel and heading a unique identifier.

### Missing JavaScript

The component styles can render, but collapse behavior needs Bootstrap's JavaScript plugin.

### Misusing headings

Pick the heading level based on the document outline, then style its appearance separately.

## 9. Exercises with solutions

### Exercise 1: Match the target

The trigger targets `#shipping-panel`. What ID must the panel have?

**Solution:** `id="shipping-panel"`.

### Exercise 2: Set the initial state

The panel should start open. Name the relevant initial values.

**Solution:** Add `show` to the panel, remove `collapsed` from its button, and set the button's `aria-expanded` to `true`.

### Exercise 3: Allow independent panels

What should you do with `data-bs-parent` if each panel may remain open independently?

**Solution:** Omit `data-bs-parent` from the panels.

### Exercise 4: Identify a repeated ID problem

Why is it a problem if two accordion panels both use `id="answer"`?

**Solution:** IDs must be unique. A selector can point ambiguously to the wrong panel, and relationships become unreliable.

### Exercise 5: Diagnose no response

The panel is correctly targeted but does not open. Name two likely checks.

**Solution:** Confirm the Bootstrap JavaScript bundle is loaded and check the browser console for errors. Also confirm the button has `data-bs-toggle="collapse"`.

## 10. Solved coding challenge: course FAQ

### Challenge

Create two FAQ items. The first starts open. Opening the second should close the first. Use unique IDs, semantic headings, and correct expanded-state attributes.

### Solution

```html
<div class="accordion" id="course-faq">
  <div class="accordion-item">
    <h2 class="accordion-header" id="faq-start-heading">
      <button class="accordion-button" type="button"
        data-bs-toggle="collapse" data-bs-target="#faq-start-panel"
        aria-expanded="true" aria-controls="faq-start-panel">
        How do I begin?
      </button>
    </h2>
    <div id="faq-start-panel" class="accordion-collapse collapse show"
      aria-labelledby="faq-start-heading" data-bs-parent="#course-faq">
      <div class="accordion-body">Read the first lesson and try its examples.</div>
    </div>
  </div>

  <div class="accordion-item">
    <h2 class="accordion-header" id="faq-help-heading">
      <button class="accordion-button collapsed" type="button"
        data-bs-toggle="collapse" data-bs-target="#faq-help-panel"
        aria-expanded="false" aria-controls="faq-help-panel">
        How do I get help?
      </button>
    </h2>
    <div id="faq-help-panel" class="accordion-collapse collapse"
      aria-labelledby="faq-help-heading" data-bs-parent="#course-faq">
      <div class="accordion-body">Review the examples, then isolate the smallest failing case.</div>
    </div>
  </div>
</div>
```

The shared parent selector makes the panels mutually exclusive. The IDs are unique and each button's relationships match its panel.

### Verification checklist

- The first answer is visible on initial load.
- Opening the second answer closes the first.
- The expanded state is correct before and after activation.
- Keyboard focus can reach and operate each button.
- The Bootstrap JavaScript bundle is loaded.

## Chapter checkpoint

You are ready to continue when you can build a collapse panel, explain how `data-bs-parent` changes accordion behavior, and keep the button, panel, and accessibility states synchronized.

## Quick recap

- Collapse reveals or hides a content region.
- An accordion groups related collapse panels.
- `data-bs-parent` makes panels in a group close each other.
- Match IDs, selectors, ARIA relationships, and initial states.
- Use semantic headings and test keyboard interaction.

## References

- [Bootstrap accordion](https://getbootstrap.com/docs/5.3/components/accordion/)
