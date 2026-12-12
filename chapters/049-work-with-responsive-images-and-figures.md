# Chapter 049: Work with Responsive Images and Figures

## What you will learn

You will make images fit responsive layouts, write useful alternative text, pair figures with captions, and choose image sizing and loading behavior thoughtfully.

## 1. Make an image responsive

```html
<img class="img-fluid" src="images/course-project.jpg"
  alt="A learner reviewing a small web project">
```

The `img-fluid` class makes an image scale within its parent while preserving its intrinsic aspect ratio. It helps prevent an image from overflowing a narrow column.

## 2. Decide what alternative text to write

Alternative text depends on the image's purpose:

- If the image communicates information, describe its useful content.
- If nearby text already communicates the same information and the image is decorative, use `alt=""`.
- If the image is the only content of a link or button, give the control an accessible name that describes its destination or action.

Avoid phrases such as “image of” unless they add necessary context. Keep the description concise and specific to the page.

## 3. Add a figure and caption

```html
<figure class="figure">
  <img class="figure-img img-fluid rounded" src="images/layout-sketch.jpg"
    alt="A sketch showing a main column beside a narrow sidebar">
  <figcaption class="figure-caption">Early layout sketch for the course dashboard.</figcaption>
</figure>
```

Use `<figure>` when the image or other content is a self-contained item, and `<figcaption>` for its caption. Bootstrap figure classes style the figure and caption; HTML provides their meaning.

## 4. Crop an image for a consistent card

When card images need a consistent visible height, use a wrapper and `object-fit`:

```html
<div class="ratio ratio-16x9">
  <img class="w-100 h-100 object-fit-cover" src="images/course-card.jpg"
    alt="Learners practicing a layout exercise">
</div>
```

`object-fit-cover` fills the frame and crops excess image area. Important details near the edges may be cut off, so inspect each image. Use `object-fit-contain` when the entire image must remain visible, such as a diagram or product image.

Bootstrap's object-fit utility availability can depend on the version. If the class is unavailable, define the equivalent CSS rule in your project.

## 5. Choose an image source for different screens

The HTML `picture` element can select among image files at different viewport widths or formats:

```html
<picture>
  <source media="(min-width: 900px)" srcset="images/dashboard-wide.webp">
  <source srcset="images/dashboard-small.webp">
  <img class="img-fluid" src="images/dashboard-small.jpg"
    alt="A dashboard showing lessons and recent activity">
</picture>
```

The `img` element remains the fallback and carries the alternative text. Prepare appropriately sized image files so small screens do not download unnecessarily large assets.

For resolution switching without an art-direction change, use `srcset` and `sizes` on the `img` element. Confirm the browser selects sensible source sizes for the layout.

## 6. Add image dimensions and loading hints

Set `width` and `height` attributes when the intrinsic dimensions are known. Browsers can reserve space before an image loads, reducing layout shifts:

```html
<img class="img-fluid" src="images/diagram.png" width="1200" height="675"
  alt="A diagram of a three-column responsive grid" loading="lazy">
```

Lazy load images that begin below the initial viewport. Do not lazy load the primary image that users need immediately at the top of a page. Use loading behavior that matches the image's position and importance.

## 7. Use thumbnails appropriately

Bootstrap's `img-thumbnail` adds a bordered thumbnail treatment. Use it only when the border helps the design. Do not confuse thumbnail styling with creating a smaller optimized image file. The source asset still matters for performance.

## 8. Accessibility and performance checks

- Write alternative text based on purpose, or empty alt for decorative images.
- Give embedded media meaningful titles and controls.
- Reserve image space with intrinsic dimensions when available.
- Serve appropriately sized image files.
- Lazy load offscreen images, not key content needed immediately.
- Check crops at every breakpoint.
- Ensure captions and overlays remain readable.

## 9. Common mistakes

### Missing alt text

Decide whether the image conveys information or is decorative, then provide descriptive or empty alternative text accordingly.

### Describing every visual detail

Describe the information needed to understand the page, not every pixel.

### Cropping important content

Check `object-fit-cover` crops. Use contain or a different frame if details disappear.

### Lazy loading the hero image

Lazy loading a prominent image can delay the content users expect immediately.

### Large file for a small display

Use an appropriately sized asset or responsive sources.

## 10. Exercises with solutions

### Exercise 1: Make an image flexible

Which Bootstrap class helps an image scale within its parent?

**Solution:** `img-fluid`.

### Exercise 2: Decorative image

What alt value is appropriate when an image adds no information beyond nearby text?

**Solution:** `alt=""`.

### Exercise 3: Preserve the full diagram

Should `object-fit-cover` or `object-fit-contain` be used if no part of a diagram may be cropped?

**Solution:** `object-fit-contain`.

### Exercise 4: Add a caption

Which HTML element holds a figure's caption?

**Solution:** `<figcaption>`.

### Exercise 5: Choose lazy loading

Should a below-the-fold gallery image use `loading="lazy"`?

**Solution:** It is usually appropriate for offscreen images. Do not use lazy loading for a key top-of-page image that should appear immediately.

## 11. Solved coding challenge: responsive project figure

### Challenge

Create a responsive project image with known dimensions, meaningful alternative text, a caption, and lazy loading because it appears below the first screen.

### Solution

```html
<figure class="figure">
  <img class="figure-img img-fluid rounded" src="images/student-project.jpg"
    width="1200" height="800" loading="lazy"
    alt="A responsive course page displayed on a laptop screen">
  <figcaption class="figure-caption">A project page tested at desktop and mobile sizes.</figcaption>
</figure>
```

The dimensions reserve the expected aspect ratio, `img-fluid` lets the image scale, and the caption adds context. Lazy loading is suitable here because the image is below the initial viewport.

### Verification checklist

- Resize the page and make sure the image fits its parent.
- Confirm the alternative text communicates the image's useful content.
- Check the caption is associated visually with the image.
- Confirm the source file is not unnecessarily large for its display size.
- Check that the reserved dimensions match the actual image ratio.

## Chapter checkpoint

You are ready to continue when you can make an image responsive, choose appropriate alt text, and explain how cropping and loading choices affect users.

## Quick recap

- `img-fluid` scales an image within its parent.
- Use meaningful alternative text or empty alt for decorative images.
- Pair standalone content with `figure` and `figcaption`.
- Use object-fit and responsive sources deliberately.
- Reserve space and lazy load only images that are not immediately needed.

## References

- [Bootstrap images](https://getbootstrap.com/docs/5.3/content/images/)
