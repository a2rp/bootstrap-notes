# Chapter 035: Create Carousels and Sliders

## What you will learn

You will build a Bootstrap carousel, add slides and controls, label each slide for assistive technology, and decide when automatic movement is appropriate.

## 1. What a carousel is

A carousel presents one item from a sequence at a time. It is often used for a small gallery or a set of featured items. Each slide can contain an image and a caption. Carousels hide content, so they are a poor choice when every item must be noticed or compared at once. A simple grid is often easier to use.

## 2. Create a minimal carousel

```html
<div id="feature-carousel" class="carousel slide">
  <div class="carousel-inner">
    <div class="carousel-item active">
      <div class="p-5 bg-primary text-white">
        <h2>Build a strong foundation</h2>
        <p>Start with a small lesson and practice each idea.</p>
      </div>
    </div>
    <div class="carousel-item">
      <div class="p-5 bg-dark text-white">
        <h2>Practice responsive layouts</h2>
        <p>Try the same page at narrow and wide viewport sizes.</p>
      </div>
    </div>
  </div>
</div>
```

The `.carousel-inner` contains slides and exactly one slide should be active when the carousel initializes. This minimal version has no controls, so add controls before expecting a visitor to move between slides.

## 3. Add previous and next controls

```html
<div id="feature-carousel" class="carousel slide" aria-label="Featured lessons">
  <div class="carousel-inner">
    <div class="carousel-item active">
      <div class="p-5 bg-primary text-white"><h2>Start with layout</h2></div>
    </div>
    <div class="carousel-item">
      <div class="p-5 bg-dark text-white"><h2>Build useful components</h2></div>
    </div>
  </div>

  <button class="carousel-control-prev" type="button"
    data-bs-target="#feature-carousel" data-bs-slide="prev">
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Previous slide</span>
  </button>
  <button class="carousel-control-next" type="button"
    data-bs-target="#feature-carousel" data-bs-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Next slide</span>
  </button>
</div>
```

Both controls target the carousel ID. Their icon spans are decorative, while the visually hidden text gives each button an accessible name.

## 4. Add slide indicators

Indicators let users select a slide directly. Each indicator needs a target, the slide index, and an accessible name. The active indicator should match the active slide.

```html
<div class="carousel-indicators">
  <button type="button" data-bs-target="#feature-carousel" data-bs-slide-to="0"
    class="active" aria-current="true" aria-label="Slide 1"></button>
  <button type="button" data-bs-target="#feature-carousel" data-bs-slide-to="1"
    aria-label="Slide 2"></button>
</div>
```

Place the indicators inside the carousel element. Keep the indices in order, beginning at zero.

## 5. Add images with useful alternatives

```html
<div class="carousel-item active">
  <img src="images/workshop.jpg" class="d-block w-100"
    alt="Learners working together at a table">
  <div class="carousel-caption d-none d-md-block">
    <h2>Learn by building</h2>
    <p>Practice with a small project.</p>
  </div>
</div>
```

Write alternative text that communicates the image's purpose. If an image only decorates text that already gives the same information, an empty `alt=""` may be appropriate. Ensure captions remain readable over the image. Add a contrast overlay or place captions outside the image when needed.

## 6. Load the JavaScript plugin

Carousel controls and indicators rely on Bootstrap JavaScript. Use a bundle compatible with the CSS version. When a control does nothing, check the target ID, data attributes, loaded script, and browser console. If there are multiple carousels on a page, give each one a unique ID and ensure every control targets the correct one.

## 7. Automatic cycling and motion

Carousels can be configured to advance automatically, but automatic movement may distract readers, interrupt interaction, or make content difficult to consume. Prefer manual controls unless automatic cycling is required. If auto-cycling is used, provide a clear pause mechanism, avoid rapid movement, respect reduced-motion preferences, and do not move focus unexpectedly.

Bootstrap's carousel options and reduced-motion behavior can vary with the installed release and configuration. Test the behavior instead of assuming that one markup option solves every accessibility concern. Keep all content available elsewhere when it is important.

## 8. Keep the experience usable

- Provide previous and next buttons with clear names.
- Make indicators understandable and operable.
- Keep text contrast high over each slide.
- Avoid putting essential instructions only in a slide that may be skipped.
- Test with keyboard, touch, and a narrow viewport.
- Avoid abrupt or continuous movement that users cannot stop.

## 9. Common mistakes

### No active slide

Mark the initial slide with `active`. Ensure the carousel starts in a valid state.

### Controls point to the wrong carousel

The value in `data-bs-target` must match the intended carousel's unique ID.

### Missing accessible names

Icon-only previous and next buttons need text alternatives, such as visually hidden labels.

### Indicator index mismatch

The first slide uses index `0`, the next uses `1`, and so on.

### Automatic movement without a pause option

Users need control over moving content. Consider manual navigation or provide a clear pause interaction.

### Low contrast captions

Check text over every image, not just the first slide. Use a backing surface or overlay if the text is difficult to read.

## 10. Exercises with solutions

### Exercise 1: Identify the initial slide

Which slide should have the `active` class when the carousel first loads?

**Solution:** The one slide that should be visible initially. The example assigns `active` to the first slide.

### Exercise 2: Match a control target

If the carousel has `id="gallery"`, what should its next button target?

**Solution:** `data-bs-target="#gallery"`.

### Exercise 3: Name an icon button

How can a screen reader identify a previous control whose icon has no text?

**Solution:** Include a visually hidden label such as `Previous slide` inside the button.

### Exercise 4: Fix an indicator index

What index should select the third slide?

**Solution:** `data-bs-slide-to="2"`, because counting starts at zero.

### Exercise 5: Assess automatic cycling

Name two considerations before enabling automatic movement.

**Solution:** Provide a way to pause it and respect reduced-motion preferences. Also avoid rapid transitions and keep important content accessible without waiting for a slide.

## 11. Solved coding challenge: three-slide feature carousel

### Challenge

Build a three-slide text carousel with one active slide, previous and next controls, and direct indicators. Give the carousel an accessible name and make each control target the correct component.

### Solution

```html
<div id="lesson-carousel" class="carousel slide" aria-label="Featured lessons">
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#lesson-carousel" data-bs-slide-to="0"
      class="active" aria-current="true" aria-label="Slide 1"></button>
    <button type="button" data-bs-target="#lesson-carousel" data-bs-slide-to="1"
      aria-label="Slide 2"></button>
    <button type="button" data-bs-target="#lesson-carousel" data-bs-slide-to="2"
      aria-label="Slide 3"></button>
  </div>

  <div class="carousel-inner">
    <div class="carousel-item active"><div class="p-5 bg-primary text-white"><h2>Learn layout</h2></div></div>
    <div class="carousel-item"><div class="p-5 bg-success text-white"><h2>Style components</h2></div></div>
    <div class="carousel-item"><div class="p-5 bg-dark text-white"><h2>Test your page</h2></div></div>
  </div>

  <button class="carousel-control-prev" type="button"
    data-bs-target="#lesson-carousel" data-bs-slide="prev">
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Previous slide</span>
  </button>
  <button class="carousel-control-next" type="button"
    data-bs-target="#lesson-carousel" data-bs-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Next slide</span>
  </button>
</div>
```

The slide and indicator order agree. There is one active slide and one current indicator. The controls target the unique carousel ID, and each icon-only control has an accessible name.

### Verification checklist

- Confirm the Bootstrap JavaScript bundle is loaded.
- Move forward and backward with the controls.
- Select each slide with its indicator.
- Operate controls with a keyboard and touch input.
- Check text contrast and whether motion can be paused or avoided.

## Chapter checkpoint

You are ready to continue when you can create a carousel with correctly targeted controls, useful slide alternatives, and a deliberate motion policy.

## Quick recap

- A carousel shows one item from a sequence at a time.
- Mark the initial slide active and use matching indicator indices.
- Previous, next, and indicator controls target the carousel ID.
- Name icon-only controls and provide useful image alternatives.
- Prefer manual movement or provide pause control for automatic cycling.

## References

- [Bootstrap carousel](https://getbootstrap.com/docs/5.3/components/carousel/)
