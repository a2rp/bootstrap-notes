# Chapter 010: Create Responsive Layouts

## What you will learn

You will plan layouts for different viewport sizes, apply the mobile-first approach, combine responsive grid classes and utilities, write a small custom media query, and test for common problems such as overflow and crowded controls.

## 1. What makes a layout responsive?

A responsive layout adapts to the available space while keeping content readable and controls usable. The page does not need to look identical at every width. It needs to preserve meaning and make the important actions easy to find.

Common responsive changes include:

- Stacking two columns on a narrow viewport.
- Showing two or more columns when enough width is available.
- Reducing or increasing spacing.
- Allowing navigation items to wrap or collapse.
- Scaling images to fit their parent.
- Reflowing cards and form controls.
- Avoiding horizontal scrolling for ordinary text.

Responsive design is not simply making everything smaller. It is arranging content to fit the user's available space.

## 2. Start with the content and the narrow layout

Before adding classes, identify:

1. What content is most important?
2. What should appear first when the page is read vertically?
3. Which content areas belong together?
4. What should stack when there is limited width?
5. Which controls must remain easy to tap or reach?

For an article page, a good starting source order might be:

```text
Page title
Article body
Related links
Footer
```

On a wide layout, the related links might sit beside the article. On a narrow layout, they can move below the article while the HTML reading order stays sensible.

## 3. Use a mobile-first grid pattern

Define a layout that works at the smallest supported width, then add wider arrangements at breakpoints:

```html
<div class="container">
  <div class="row g-3">
    <main class="col-12 col-lg-8">Article content</main>
    <aside class="col-12 col-lg-4">Related links</aside>
  </div>
</div>
```

Both areas use the full row in the base layout. At `lg` and wider, the article uses 8 units and the aside uses 4. This avoids squeezing two content areas into a phone-sized viewport.

### Another example: feature cards

```html
<div class="row row-cols-1 row-cols-sm-2 row-cols-xl-3 g-3">
  <div class="col">Feature one</div>
  <div class="col">Feature two</div>
  <div class="col">Feature three</div>
  <div class="col">Feature four</div>
</div>
```

The row shows one feature per row by default, two from `sm`, and three from `xl`. If the text is long or the cards need more room, keep fewer columns at a given width.

## 4. Choose breakpoints based on the content

Breakpoints are width thresholds, not device labels. A breakpoint is useful when the current arrangement no longer gives its content enough space.

Use this process:

1. Resize the page gradually.
2. Find the width where text begins to feel cramped or controls collide.
3. Change the layout near that width.
4. Recheck slightly above and below the threshold.

Do not assume every phone uses one width or every tablet another. Browser windows can be resized, and devices can be rotated. Content needs should guide the breakpoint choice.

## 5. Change utility behavior responsively

Many utility classes support breakpoint variants. A responsive class uses a breakpoint infix before the utility value:

```html
<div class="d-block d-md-flex align-items-md-center">
  <h2 class="mb-3 mb-md-0">Account settings</h2>
  <a class="btn btn-primary" href="edit.html">Edit profile</a>
</div>
```

In the base layout, the content stacks and the heading has bottom spacing. At `md` and wider, the wrapper becomes a flex row, aligns its children, and removes the heading's extra bottom margin.

Spacing example:

```html
<section class="py-3 py-lg-5 px-3 px-lg-0">
  Responsive section padding
</section>
```

The vertical padding grows at large screens, while the horizontal padding changes. Responsive utilities should make the layout more comfortable, not just add complexity.

## 6. Use flex wrapping for a flexible row

Some groups should stay in a row when possible and wrap when they run out of space:

```html
<div class="d-flex flex-wrap align-items-center gap-2">
  <button class="btn btn-primary" type="button">Save</button>
  <button class="btn btn-outline-secondary" type="button">Preview</button>
  <a href="help.html">Help</a>
</div>
```

`flex-wrap` allows items to continue onto another line instead of forcing horizontal overflow. Use `gap-*` to maintain spacing between items. Ensure the wrapped order still makes sense.

## 7. Make images fluid

Large images can overflow their parent unless constrained. The `img-fluid` class makes an image scale within its parent while preserving its intrinsic aspect ratio:

```html
<img class="img-fluid" src="assets/images/course-cover.jpg" alt="Course workbook cover">
```

If the image is decorative and adds no information, an empty alternative text can be appropriate:

```html
<img class="img-fluid" src="assets/images/abstract-shapes.jpg" alt="">
```

Choose alternative text based on the image's purpose. Do not repeat nearby text or describe irrelevant visual details.

## 8. Create a custom media query when necessary

Bootstrap classes cover common responsive needs. Sometimes a project needs a unique rule. Use a custom CSS media query for that specific design:

```css
.course-intro {
  max-width: 42rem;
}

@media (min-width: 992px) {
  .course-intro {
    max-width: 50rem;
  }
}
```

This increases the maximum text width on wider screens. Keep the base style useful for narrow screens, and add the media query only when there is a clear reason. The breakpoint value should match the project's intended framework configuration.

Another example for a card image:

```css
.profile-photo {
  width: 5rem;
  height: 5rem;
  object-fit: cover;
  border-radius: 50%;
}

@media (min-width: 768px) {
  .profile-photo {
    width: 7rem;
    height: 7rem;
  }
}
```

Here the photo grows when more room is available. For a real stylesheet, use breakpoint values that match the Bootstrap setup being used rather than relying on an unrelated threshold.

## 9. Handle wide tables carefully

Tables with many columns may not fit on a small screen. A responsive table wrapper can allow the table itself to scroll horizontally without making the entire page too wide:

```html
<div class="table-responsive">
  <table class="table">
    <caption>Scores for the latest practice test</caption>
    <thead>
      <tr>
        <th scope="col">Learner</th>
        <th scope="col">Attempt one</th>
        <th scope="col">Attempt two</th>
        <th scope="col">Final score</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Mina</th>
        <td>72</td>
        <td>84</td>
        <td>84</td>
      </tr>
    </tbody>
  </table>
</div>
```

Give the table a caption and meaningful header cells. Horizontal scrolling should be limited to the table region, and users should be able to discover that additional columns are available.

## 10. Avoid hiding essential content

Responsive display utilities can hide or show an element at certain widths. Use them carefully. Hiding essential navigation or instructions can make the page incomplete for some users.

If a piece of information is needed on every screen, keep it available and change its arrangement instead of removing it. When there are two different representations of the same content, ensure they do not both appear to screen readers or create duplicate keyboard stops.

Prefer a layout that adapts over separate desktop and mobile copies of the same content.

## 11. Test more than one width

At minimum, check:

- A narrow phone-sized viewport.
- A wider phone or small tablet viewport.
- A laptop-sized viewport.
- A wide desktop viewport.
- A width just below and just above every important breakpoint.

Inspect:

- Horizontal page scrolling.
- Text wrapping and line length.
- Navigation wrapping or collapse behavior.
- Grid column widths and card heights.
- Image scaling and cropping.
- Form label alignment and control width.
- Keyboard focus and touch target spacing.

Responsive testing is a repeatable process. A page that fits one phone emulator size may still fail at nearby widths.

## 12. Common responsive problems

### Horizontal scrolling across the whole page

Look for fixed-width elements, long unbroken text, images without fluid sizing, rows outside containers, or columns whose widths exceed the row.

### Text becomes too narrow in a multi-column layout

Move the column change to a wider breakpoint or use fewer columns. Do not force a desktop layout onto a narrow viewport.

### Buttons collide or become hard to tap

Allow the button group to wrap or stack, add adequate spacing, and keep labels readable.

### Images distort

Preserve their aspect ratio unless the design intentionally crops them. Use `img-fluid` for responsive width and `object-fit` when a fixed crop is needed.

### A custom media query never applies

Confirm that the stylesheet loaded, the selector matches the element, the viewport passes the threshold, and another rule is not overriding the property.

## 13. Exercises with solutions

### Exercise 1: Stack an article and sidebar

Which base and breakpoint classes make both areas full width on narrow screens and use an 8/4 split from `lg` upward?

**Solution:**

```html
<main class="col-12 col-lg-8">Article</main>
<aside class="col-12 col-lg-4">Sidebar</aside>
```

### Exercise 2: Responsive card count

Create one card per row by default and two per row from `md` upward.

**Solution:**

```html
<div class="row row-cols-1 row-cols-md-2 g-3">
  <div class="col">Card one</div>
  <div class="col">Card two</div>
</div>
```

### Exercise 3: Prevent an image from overflowing

Which class can scale an image to fit its parent while keeping its proportions?

**Solution:** Use `img-fluid` on the image.

```html
<img class="img-fluid" src="assets/images/diagram.png" alt="A diagram of the page layout">
```

### Exercise 4: Choose a breakpoint

Should you choose a breakpoint because a device is called a tablet or because the current content no longer fits comfortably?

**Solution:** Choose based on the content. A breakpoint is a width threshold, and devices of the same category can have different available widths.

### Exercise 5: Diagnose page-wide overflow

Name three possible causes of horizontal scrolling across the whole page.

**Solution:** A fixed-width child, an image wider than its parent, or a row placed outside its intended container can cause overflow. Long unbroken text and columns wider than the row are other possibilities.

## 14. Solved coding challenge: responsive course overview

### Challenge

Create a course overview with a heading, a cover image, a description, and three feature cards. On narrow screens, the image and description should stack and the cards should appear one per row. On wider screens, the image and description should sit side by side and the cards should form three columns.

### Solution

```html
<main class="container py-4">
  <section class="row align-items-center g-4" aria-labelledby="course-title">
    <div class="col-12 col-md-5">
      <img
        class="img-fluid rounded"
        src="assets/images/course-cover.jpg"
        alt="The cover of the responsive design course workbook">
    </div>
    <div class="col-12 col-md-7">
      <p class="text-primary fw-semibold">Beginner course</p>
      <h1 id="course-title">Responsive Web Design</h1>
      <p>Learn to arrange content for narrow and wide screens.</p>
      <a class="btn btn-primary" href="lessons.html">Explore lessons</a>
    </div>
  </section>

  <section class="mt-5" aria-labelledby="features-title">
    <h2 id="features-title">What you will practice</h2>
    <div class="row row-cols-1 row-cols-lg-3 g-3">
      <div class="col">
        <article class="card h-100"><div class="card-body">
          <h3 class="h5 card-title">Flexible layout</h3>
          <p class="card-text">Adapt content to the viewport.</p>
        </div></article>
      </div>
      <div class="col">
        <article class="card h-100"><div class="card-body">
          <h3 class="h5 card-title">Readable content</h3>
          <p class="card-text">Keep headings and paragraphs comfortable.</p>
        </div></article>
      </div>
      <div class="col">
        <article class="card h-100"><div class="card-body">
          <h3 class="h5 card-title">Useful controls</h3>
          <p class="card-text">Make page actions easy to find and use.</p>
        </div></article>
      </div>
    </div>
  </section>
</main>
```

At narrow widths, the `col-12` base classes stack the cover and description. From `md` upward, the 5/7 split places them side by side. The feature cards use one column by default and three from `lg` upward. The image scales to its parent and includes text alternative information.

### How to verify it

1. Check the page at narrow, medium, and wide widths.
2. Confirm the image never creates horizontal scrolling.
3. Confirm the course title appears before the description in the reading order.
4. Confirm the feature cards stack when narrow and spread when wide.
5. Use keyboard navigation to reach the lesson link.

## Chapter checkpoint

You are ready for Chapter 011 if you can plan a narrow layout first, choose a breakpoint based on content fit, and test a page just below and above its important breakpoints.

## Quick recap

- Responsive design changes arrangement to preserve usability at different widths.
- Build a useful narrow layout first, then add wider arrangements.
- Breakpoints are based on available space, not device labels.
- Responsive grid and utility classes can change width, spacing, or display.
- Make images fluid and treat wide tables as a special case.
- Test nearby widths and check content, overflow, keyboard access, and touch spacing.

## References

- [Bootstrap breakpoints](https://getbootstrap.com/docs/5.3/layout/breakpoints/)
