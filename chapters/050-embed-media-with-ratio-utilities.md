# Chapter 050: Embed Media with Ratio Utilities

## What you will learn

You will keep embedded media responsive with Bootstrap ratio utilities, add accessible titles and captions, and avoid autoplay and overflow problems.

## 1. Why media needs a responsive frame

Videos and embedded players have a width-to-height ratio. A fixed width may overflow a phone, while an unconstrained frame may become too tall or too short. A ratio wrapper lets the frame scale with its available width while preserving its shape.

## 2. Embed a widescreen video

```html
<div class="ratio ratio-16x9">
  <video controls preload="metadata" poster="images/lesson-poster.jpg">
    <source src="media/lesson-intro.mp4" type="video/mp4">
    <track kind="captions" src="captions/lesson-en.vtt" srclang="en" label="English">
    Your browser cannot play this video.
  </video>
</div>
```

The ratio helper controls the frame. Native controls give users a way to play, pause, and adjust playback. Captions provide spoken content in text form. Provide transcripts or other equivalent content when appropriate.

## 3. Embed an iframe

```html
<div class="ratio ratio-16x9">
  <iframe src="player-page.html" title="Introduction to responsive grids"
    allowfullscreen></iframe>
</div>
```

An iframe needs a descriptive `title` that identifies its content. The ratio wrapper allows it to fill a responsive frame. If the embedded page has controls, test that they remain reachable and are not clipped.

## 4. Choose another ratio

Bootstrap provides preset ratio helpers, commonly including widescreen and square shapes. Use the one that fits the media. A custom ratio can be set with the supported custom property:

```html
<div class="ratio" style="--bs-aspect-ratio: 75%;">
  <iframe src="player-page.html" title="Portrait demonstration"></iframe>
</div>
```

At 75 percent, the frame height is three quarters of its width, producing a 4:3 shape. Use a named CSS class for a repeated custom ratio rather than repeating inline styles.

## 5. Embed audio without forcing a frame ratio

Audio players usually need their natural control height rather than a 16:9 frame:

```html
<figure>
  <figcaption>Lesson audio: choosing a layout</figcaption>
  <audio controls preload="metadata">
    <source src="media/layout-audio.mp3" type="audio/mpeg">
    Your browser cannot play this audio.
  </audio>
</figure>
```

Provide a transcript for audio when it contains meaningful speech or information. Use a ratio helper only when the embedded player itself needs a constrained shape.

## 6. Avoid autoplay

Do not start audio or video unexpectedly. Autoplay can distract users, consume data, and create accessibility problems. If motion or autoplay is essential to a specific experience, make it easy to pause or stop and follow reduced-motion preferences where relevant. Prefer user-initiated playback.

## 7. Check sizing and performance

- Use responsive frames to prevent horizontal overflow.
- Load media only when needed; consider `preload="metadata"` for video and audio.
- Use a poster image that represents the video without exposing unrelated text.
- Provide captions and transcripts where they support the content.
- Check the embedded content at phone, tablet, desktop, and zoomed sizes.
- Avoid placing media in a fixed-height frame that clips essential controls.

## 8. Common mistakes

### Missing iframe title

Give the iframe a concise title that identifies the embedded content.

### Video overflows the viewport

Place it in a responsive ratio wrapper or use a responsive media rule.

### Controls are clipped

Check the ratio, wrapper dimensions, and embedded player at small widths.

### Autoplay without a pause option

Prefer user-initiated playback and provide control over moving or playing content.

### No captions or transcript

Provide text alternatives for meaningful spoken information.

### Audio placed in a video ratio box

Use the player's natural dimensions unless the embedded audio interface specifically needs a frame.

## 9. Exercises with solutions

### Exercise 1: Choose a ratio

Which common ratio helper fits a standard widescreen lesson video?

**Solution:** `ratio-16x9`.

### Exercise 2: Name an iframe

What attribute provides an accessible title for an iframe?

**Solution:** `title` with a concise description of the embedded content.

### Exercise 3: Add captions

Which media child element can reference a caption track for a video?

**Solution:** `<track kind="captions">`, with a caption file and language metadata.

### Exercise 4: Prevent unexpected sound

What is the preferred way to start a lesson video?

**Solution:** Let the user start it with controls rather than playing sound automatically.

### Exercise 5: Explain the ratio

What does `--bs-aspect-ratio: 75%` mean for a ratio wrapper?

**Solution:** The frame height is 75 percent of its width, which is a 4:3 shape.

## 10. Solved coding challenge: accessible tutorial video

### Challenge

Embed a user-controlled tutorial video in a responsive widescreen frame. Include a poster, native controls, captions, a text fallback, and a meaningful description.

### Solution

```html
<figure>
  <figcaption>Watch the responsive layout walkthrough.</figcaption>
  <div class="ratio ratio-16x9">
    <video controls preload="metadata" poster="images/layout-poster.jpg">
      <source src="media/layout-walkthrough.mp4" type="video/mp4">
      <track kind="captions" src="captions/layout-en.vtt" srclang="en" label="English">
      Your browser cannot play this video. Read the walkthrough transcript instead.
    </video>
  </div>
</figure>
```

The video is user-controlled, the ratio wrapper keeps it responsive, captions support users who cannot hear the audio, and the fallback points to an equivalent transcript in the application.

### Verification checklist

- The frame stays within its parent at different widths.
- Playback begins only after user action.
- Captions can be enabled and are synchronized.
- Controls remain visible at narrow widths and zoom.
- The transcript offers equivalent information.

## Chapter checkpoint

You are ready to continue when you can select a suitable ratio, make media responsive, and name the caption or transcript support that users need.

## Quick recap

- Ratio helpers preserve a responsive media shape.
- Iframes need descriptive titles.
- Video should have controls, captions, and useful fallback content.
- Audio needs a transcript when it conveys meaningful spoken content.
- Avoid autoplay and test controls at narrow sizes.

## References

- [Bootstrap ratio helper](https://getbootstrap.com/docs/5.3/helpers/ratio/)
