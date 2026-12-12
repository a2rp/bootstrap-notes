# Chapter 002: Understand Bootstrap and Its Design Approach

## What you will learn

This chapter explains how to think about Bootstrap before adding it to a project. You will compare a toolkit-based workflow with writing every style yourself, understand mobile-first design, learn how class names form a practical interface, and recognize where Bootstrap's defaults help and where your own decisions still matter.

## 1. A toolkit gives you building blocks

Imagine you are furnishing a new room. You can build every shelf and chair from raw materials, or begin with ready-made pieces and adjust them to fit. Bootstrap is like a collection of reusable interface building blocks. It gives you a starting point for common layout and styling tasks.

For instance, a custom button might need a color, border, padding, radius, focus style, hover style, and disabled style. Repeating all of those declarations for every button can cause inconsistencies. A shared button class gives the project a common baseline:

```html
<button class="btn btn-primary" type="button">Save</button>
<button class="btn btn-primary" type="button">Continue</button>
```

The two buttons use the same visual recipe. If the design later calls for a different primary-button appearance, a shared style is easier to maintain than many slightly different rules.

## 2. Toolkit, library, and framework in everyday terms

People use these terms in different ways, but a beginner can think about them like this:

- A **library** is code you call when you need a particular capability.
- A **framework** offers conventions and building blocks that shape how you organize part of an application.
- A **toolkit** is a practical collection of reusable tools for a specific kind of work.

Bootstrap is often called a CSS framework or front-end toolkit. The label matters less than understanding what you get: CSS classes for common styling and layout, plus optional JavaScript plugins for selected interactive patterns.

Bootstrap does not decide your data model, server routes, business rules, or page content. You provide the HTML and application logic. Bootstrap helps style and arrange the interface.

## 3. The mobile-first idea

Mobile-first design starts with the constraints of a narrow screen and adds layout changes as more space becomes available. It does not mean a page is only for phones. It means the base layout should work when space is limited, then wider layouts can make use of the extra room.

Consider a product page:

```text
Narrow view                 Wide view
+------------------+        +-------------------+-------------+
| Product image    |        | Product image     | Details     |
+------------------+        |                   |             |
| Product details  |        +-------------------+-------------+
+------------------+
```

On a narrow screen, placing the image and details in a vertical reading order is natural. On a wider screen, the image and details can appear side by side. The content remains the same; the arrangement changes.

### Why begin with the narrow layout?

1. It forces you to decide what matters most.
2. It reduces the risk of horizontal overflow on phones.
3. It gives a usable baseline before more layout rules are added.
4. It encourages testing content at the size where space is tight.

Mobile-first does not mean making the desktop experience an afterthought. Test both narrow and wide layouts as you build.

## 4. Responsive classes describe when a change applies

Many responsive class names combine a basic task with a breakpoint. For example:

```html
<div class="d-block d-md-flex">
  <div>First item</div>
  <div>Second item</div>
</div>
```

Read the idea from left to right:

- `d-block` requests block display as the base behavior.
- `d-md-flex` requests flex display at the `md` breakpoint and wider.

The exact breakpoint widths are defined by the Bootstrap version and configuration loaded by your project. The important design idea is the mobile-first pattern: a base choice applies at narrow widths, then a breakpoint class changes it for larger viewports.

Another example:

```html
<div class="text-center text-lg-start">
  The alignment changes on large screens.
</div>
```

The text is centered in the base layout and becomes left-aligned at the `lg` breakpoint and wider. Responsive classes are not magic guesses. They are clear instructions about a layout change at a named threshold.

## 5. Class names are a small vocabulary

Bootstrap's class names are an API for describing common interface choices in HTML. Learning the vocabulary takes practice. A few examples:

```html
<div class="container">Content</div>
<p class="mb-3">A paragraph with bottom spacing</p>
<div class="d-flex gap-2">Two items</div>
<button class="btn btn-outline-secondary">Cancel</button>
```

The classes communicate ideas such as a content container, a spacing adjustment, a flex layout, or a button style. You do not need to memorize every class. Learn how class families are named, then look up or inspect the exact class when you need it.

### Keep class lists understandable

This can be hard to scan:

```html
<section class="container py-5 px-3 bg-light rounded shadow-sm border mt-4 mb-4">
  Content
</section>
```

Each class has a purpose, but a long string can hide the structure. Add classes gradually and use custom CSS when a repeated design decision deserves a meaningful project class:

```html
<section class="container page-section">
  Content
</section>
```

```css
.page-section {
  margin-block: 2rem;
  padding: 2rem 1rem;
}
```

The Bootstrap container still handles the content width. The project class expresses a page-specific section style.

## 6. Consistency is useful, but not a complete design

Reusable defaults help a site feel consistent. Buttons can share sizing, forms can share spacing, and alerts can share a familiar structure. But a set of defaults cannot know the purpose of your product or the needs of your users.

Before choosing a component, ask:

- What does the user need to do or understand?
- Which HTML element communicates that meaning?
- Which component pattern fits that purpose?
- Does the content still work on a narrow screen?
- Can a keyboard user reach and operate it?
- Does text remain readable without relying on color alone?

For example, a green alert is not enough to explain success. Include a clear message:

```html
<div class="alert alert-success" role="status">
  Your changes were saved.
</div>
```

The words communicate the result. The color adds a visual cue.

## 7. Semantic HTML and Bootstrap work together

Use an element for its purpose, then style it. An anchor navigates to a location. A button performs an action. A heading names a section. A form groups controls for submitting information.

Navigation example:

```html
<a class="btn btn-primary" href="account.html">Open account</a>
```

Action example:

```html
<button class="btn btn-primary" type="button">Open menu</button>
```

The first control changes location. The second is an action control. They may look similar, but their meanings differ. Choosing the right element supports keyboard behavior, assistive technology, and expected browser behavior.

## 8. Bootstrap does not remove the need for CSS

Bootstrap handles many common patterns, but custom CSS remains useful for:

- Brand colors and typography.
- Page-specific spacing or layout details.
- A unique component that the toolkit does not provide.
- A small adjustment that improves a particular screen.

Example:

```html
<article class="card product-card">
  <div class="card-body">
    <h2 class="card-title">Field notebook</h2>
    <p class="card-text">A durable notebook for daily ideas.</p>
  </div>
</article>
```

```css
.product-card {
  max-width: 24rem;
  border-top: 0.25rem solid #176b5b;
}
```

The card classes provide a familiar component base. The `product-card` class adds a project-specific detail. Avoid rewriting every default just to prove you can use CSS. Customize intentionally.

## 9. Benefits and trade-offs

### Benefits

- Faster page assembly because common patterns are ready to use.
- More consistent styles across similar controls.
- Responsive layout helpers that reduce repetitive CSS.
- A shared vocabulary that teammates can recognize.
- Useful defaults for prototypes and many production interfaces.

### Trade-offs

- Class-heavy markup can become difficult to scan.
- A default appearance may resemble other sites unless customized.
- Unused CSS or JavaScript can add unnecessary page weight.
- A component still needs correct content, semantics, and accessibility work.
- Version differences can make copied snippets behave unexpectedly.

The goal is not to use Bootstrap everywhere. The goal is to decide whether its reusable patterns make the project easier to build and maintain.

## 10. A simple decision process

When building a page, use this sequence:

1. Write the content and choose semantic HTML.
2. Sketch the narrow layout first.
3. Identify repeated patterns, such as buttons, cards, and form fields.
4. Use toolkit classes for the common baseline.
5. Add responsive changes where the design actually needs them.
6. Add project CSS for brand-specific or unique details.
7. Test keyboard use, content readability, and multiple screen widths.
8. Remove unused classes and dependencies.

### Example: a small course page

The content might be:

```text
Page heading
One-sentence introduction
Three lesson cards
One link to all lessons
```

A reasonable build plan is:

1. Use a top-level heading and a paragraph for the introduction.
2. Put the three lessons in a list or section with headings.
3. Use a container and responsive columns to arrange the cards.
4. Use a consistent card pattern for each lesson.
5. Use a link for navigation to the full lesson list.
6. Check that cards stack cleanly when the viewport becomes narrow.

This plan begins with meaning and content, then applies layout and styling.

## 11. Version awareness

Class names, component options, and JavaScript behavior can change across major releases. Before using an example, confirm that your project and the example use compatible versions. A package manager, local files, or hosted files can each load a specific release. Mixing CSS from one release with JavaScript from another can create confusing results.

Record the version in your project notes or dependency file. If a component does not respond, check the loaded version and required script before rewriting the markup.

## 12. Exercises with solutions

### Exercise 1: Mobile-first reasoning

You have an article and a related-links panel. Which should be the starting layout on a narrow screen: two columns or one stacked column? Explain why.

**Solution:** Start with one stacked column. The article and links can fit the available width without squeezing text or forcing horizontal scrolling. A wider screen can introduce two columns when there is enough room.

### Exercise 2: Link or button?

Choose the correct element for each task:

1. Go to the checkout page.
2. Expand a filter panel without leaving the page.

**Solution:** Use an anchor for task 1 because it navigates. Use a button for task 2 because it performs an action on the current page.

```html
<a href="checkout.html">Go to checkout</a>
<button type="button" aria-expanded="false">Show filters</button>
```

The second example still needs behavior to expand and collapse the panel and update the expanded state.

### Exercise 3: Spot a false assumption

True or false: adding `btn btn-primary` makes a button save data.

**Solution:** False. Those classes style the button. A form submission or application code must perform the save operation.

### Exercise 4: Explain a responsive pair

What is the intended relationship between `d-block` and `d-md-flex`?

**Solution:** The element uses block display by default, then changes to flex display from the medium breakpoint upward. The exact threshold depends on the loaded version and configuration.

### Exercise 5: Use a custom class appropriately

You use the same custom top border on every product card. Should you repeat a long list of utility classes on each card or make a reusable project class?

**Solution:** A reusable project class is usually clearer when the same product-card treatment appears repeatedly.

```html
<article class="card product-card">...</article>
```

Then define the repeated product-specific styling once in the project's CSS.

## 13. Solved coding challenge: make a responsive lesson section plan

### Challenge

Write semantic HTML for a lesson section with a heading, a short introduction, and two lesson summaries. Use Bootstrap-style classes so the summaries can become columns on wider screens. Explain the narrow and wide behavior.

### Solution

```html
<section class="container py-4" aria-labelledby="lessons-heading">
  <h2 id="lessons-heading">Start learning</h2>
  <p>Choose a short lesson and practice the example.</p>

  <div class="row g-3">
    <article class="col-12 col-md-6">
      <div class="card h-100">
        <div class="card-body">
          <h3 class="card-title">Build a page layout</h3>
          <p class="card-text">Arrange content with a responsive grid.</p>
          <a class="btn btn-primary" href="layout.html">Open layout lesson</a>
        </div>
      </div>
    </article>

    <article class="col-12 col-md-6">
      <div class="card h-100">
        <div class="card-body">
          <h3 class="card-title">Style a form</h3>
          <p class="card-text">Create readable labels and controls.</p>
          <a class="btn btn-outline-primary" href="forms.html">Open form lesson</a>
        </div>
      </div>
    </article>
  </div>
</section>
```

`col-12` gives each lesson the full row on narrow screens, so the cards stack. `col-md-6` gives each card half of the row from the medium breakpoint upward. `g-3` adds a consistent gap between columns. The section has a heading association for assistive technology. The cards use anchors because each action opens another page. The example assumes the project has loaded compatible Bootstrap styles.

### How to evaluate it

- On a narrow screen, the two lesson cards appear one after another.
- On a wider screen, the cards share a row.
- Each card has a heading that describes its lesson.
- Each navigation link has a distinct, meaningful label.
- If a project uses another Bootstrap release, verify the class names against that release.

## Chapter checkpoint

You are ready to continue if you can describe the mobile-first approach, explain why HTML semantics still matter when classes are used, and name one benefit and one trade-off of a toolkit.

## Quick recap

- Bootstrap supplies reusable building blocks for layout, styling, and selected interactions.
- Begin with a narrow layout, then add changes for wider screens.
- Responsive classes express where a change should begin.
- Use semantic HTML and let classes handle presentation.
- Custom CSS complements Bootstrap when it expresses a project-specific need.
- Keep versions compatible and test the result at more than one screen width.

## References

- [Bootstrap getting started](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
