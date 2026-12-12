# Chapter 032: Create Responsive Navigation Bars

## What you will learn

You will build a responsive navbar with a brand, navigation links, and a collapse toggler. You will connect the control to the collapsed content, set accessible state attributes, and test the result at narrow and wide widths.

## 1. What is a navbar?

A navbar is a page-level navigation area. It commonly contains a brand link, primary navigation links, and optional actions such as search or account access.

A navbar should help people find important destinations. Keep its contents focused. A long list of every page can overwhelm users, especially on a phone.

## 2. Build a simple static navbar

```html
<nav class="navbar bg-body-tertiary" aria-label="Primary navigation">
  <div class="container">
    <a class="navbar-brand" href="index.html">Study Notes</a>
    <ul class="navbar-nav flex-row gap-3">
      <li class="nav-item"><a class="nav-link active" href="index.html" aria-current="page">Home</a></li>
      <li class="nav-item"><a class="nav-link" href="chapters.html">Chapters</a></li>
      <li class="nav-item"><a class="nav-link" href="about.html">About</a></li>
    </ul>
  </div>
</nav>
```

This static example does not collapse on small screens. It demonstrates the brand, navigation list, and link structure before adding interactive behavior.

## 3. Add responsive collapse behavior

Use `navbar-expand-*` to choose the width where the navbar becomes expanded. The collapse plugin handles the toggler interaction.

```html
<nav class="navbar navbar-expand-lg bg-body-tertiary" aria-label="Primary navigation">
  <div class="container">
    <a class="navbar-brand" href="index.html">Study Notes</a>

    <button
      class="navbar-toggler"
      type="button"
      data-bs-toggle="collapse"
      data-bs-target="#primary-menu"
      aria-controls="primary-menu"
      aria-expanded="false"
      aria-label="Toggle primary navigation">
      <span class="navbar-toggler-icon" aria-hidden="true"></span>
    </button>

    <div class="collapse navbar-collapse" id="primary-menu">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item">
          <a class="nav-link active" href="index.html" aria-current="page">Home</a>
        </li>
        <li class="nav-item"><a class="nav-link" href="chapters.html">Chapters</a></li>
        <li class="nav-item"><a class="nav-link" href="projects.html">Projects</a></li>
      </ul>
      <a class="btn btn-primary" href="sign-in.html">Sign in</a>
    </div>
  </div>
</nav>
```

The menu is collapsed below the `lg` expansion threshold and expanded at that threshold and above. The exact breakpoint depends on the Bootstrap version and configuration.

## 4. Connect the toggler to the menu

The `data-bs-target` value must match the menu element's `id`:

```html
data-bs-target="#primary-menu"
```

```html
id="primary-menu"
```

The `aria-controls` attribute also names the controlled element. `aria-expanded` begins as `false` when the panel is collapsed. Bootstrap's JavaScript plugin updates this state when the toggler is activated.

The toggler needs a label because the icon itself has no visible text. The label should describe the action, such as "Toggle primary navigation."

## 5. JavaScript is required for collapse

The CSS provides the navbar appearance. The JavaScript bundle provides the open and close behavior. If the toggler appears but the menu does not open:

1. Confirm the Bootstrap bundle is loaded.
2. Confirm it matches the loaded CSS version.
3. Check the console for errors.
4. Check that the target selector matches the menu ID exactly.
5. Confirm there is only one element with that ID.

Without JavaScript, a collapsed menu can remain unreachable. A production design should provide usable navigation and an appropriate fallback strategy for its requirements.

## 6. Put the navbar in a meaningful landmark

Use a `<nav>` element for navigation and give it an accessible name when the page has more than one navigation landmark:

```html
<nav aria-label="Primary navigation">...</nav>
<nav aria-label="Footer navigation">...</nav>
```

If the page has only one navigation landmark, an accessible name may not be necessary, but a clear name can still help distinguish its purpose. Use `aria-current="page"` for the current destination.

## 7. Align links and actions

The `navbar-nav` list contains navigation links. Utilities can push it and place an action at the other end:

```html
<ul class="navbar-nav me-auto">
  <!-- navigation items -->
</ul>
<a class="btn btn-outline-primary" href="account.html">Account</a>
```

`me-auto` uses an automatic logical end-side margin in the common left-to-right layout, separating the links from the action. For right-to-left layouts, logical direction behavior adapts.

## 8. Add a search form

```html
<form class="d-flex" role="search">
  <label class="visually-hidden" for="site-search">Search chapters</label>
  <input class="form-control me-2" id="site-search" type="search" placeholder="Search">
  <button class="btn btn-outline-primary" type="submit">Search</button>
</form>
```

The search role identifies the form purpose. The input has a label even though it is visually hidden. Placeholder text is a hint, not a replacement for a label.

On a narrow navbar, a wide search field may not fit. Move it into the collapsed region, make it full width when stacked, or provide a dedicated search page.

## 9. Choose a navbar color mode

Navbar text, background, toggler icon, and focus states must have enough contrast. A navbar background utility does not automatically guarantee a suitable foreground for every theme.

Use the color mode behavior supported by the project's Bootstrap release, then inspect:

- Brand text and link color.
- Hover and active states.
- Toggler icon and focus outline.
- Search placeholder and border.
- Account button.
- Dark and light mode if both are supported.

Do not assume an example's color mode attributes work in every release. Check the installed version.

## 10. Make long navigation fit

Keep primary navigation concise. If there are many destinations:

- Group less common links under an appropriate menu.
- Move secondary destinations to a footer or account menu.
- Keep the main action visible and easy to reach.
- Avoid hiding the only route to important content on small screens.

Do not add every page to the navbar. A focused set of destinations is easier to scan.

## 11. Common navbar mistakes

### Mismatched target and ID

The collapse button's target must match the menu ID.

### Missing accessible toggle label

The hamburger icon needs a text label for assistive technology.

### Forgetting the JavaScript bundle

The collapse will not toggle without the plugin.

### Using placeholder links

Use real destinations. A `#` link can jump the page and does not provide useful navigation.

### Not identifying the current page

Use active styling and `aria-current="page"` on the current destination.

### Hiding all navigation on mobile

The collapsed menu must have a usable control and state. Essential destinations should remain reachable.

## 12. Exercises with solutions

### Exercise 1: Connect a toggler

If the button targets `#site-menu`, what ID should the collapsible menu have?

**Solution:** `id="site-menu"`.

### Exercise 2: Name an icon-only toggler

What attribute can provide an accessible name for a hamburger button?

**Solution:** Use an `aria-label` such as `aria-label="Toggle primary navigation"`.

### Exercise 3: Mark the current destination

Which attribute identifies the current page link?

**Solution:** `aria-current="page"`.

### Exercise 4: Diagnose an inactive toggler

Name two checks if a navbar toggler does not open the menu.

**Solution:** Confirm the JavaScript bundle is loaded and that the target selector matches a unique menu ID. Also check version compatibility and console errors.

### Exercise 5: Label a search control

Can placeholder text replace a label for the search input?

**Solution:** No. Provide a programmatic label, visible or visually hidden.

## 13. Solved coding challenge: responsive course navbar

### Challenge

Create a navbar with a brand, links to Home and Chapters, and a Sign in action. Collapse it below the large breakpoint. Use a correctly labeled toggler, a unique target ID, and mark Home as the current page.

### Solution

```html
<nav class="navbar navbar-expand-lg bg-body-tertiary" aria-label="Primary navigation">
  <div class="container">
    <a class="navbar-brand" href="index.html">Course Notes</a>

    <button class="navbar-toggler" type="button"
      data-bs-toggle="collapse" data-bs-target="#course-menu"
      aria-controls="course-menu" aria-expanded="false"
      aria-label="Toggle primary navigation">
      <span class="navbar-toggler-icon" aria-hidden="true"></span>
    </button>

    <div class="collapse navbar-collapse" id="course-menu">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item">
          <a class="nav-link active" href="index.html" aria-current="page">Home</a>
        </li>
        <li class="nav-item"><a class="nav-link" href="chapters.html">Chapters</a></li>
      </ul>
      <a class="btn btn-primary" href="sign-in.html">Sign in</a>
    </div>
  </div>
</nav>
```

The menu uses the same ID referenced by the button. The toggler has a clear label, and the current page is marked. Bootstrap's JavaScript bundle is required for the collapse behavior.

### How to verify it

- At a wide viewport, the links and action are visible.
- At a narrow viewport, the toggler appears and opens the menu.
- `aria-expanded` updates when the menu opens and closes.
- Keyboard users can focus and activate the toggler and links.
- Text and icon contrast remain clear in the selected color mode.

## Chapter checkpoint

You are ready for Chapter 033 if you can create a responsive navbar, connect its collapse control to the right element, and explain which parts require JavaScript.

## Quick recap

- A navbar groups important page navigation and actions.
- Use a navigation landmark, brand link, and concise link list.
- `navbar-expand-*` selects the width where the menu expands.
- The toggler needs a matching target and ID, accessible label, and correct state.
- Bootstrap JavaScript powers the collapse behavior.
- Test mobile access, current-page state, color contrast, and keyboard interaction.

## References

- [Bootstrap navbar](https://getbootstrap.com/docs/5.3/components/navbar/)
