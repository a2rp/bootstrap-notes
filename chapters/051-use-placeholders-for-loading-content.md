# Chapter 051: Use Placeholders for Loading Content

## What you will learn

You will use Bootstrap placeholders to suggest the shape of content while it loads, provide status information, and remove the placeholder when real content is ready.

## 1. What is a loading placeholder?

A placeholder is a temporary visual shape that reserves space for content that has not loaded yet. It can make a wait feel more organized and reduce layout shifts. It should not pretend to be real content, and it should not remain on screen after the content is ready.

Use a placeholder when the loading delay is noticeable. For quick operations, a simple status message may be enough.

## 2. Create a basic placeholder line

```html
<span class="placeholder col-6" aria-hidden="true"></span>
```

The placeholder utility draws a block with a chosen width. The `aria-hidden` attribute keeps this decorative block from being announced as if it were content. Add a separate status message for users who need to know that content is loading.

## 3. Build a skeleton card

```html
<article class="card" aria-busy="true" aria-describedby="profile-loading">
  <div class="card-body">
    <p id="profile-loading" role="status">Loading learner profile</p>
    <span class="placeholder col-7" aria-hidden="true"></span>
    <span class="placeholder col-4 mt-2" aria-hidden="true"></span>
    <span class="placeholder col-8 mt-2" aria-hidden="true"></span>
  </div>
</article>
```

`aria-busy="true"` can indicate that a region is being updated. A status message explains what is happening. The spans are visual skeleton lines and are hidden from assistive technology.

When the content loads, replace the skeleton with real content, remove the loading status, and set `aria-busy="false"` on the updated region.

## 4. Use glow or wave animation

Bootstrap includes placeholder animation styles such as `placeholder-glow` and `placeholder-wave` in supported versions:

```html
<div class="placeholder-glow" aria-hidden="true">
  <span class="placeholder col-8"></span>
  <span class="placeholder col-5 mt-2"></span>
</div>
```

Animation should be subtle and should not imply more progress than the application knows. Check how the installed release handles reduced motion. A static placeholder is often sufficient and can be less distracting.

## 5. Match the layout of the real content

Placeholders are most useful when their shape resembles the content that will replace them. Reserve image space, use similar line widths, and maintain the same card dimensions. A skeleton that is very different from the final content may still cause a layout shift.

```html
<div class="card placeholder-glow" aria-hidden="true">
  <div class="placeholder" style="height: 10rem;"></div>
  <div class="card-body">
    <span class="placeholder col-8"></span>
    <span class="placeholder col-5 mt-2"></span>
  </div>
</div>
```

Use project CSS classes for repeated dimensions instead of repeating inline styles.

## 6. Provide an accessible loading state

Use concise status text that explains which region is loading. Avoid announcing every visual animation frame. A polite status message is usually enough for a background update; use urgent announcements only when the user must act immediately.

Do not use a placeholder as the only indicator of a failed request. If loading fails, replace it with a clear error and a retry option when possible.

## 7. Common mistakes

### Skeleton announced as content

Hide decorative placeholder shapes from assistive technology and provide a separate text status.

### Placeholder never replaced

Ensure success, failure, and timeout paths all remove or replace the loading state.

### Loading message is vague

Say what is loading, such as “Loading course lessons.”

### Animation is distracting

Use subtle motion or a static skeleton and respect reduced-motion behavior.

### Skeleton shape causes layout shift

Reserve dimensions close to the final content.

### No failure state

Show an error or retry option if the content cannot load.

## 8. Exercises with solutions

### Exercise 1: Hide a decorative skeleton

What attribute keeps placeholder bars from being announced as content?

**Solution:** `aria-hidden="true"` on the decorative placeholder region.

### Exercise 2: Explain loading

What can tell assistive technology users that a profile is loading?

**Solution:** A concise status element such as `<p role="status">Loading learner profile</p>`.

### Exercise 3: Mark a busy region

Which attribute can indicate that a region is being updated?

**Solution:** `aria-busy="true"` while the update is in progress, then `false` when it completes.

### Exercise 4: Handle a failed request

Should a skeleton remain visible if loading fails?

**Solution:** No. Replace it with a clear error state and, when possible, a retry action.

### Exercise 5: Choose an animation

Is a moving placeholder always better than a static one?

**Solution:** No. Motion can distract users. Use a static placeholder when it communicates the wait clearly and check reduced-motion behavior.

## 9. Solved coding challenge: loading lesson card

### Challenge

Create a loading lesson card with decorative skeleton lines, a textual status, and an indication that the card is busy. Explain what to change when data arrives.

### Solution

```html
<article id="lesson-card" class="card" aria-busy="true" aria-describedby="lesson-status">
  <div class="card-body">
    <p id="lesson-status" role="status">Loading lesson details</p>
    <div class="placeholder-glow" aria-hidden="true">
      <span class="placeholder col-8"></span>
      <span class="placeholder col-6 mt-2"></span>
      <span class="placeholder col-4 mt-2"></span>
    </div>
  </div>
</article>
```

When data arrives, replace the skeleton and status with the lesson title and description, and set `aria-busy="false"`. If the request fails, show an error and a retry control instead of leaving the skeleton in place.

### Verification checklist

- Confirm the loading status is announced clearly.
- Confirm skeleton shapes are decorative and not read as text.
- Check that the final content occupies similar space.
- Simulate success and failure, and verify both replace the placeholder.
- Check animation with reduced-motion settings.

## Chapter checkpoint

You are ready to continue when you can distinguish decorative skeleton shapes from status text and explain how success and failure replace the loading state.

## Quick recap

- Placeholders reserve space while content is loading.
- Hide decorative skeleton shapes from assistive technology.
- Provide concise status text and mark busy regions appropriately.
- Replace the skeleton on success and failure.
- Keep motion subtle and match the final layout dimensions.

## References

- [Bootstrap placeholders](https://getbootstrap.com/docs/5.3/components/placeholders/)
