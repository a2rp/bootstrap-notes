# Chapter 033: Add Dropdown Menus

## What you will learn

You will build a dropdown menu, connect its button to the Bootstrap JavaScript plugin, add accessible names and state, and choose menu contents that work with a mouse, keyboard, and touch screen.

## 1. What a dropdown does

A dropdown keeps a short set of related choices hidden until a user asks to see them. It is useful for actions such as selecting an account task or opening a compact group of destinations. It is not a replacement for every navigation link. If choices are important and should always be visible, use ordinary links or a navigation component instead.

## 2. Create a basic action dropdown

```html
<div class="dropdown">
  <button class="btn btn-primary dropdown-toggle" type="button"
    data-bs-toggle="dropdown" aria-expanded="false">
    Course actions
  </button>
  <ul class="dropdown-menu">
    <li><button class="dropdown-item" type="button">Save course</button></li>
    <li><button class="dropdown-item" type="button">Share course</button></li>
    <li><button class="dropdown-item" type="button">Report a problem</button></li>
  </ul>
</div>
```

The outer `.dropdown` provides a positioning context. The toggle is a real button. The menu contains actions, so each item is also a button. For destinations, use links instead:

```html
<li><a class="dropdown-item" href="account.html">Account settings</a></li>
```

Use an `<a>` when activation navigates to another location. Use a `<button>` when activation performs an action on the current page.

## 3. Load the JavaScript behavior

Dropdowns need Bootstrap's JavaScript plugin. The bundle includes the positioning dependency used by the plugin. If the menu never opens, verify that the matching JavaScript bundle is loaded, the button has `data-bs-toggle="dropdown"`, and the browser console has no script errors.

The HTML attributes configure the plugin without writing a separate click handler. You can also control a dropdown with JavaScript when the application needs programmatic behavior, as covered later in the course.

## 4. Use a split button

A split button separates the main action from the menu toggle. Keep the two actions distinct and give the icon-only toggle its own accessible name.

```html
<div class="btn-group">
  <button type="button" class="btn btn-success">Publish draft</button>
  <button type="button" class="btn btn-success dropdown-toggle dropdown-toggle-split"
    data-bs-toggle="dropdown" aria-expanded="false" aria-label="More publish options">
    <span class="visually-hidden">Toggle publish options</span>
  </button>
  <ul class="dropdown-menu dropdown-menu-end">
    <li><button class="dropdown-item" type="button">Schedule</button></li>
    <li><button class="dropdown-item" type="button">Save as draft</button></li>
  </ul>
</div>
```

The first button publishes immediately. The second opens additional choices. Do not make both controls look like they perform the same action.

## 5. Organize menu items

Use dividers and headings only when they clarify meaningful groups. A heading can label a section, but it is not itself an action.

```html
<ul class="dropdown-menu">
  <li><h6 class="dropdown-header">Learning</h6></li>
  <li><a class="dropdown-item" href="progress.html">View progress</a></li>
  <li><a class="dropdown-item" href="certificates.html">Certificates</a></li>
  <li><hr class="dropdown-divider"></li>
  <li><button class="dropdown-item" type="button">Sign out</button></li>
</ul>
```

Avoid making a long, deeply nested menu. A compact menu is easier to scan and operate.

## 6. Change alignment and placement

Use placement classes when a menu would otherwise extend beyond the viewport or overlap nearby content:

```html
<div class="dropdown">
  <button class="btn btn-outline-secondary dropdown-toggle" data-bs-toggle="dropdown"
    type="button" aria-expanded="false">More</button>
  <ul class="dropdown-menu dropdown-menu-end">
    <li><a class="dropdown-item" href="settings.html">Settings</a></li>
    <li><a class="dropdown-item" href="help.html">Help</a></li>
  </ul>
</div>
```

`dropdown-menu-end` aligns the menu to the end side of its trigger. Logical placement is more adaptable to right-to-left layouts than assuming a physical left or right side. Dropdowns can also open upward or sideways using the placement classes supported by the installed version.

## 7. Mark item states carefully

Use `.active` to show a selected item when that state is meaningful. Add `aria-current` when the item represents the current page or location. Use `disabled` for an unavailable choice, and make sure it is clear why the action cannot be used.

```html
<li><a class="dropdown-item active" href="current.html" aria-current="page">Current lesson</a></li>
<li><button class="dropdown-item" type="button" disabled>Export unavailable</button></li>
```

Visual styling alone does not communicate every state to assistive technology. Use semantic elements and state attributes that match the actual behavior.

## 8. Keyboard and touch behavior

Use the provided button and menu markup rather than recreating a dropdown from generic clickable elements. Test that keyboard users can focus the trigger, open the menu, move through choices, activate an item, and dismiss the menu. Also test touch input and visible focus styles.

Do not rely only on hover. Touch devices do not have a dependable hover action, and keyboard users need an operable trigger. Avoid placing essential controls in a menu that is difficult to discover.

## 9. Common mistakes

- **No JavaScript:** the menu stays closed because the dropdown plugin is missing.
- **Wrong trigger attribute:** use `data-bs-toggle="dropdown"` for the dropdown plugin.
- **Wrong element for the job:** use a link for navigation and a button for an action.
- **Icon-only toggle without a name:** provide an `aria-label` or visually hidden label.
- **Too many items:** reduce or regroup choices instead of creating an overwhelming menu.
- **Hover-only interaction:** keep the menu usable with click, keyboard, and touch.
- **Decorative active state:** only mark an item active when it really is selected or current.

## 10. Exercises with solutions

### Exercise 1: Choose the semantic element

Should a menu item that navigates to `billing.html` be a button or a link?

**Solution:** Use an anchor with `href="billing.html"`, because the choice navigates to another page.

### Exercise 2: Choose the element for an action

Should “Copy invite code” be a link or a button when it copies text on the current page?

**Solution:** Use a button, because it performs an action without navigating.

### Exercise 3: Fix the plugin trigger

The button uses `data-bs-toggle="collapse"` but should open a dropdown. What should the value be?

**Solution:** Change it to `data-bs-toggle="dropdown"` and load the Bootstrap JavaScript bundle.

### Exercise 4: Label the split toggle

What should be added if the second button only displays a small arrow?

**Solution:** Give it a descriptive accessible name, such as `aria-label="More publish options"`.

### Exercise 5: Diagnose a hover-only menu

Why is a menu that opens only on hover incomplete?

**Solution:** It may not work on touch screens or for keyboard users. Use the Bootstrap dropdown trigger and test keyboard operation.

## 11. Solved coding challenge: account menu

### Challenge

Create an account button that opens a menu with links to Profile and Preferences plus a Sign out action. Include a useful accessible name for the trigger and align the menu to its end side.

### Solution

```html
<div class="dropdown">
  <button class="btn btn-outline-primary dropdown-toggle" type="button"
    data-bs-toggle="dropdown" aria-expanded="false">
    Account
  </button>
  <ul class="dropdown-menu dropdown-menu-end">
    <li><a class="dropdown-item" href="profile.html">Profile</a></li>
    <li><a class="dropdown-item" href="preferences.html">Preferences</a></li>
    <li><hr class="dropdown-divider"></li>
    <li><button class="dropdown-item" type="button">Sign out</button></li>
  </ul>
</div>
```

The visible word “Account” names the trigger. The first two choices navigate, so they are links. Sign out performs an action, so it is a button. The divider separates account navigation from the session action.

### Verification checklist

- The Bootstrap JavaScript bundle is loaded.
- Activating the button opens and closes the menu.
- The trigger can be reached and activated from the keyboard.
- Links navigate to their destinations, while Sign out runs an action.
- The menu remains visible within the viewport at narrow widths.

## Chapter checkpoint

You are ready to continue when you can explain the difference between an action dropdown and navigation links, connect a toggle to the plugin, and test the menu without relying on hover.

## Quick recap

- A dropdown reveals a compact group of related choices.
- Use links for navigation and buttons for actions.
- The Bootstrap JavaScript plugin powers opening and dismissal.
- Split buttons need clearly distinct actions and a named toggle.
- Test keyboard, touch, focus visibility, and narrow viewport placement.

## References

- [Bootstrap dropdowns](https://getbootstrap.com/docs/5.3/components/dropdowns/)
