# Chapter 066: Build a Responsive Profile Card Project

## Project goal

Build a profile card that presents a person's photo, role, short introduction, skills, and contact action. The card should fit a narrow phone and a wide page, use accessible labels, and remain readable with long content.

## 1. Prepare the project

Create a project folder with this structure:

```text
profile-card/
  index.html
  styles.css
  images/
    learner.jpg
  assets/
    bootstrap.min.css
```

Use a local Bootstrap stylesheet that matches the project version. Place a suitable profile image in `images/learner.jpg`. If you do not have an image, use a local neutral placeholder image and update the alternative text accordingly.

## 2. Build the page markup

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Learner profile</title>
    <link rel="stylesheet" href="assets/bootstrap.min.css">
    <link rel="stylesheet" href="styles.css">
  </head>
  <body class="bg-body-tertiary">
    <main class="container py-5">
      <div class="row justify-content-center">
        <div class="col-12 col-sm-10 col-md-8 col-lg-6 col-xl-5">
          <article class="card profile-card shadow-sm">
            <img class="card-img-top profile-card__photo" src="images/learner.jpg"
              width="900" height="600" alt="Learner working on a laptop">
            <div class="card-body p-4">
              <p class="text-primary fw-semibold mb-2">FRONT-END LEARNER</p>
              <h1 class="card-title h2">Asha Sharma</h1>
              <p class="card-text text-body-secondary">
                I enjoy turning clear ideas into friendly, responsive web experiences.
              </p>

              <h2 class="h6 mt-4">Current focus</h2>
              <ul class="list-inline mb-4">
                <li class="list-inline-item"><span class="badge text-bg-primary">HTML</span></li>
                <li class="list-inline-item"><span class="badge text-bg-primary">CSS</span></li>
                <li class="list-inline-item"><span class="badge text-bg-primary">Bootstrap</span></li>
              </ul>

              <div class="d-flex flex-column flex-sm-row gap-2">
                <a class="btn btn-primary" href="mailto:asha@example.test">Contact Asha</a>
                <a class="btn btn-outline-secondary" href="projects.html">View projects</a>
              </div>
            </div>
          </article>
        </div>
      </div>
    </main>
  </body>
</html>
```

The grid centers the card and changes its maximum width at larger breakpoints. On a small phone, the card uses the available width. The buttons stack by default and sit side by side from the small breakpoint.

## 3. Add project-specific styles

```css
body {
  min-height: 100vh;
}

.profile-card {
  overflow: hidden;
}

.profile-card__photo {
  width: 100%;
  height: auto;
  aspect-ratio: 3 / 2;
  object-fit: cover;
}

.profile-card .card-body {
  overflow-wrap: anywhere;
}
```

Bootstrap handles the grid and component styling. The custom stylesheet only adds project-specific image and text behavior. `object-fit: cover` crops an image to fill its frame, so check that the face or other important subject remains visible.

## 4. Check accessible content

- Keep one main page heading in the card.
- Use an alt description that matches the actual image.
- Keep the skill badges readable as text, not just color.
- Use real links for destinations and actions.
- Ensure buttons have visible focus and enough space to activate.
- Confirm the email link works with the intended contact address.

If the photo is decorative and the person's name immediately follows, use empty alt text instead. Choose based on whether the photo adds information.

## 5. Test responsive behavior

1. Check a narrow phone width. Confirm the card fits and text wraps.
2. Check around the small and medium breakpoints. Confirm the card does not become too wide.
3. Check desktop width. Confirm the card remains centered and focused.
4. Zoom the page and verify no content or buttons are clipped.
5. Replace the sample introduction with a long one and inspect wrapping.
6. Navigate by keyboard and check focus visibility.

## 6. Common project issues

### Bootstrap stylesheet not found

Check the local asset path and confirm the compiled CSS exists.

### Image appears stretched

Use intrinsic dimensions and `object-fit: cover` only when cropping is acceptable.

### Card fills too much desktop space

Adjust the largest grid column class or set a sensible maximum width.

### Button row overflows on mobile

Keep the default stacked layout and only use a horizontal row at a width where both actions fit.

### Low contrast secondary text

Check text against the card surface and adjust the theme or style if necessary.

## 7. Project exercises with solutions

### Exercise 1: Add a location

Add a line that identifies the learner's city without creating a new page heading.

**Solution:** Add a paragraph under the name, such as `<p class="text-body-secondary">Pune, India</p>`.

### Exercise 2: Make the buttons responsive

How are the actions stacked on narrow screens and horizontal on wider screens?

**Solution:** Use `d-flex flex-column flex-sm-row gap-2` on their wrapper.

### Exercise 3: Make a decorative image

What should the alt value be if the portrait adds no information beyond the name and profile text?

**Solution:** Use `alt=""` so it is treated as decorative.

### Exercise 4: Fix a very long description

What CSS property in the example allows long unbroken text to wrap?

**Solution:** `overflow-wrap: anywhere`.

### Exercise 5: Add one more skill

Where should a new skill badge be placed?

**Solution:** Add another list item inside the `ul.list-inline`, keeping the skill name as visible text.

## 8. Solved coding challenge: add a status label

### Challenge

Add a visible “Available for projects” status that remains meaningful without relying on color.

### Solution

Place this paragraph near the introduction:

```html
<p class="small mb-0">
  <span class="badge text-bg-success">Available</span>
  Available for small front-end projects
</p>
```

The word “Available” and the supporting sentence communicate the state. The green badge reinforces it but is not the only signal.

## Final review

- The local stylesheet loads before project overrides.
- The card works on phone and desktop widths.
- The photo uses suitable alternative text and crop framing.
- All links and actions have meaningful destinations.
- Keyboard focus and text contrast are visible.

## Quick recap

- Grid columns control the card width at responsive breakpoints.
- Cards combine image, content, badges, and actions.
- Use responsive image sizing and inspect crops.
- Keep actions usable on narrow screens.
- Test real text, keyboard focus, contrast, and zoom.

## References

- [Bootstrap cards](https://getbootstrap.com/docs/5.3/components/card/)
