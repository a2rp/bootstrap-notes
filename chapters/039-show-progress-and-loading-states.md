# Chapter 039: Show Progress and Loading States

## What you will learn

You will show determinate and indeterminate progress with Bootstrap, label progress bars for assistive technology, and choose feedback that tells users what is happening.

## 1. Why show progress?

Progress feedback lets a user know that an operation is underway and whether it is advancing. It reduces uncertainty during tasks such as uploading a file or completing a multi-step process. Never display a made-up percentage. If the application cannot measure progress, use an indeterminate loading state instead.

## 2. Build a determinate progress bar

```html
<div class="progress" role="progressbar" aria-label="Course completion"
  aria-valuenow="35" aria-valuemin="0" aria-valuemax="100">
  <div class="progress-bar" style="width: 35%">35%</div>
</div>
```

The outer element describes the progress range. `aria-valuenow` reports the current value, and the visible width should correspond to that value. Keep the minimum and maximum consistent with the units you choose.

When progress changes, update both the visual width and accessible values from the same application state. Avoid allowing the visible bar and announced value to disagree.

## 3. Add a visible label

```html
<p id="upload-label">Uploading project files</p>
<div class="progress" role="progressbar" aria-labelledby="upload-label"
  aria-valuenow="68" aria-valuemin="0" aria-valuemax="100">
  <div class="progress-bar bg-success" style="width: 68%">68%</div>
</div>
```

Use `aria-labelledby` when a visible text label already names the activity. Use `aria-label` when there is no visible label. Percentage text inside the bar should remain readable against its background. If the bar is too narrow for text, put the value beside it.

## 4. Show indeterminate progress

When there is no known percentage, indicate that work is happening without inventing a numeric value:

```html
<p id="sync-label">Syncing your notes</p>
<div class="progress" role="progressbar" aria-labelledby="sync-label">
  <div class="progress-bar progress-bar-striped progress-bar-animated" style="width: 100%">
    <span class="visually-hidden">Sync in progress</span>
  </div>
</div>
```

An indeterminate progress indicator does not have `aria-valuenow`, because there is no measurable current percentage. Use animation only when it helps communicate activity. Consider reduced-motion preferences and provide a non-animated visual indication when needed.

## 5. Use a status message with the bar

The progress bar shows a visual state, while nearby text can explain the operation and next step:

```html
<div aria-live="polite">
  <p id="report-status">Preparing report: 2 of 5 steps complete.</p>
  <div class="progress" role="progressbar" aria-labelledby="report-status"
    aria-valuenow="2" aria-valuemin="0" aria-valuemax="5">
    <div class="progress-bar" style="width: 40%">40%</div>
  </div>
</div>
```

Live regions should be used thoughtfully. Announcing every tiny update can interrupt a user. For frequently changing progress, announce meaningful milestones or status changes rather than a stream of updates.

## 6. Choose color and contrast

Bootstrap color utilities can distinguish success, warning, or danger states, but never rely on color alone. Pair color with text or another clear signal. Check the text, bar, and track contrast in all supported themes.

```html
<div class="progress" role="progressbar" aria-label="Backup complete"
  aria-valuenow="100" aria-valuemin="0" aria-valuemax="100">
  <div class="progress-bar bg-success" style="width: 100%">Complete</div>
</div>
```

## 7. Update progress correctly

Application code should calculate the value, set the width, and update ARIA attributes together. For a range from 0 to 100, a value of 42 means 42 percent. For a task with 3 of 8 steps complete, use the step range and show `3 / 8`, or calculate the percentage as 37.5 percent. Keep the chosen representation consistent.

When the operation ends, replace the moving indicator with a completed, failed, or actionable status. A loading bar that stays at 100 percent forever gives misleading feedback.

## 8. Common mistakes

### Invented percentage

Do not show numeric progress if the application cannot measure it. Use an indeterminate state.

### Width and value disagree

Keep visible width and `aria-valuenow` synchronized.

### Missing accessible name

Provide `aria-label` or reference a visible label with `aria-labelledby`.

### Missing range values

For determinate progress, provide a minimum, maximum, and current value.

### Color as the only signal

Add text such as “Complete” or “Failed” so status is not communicated by color alone.

### Announcing every update

Frequent announcements can interrupt assistive technology users. Announce useful milestones.

## 9. Exercises with solutions

### Exercise 1: Calculate a percent

An upload has completed 25 of 100 MB. What percentage is complete?

**Solution:** 25 percent. Set the current value to 25 in a 0 to 100 range and the bar width to 25 percent.

### Exercise 2: Avoid a false value

The server only reports that a task is still running, with no completion estimate. Should the bar show 70 percent?

**Solution:** No. Use indeterminate progress and omit `aria-valuenow`.

### Exercise 3: Label a progress bar

What can you use to connect a visible paragraph with the progress role?

**Solution:** Give the paragraph an ID and set `aria-labelledby` on the progress element to that ID.

### Exercise 4: Add a non-color status

What should accompany a green completed bar?

**Solution:** A textual status such as “Complete” so success is not communicated by color alone.

### Exercise 5: Sync state

What should update together when progress changes?

**Solution:** The visible width, displayed value, and accessible `aria-valuenow` should represent the same application value.

## 10. Solved coding challenge: export progress

### Challenge

Show that an export is 3 steps complete out of 8. Include a visible description, an accessible name, a correct numeric range, and a percentage bar.

### Solution

```html
<p id="export-status">Export report: 3 of 8 steps complete</p>
<div class="progress" role="progressbar" aria-labelledby="export-status"
  aria-valuenow="3" aria-valuemin="0" aria-valuemax="8">
  <div class="progress-bar" style="width: 37.5%">37.5%</div>
</div>
```

Three divided by eight equals 0.375, or 37.5 percent. The accessible range uses steps, while the visible width uses the equivalent percentage.

### Verification checklist

- The visible description explains which task is progressing.
- The range and current value match the task units.
- The visual width matches the current value.
- The status can be understood without color.
- If updates are frequent, announcements are limited to useful milestones.

## Chapter checkpoint

You are ready to continue when you can distinguish measured progress from an indeterminate loading state and keep the visual and accessible values aligned.

## Quick recap

- Use determinate progress only when the value is measured.
- Label the progress role with visible text or `aria-label`.
- Keep width, current value, and range synchronized.
- Use indeterminate feedback when no numeric value is known.
- Explain status with text and announce meaningful updates.

## References

- [Bootstrap progress](https://getbootstrap.com/docs/5.3/components/progress/)
