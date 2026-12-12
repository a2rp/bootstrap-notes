# Chapter 054: Navigate Sections with Scrollspy

## What you will learn

You will connect a navigation list to page sections with Scrollspy, configure the scroll container, and make the active section clear and usable.

## 1. What Scrollspy does

Scrollspy updates navigation styling as a reader moves through sections. It is useful for long documentation, article pages, and guides with a table of contents. It does not create the navigation or the sections for you. Each navigation link must point to a real section ID.

## 2. Create links and target sections

```html
<nav id="lesson-index" class="nav flex-column" aria-label="Lesson sections">
  <a class="nav-link" href="#overview">Overview</a>
  <a class="nav-link" href="#grid">Grid layout</a>
  <a class="nav-link" href="#practice">Practice</a>
</nav>

<main data-bs-spy="scroll" data-bs-target="#lesson-index" tabindex="0"
  class="scrollspy-example" style="height: 20rem; overflow-y: auto;">
  <section id="overview"><h2>Overview</h2><p>...</p></section>
  <section id="grid"><h2>Grid layout</h2><p>...</p></section>
  <section id="practice"><h2>Practice</h2><p>...</p></section>
</main>
```

The target selector names the navigation element. Every `href` fragment matches a unique section ID. The scroll container needs a height and scrolling overflow when it is a nested panel. `tabindex="0"` makes the region keyboard-focusable.

## 3. Use page scrolling

Scrollspy can track the document instead of a nested scroll area. Configure the `data-bs-spy` element, target selector, and layout so the active section can be detected while the document scrolls. Fixed headers may cover section headings, so add suitable scroll margin in CSS:

```css
section[id] {
  scroll-margin-top: 5rem;
}
```

Choose the offset based on the actual header height. Test direct fragment navigation as well as scrolling.

## 4. Load and refresh the plugin

Scrollspy requires Bootstrap JavaScript. Data attributes can initialize it in supported versions. If the layout or content changes after initialization, refresh or reinitialize the plugin using the API supported by that version. Check the console and plugin version when the active item does not update.

## 5. Show active state clearly

Bootstrap updates the active class on the corresponding navigation link. Ensure the active state is visible and distinguishable without relying only on a subtle color difference. The real section heading should remain clear so the user can identify where they are in the content.

Use semantic navigation and section headings. Keep the navigation controls as real links so users can activate them directly, not only scroll through the document.

## 6. Nested lists and multiple targets

Nested navigation can represent subsections, but every target must remain unique and reachable. Keep the nesting shallow. When a page has multiple Scrollspy navigation groups, each must target its own container and content region. Avoid ambiguous IDs or duplicate targets.

## 7. Accessibility and testing

- Name the navigation landmark.
- Use real fragment links and matching unique IDs.
- Ensure the scroll region is keyboard accessible when needed.
- Keep visible focus and a clear active state.
- Account for sticky headers with scroll margin or an appropriate offset.
- Test both direct link activation and manual scrolling.
- Verify behavior after dynamic content changes.

## 8. Common mistakes

### Target selector is wrong

The value of `data-bs-target` must select the navigation element.

### Fragment ID is missing

Every navigation link needs a matching unique section ID.

### Wrong scroll container

Configure Scrollspy on the region that actually scrolls, not an unrelated wrapper.

### Fixed header hides heading

Use an appropriate scroll margin or supported offset so the heading remains visible.

### Active state is too subtle

Make the selected navigation item easy to distinguish and keep section headings descriptive.

### Dynamic content breaks detection

Refresh or reinitialize after content changes according to the installed version's API.

## 9. Exercises with solutions

### Exercise 1: Match a section link

What ID must exist for a link with `href="#examples"`?

**Solution:** An element with `id="examples"`.

### Exercise 2: Select the navigation target

If the navigation has `id="page-index"`, what should `data-bs-target` be?

**Solution:** `data-bs-target="#page-index"`.

### Exercise 3: Make a nested scroll area keyboard accessible

What can make a custom scrolling region focusable?

**Solution:** Add `tabindex="0"` and ensure it has a clear purpose and usable keyboard scrolling.

### Exercise 4: Fix a hidden heading

What CSS property can provide space above a section after fragment navigation?

**Solution:** `scroll-margin-top`, set to a value that accounts for the fixed header.

### Exercise 5: Identify a dynamic content issue

What should be considered after adding new sections to the page after initialization?

**Solution:** Refresh or reinitialize Scrollspy so it can detect the new targets, using the API for the installed version.

## 10. Solved coding challenge: chapter contents navigation

### Challenge

Create a named contents navigation for Introduction and Examples, connect it to a scrollable article region, and ensure each fragment points to a section.

### Solution

```html
<nav id="article-contents" class="nav flex-column" aria-label="Article contents">
  <a class="nav-link" href="#introduction">Introduction</a>
  <a class="nav-link" href="#examples">Examples</a>
</nav>

<main data-bs-spy="scroll" data-bs-target="#article-contents" tabindex="0"
  class="scrollspy-example" style="height: 18rem; overflow-y: auto;">
  <section id="introduction">
    <h2>Introduction</h2>
    <p>Learn the purpose of this chapter before exploring its examples.</p>
  </section>
  <section id="examples">
    <h2>Examples</h2>
    <p>Use the examples to practice each concept.</p>
  </section>
</main>
```

The navigation ID matches the Scrollspy target. Each fragment corresponds to a unique section ID. The content area is focusable and scrollable.

### Verification checklist

- Load the Bootstrap JavaScript bundle.
- Click both navigation links and confirm the correct section appears.
- Scroll the content and observe the active navigation state.
- Use keyboard scrolling when the article region has focus.
- Check focus visibility and section headings.

## Chapter checkpoint

You are ready to continue when you can connect Scrollspy navigation to real sections and identify the correct element to configure as the scroll container.

## Quick recap

- Scrollspy tracks sections and updates a related navigation state.
- The navigation target and section IDs must match.
- Configure the element that actually scrolls.
- Account for fixed headers and dynamically added content.
- Test links, scrolling, keyboard use, and active-state contrast.

## References

- [Bootstrap ScrollSpy](https://getbootstrap.com/docs/5.3/components/scrollspy/)
