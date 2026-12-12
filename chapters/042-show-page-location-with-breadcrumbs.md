# Chapter 042: Show Page Location with Breadcrumbs

## What you will learn

You will build a breadcrumb trail that shows a page's location in a site hierarchy, identify the current page, and keep the trail concise and accessible.

## 1. What breadcrumbs show

Breadcrumbs show the path from a broad section to the current page. They help people understand where they are and move back to a parent section. They do not replace the main navigation or the browser's back control.

Use breadcrumbs when pages have a meaningful hierarchy. A flat site with only a few pages may not need them.

## 2. Create a basic breadcrumb

```html
<nav aria-label="Breadcrumb">
  <ol class="breadcrumb">
    <li class="breadcrumb-item"><a href="index.html">Home</a></li>
    <li class="breadcrumb-item"><a href="courses.html">Courses</a></li>
    <li class="breadcrumb-item active" aria-current="page">Bootstrap basics</li>
  </ol>
</nav>
```

The navigation landmark has a descriptive label. Breadcrumb order is represented by an ordered list. The current page is text rather than a link and has `aria-current="page"`.

## 3. Keep the hierarchy accurate

Every link should point to the actual parent or destination represented by its label. Do not create a breadcrumb from a sequence of pages the visitor happened to browse. Breadcrumbs normally reflect the site's information structure, not browser history.

Keep labels short and understandable. If a page title is long, use a concise breadcrumb label while keeping the page's main heading descriptive.

## 4. Change the separator

Bootstrap's breadcrumb separator can be customized using the supported CSS custom property:

```css
.breadcrumb {
  --bs-breadcrumb-divider: ">";
}
```

Use a separator that remains visually clear and does not distract from the labels. The separator is decorative, so it should not add confusing spoken text. Check how custom values are handled by the installed version.

## 5. Handle a long trail

Deep hierarchies can create a long breadcrumb row. Keep it responsive by allowing wrapping or placing it in a region that can fit the available width. Avoid hiding the only way to reach parent sections. In a narrow view, a compact trail can still show a useful parent and current location.

Do not truncate labels so aggressively that users cannot identify destinations. If some levels are omitted, make sure the remaining path is still meaningful.

## 6. Accessibility checks

- Use a `<nav>` landmark with a label such as “Breadcrumb”.
- Use an ordered list to express the hierarchy.
- Identify the current page with `aria-current="page"`.
- Do not make the current item appear to be a link if it is not one.
- Ensure every parent link has a real destination.
- Keep the trail readable at narrow widths and high zoom.

## 7. Common mistakes

### Breadcrumbs mirror browsing history

Use the content hierarchy, not the sequence of clicks the visitor made.

### Current page links to itself

Show the current item as text and use `aria-current="page"`.

### Missing accessible label

Name the navigation landmark so it can be distinguished from primary navigation.

### Wrong hierarchy

Each link should lead to a real parent section, not an unrelated page.

### Too many deep levels

Keep the path useful and concise. Review whether the site structure needs simplification.

## 8. Exercises with solutions

### Exercise 1: Identify the current item

Which breadcrumb item should have `aria-current="page"`?

**Solution:** The final item representing the current page.

### Exercise 2: Choose list type

Which list structure communicates ordered levels in a path?

**Solution:** An ordered list, `<ol>`.

### Exercise 3: Name the navigation landmark

What label could distinguish a breadcrumb nav from the primary navigation?

**Solution:** `aria-label="Breadcrumb"`.

### Exercise 4: Decide what the trail represents

Should the breadcrumb show pages visited in click order or the site's hierarchy?

**Solution:** The site's content hierarchy.

### Exercise 5: Fix a false destination

What should you do if a breadcrumb label does not have a real parent page?

**Solution:** Do not make it a link. Remove the false level or represent the real hierarchy accurately.

## 9. Solved coding challenge: lesson location

### Challenge

Show that a learner is viewing “Grid and columns” under Home, Courses, and Bootstrap. Make the first three levels navigable and mark the current page.

### Solution

```html
<nav aria-label="Breadcrumb">
  <ol class="breadcrumb">
    <li class="breadcrumb-item"><a href="index.html">Home</a></li>
    <li class="breadcrumb-item"><a href="courses.html">Courses</a></li>
    <li class="breadcrumb-item"><a href="bootstrap.html">Bootstrap</a></li>
    <li class="breadcrumb-item active" aria-current="page">Grid and columns</li>
  </ol>
</nav>
```

The first three items link to their actual parent pages. The final item identifies the current page without pretending to be a navigation link.

### Verification checklist

- The landmark is named Breadcrumb.
- The list order matches the site's hierarchy.
- Each parent link points to the correct page.
- The final item is current and is not an active link.
- The trail remains readable at narrow viewport widths.

## Chapter checkpoint

You are ready to continue when you can build a breadcrumb from the site hierarchy, label its navigation landmark, and identify the current page accessibly.

## Quick recap

- Breadcrumbs show a page's position in a site hierarchy.
- Use a named navigation landmark and an ordered list.
- Parent items link to real destinations.
- Mark the current page with `aria-current="page"`.
- Keep the trail concise and responsive.

## References

- [Bootstrap breadcrumbs](https://getbootstrap.com/docs/5.3/components/breadcrumb/)
