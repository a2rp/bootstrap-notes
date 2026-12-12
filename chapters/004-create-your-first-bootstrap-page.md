# Chapter 004: Create Your First Bootstrap Page

## What you will learn

In this chapter, you will create a valid HTML document for a small welcome page, add Bootstrap-style classes, understand the role of the viewport setting, and check your page at more than one screen width. Chapter 005 will show how to load Bootstrap's stylesheet and JavaScript into the project.

## 1. Start with a valid HTML document

A web page begins with a document structure. The browser uses this structure to understand the language, metadata, page title, and visible content.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My First Bootstrap Page</title>
  </head>
  <body>
    <h1>Hello, learner!</h1>
    <p>This is my first page.</p>
  </body>
</html>
```

The doctype asks the browser to use modern HTML rules. The `html` element wraps the document. The `head` contains page information and loaded resources. The `body` contains content shown in the page. The `title` appears in the browser tab and helps identify the page.

## 2. Understand the viewport setting

This line is important for mobile layouts:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

It tells a mobile browser to use the device's viewport width for layout and to begin at a normal zoom level. Without a viewport declaration, a phone can lay out the page as if it were a much wider desktop page and then shrink the result. Text and controls may appear too small.

The viewport declaration does not itself make the page responsive. It gives responsive CSS a useful viewport to work with. You still need layouts and styles that fit the available width.

## 3. Use Bootstrap classes in HTML

Bootstrap classes can be written in your HTML even before the stylesheet is loaded. The browser will display the semantic content, but those classes will not have Bootstrap's appearance until the stylesheet is available.

```html
<main class="container">
  <h1 class="display-5">Welcome to my page</h1>
  <p class="lead">I am learning to build responsive interfaces.</p>
  <a class="btn btn-primary" href="lessons.html">See the lessons</a>
</main>
```

`container` is intended to provide a centered content area with responsive width behavior. `display-5` and `lead` are typography styles. `btn` and `btn-primary` style an anchor as a primary button. The anchor's `href` still makes it a navigation link.

The exact appearance depends on the Bootstrap stylesheet loaded by the project. If you see plain text and a plain link, that can simply mean the stylesheet is not yet connected.

## 4. Put related content into meaningful sections

HTML elements should describe what the content is. A small page can use a header, main content, a section, and a footer:

```html
<body>
  <header>
    <p>Study Notes</p>
  </header>

  <main>
    <section aria-labelledby="welcome-title">
      <h1 id="welcome-title">Learn Bootstrap step by step</h1>
      <p>Practice responsive layouts and reusable interface patterns.</p>
      <a href="chapters.html">Browse chapters</a>
    </section>
  </main>

  <footer>
    <p>Made for learning.</p>
  </footer>
</body>
```

The `header` introduces the page or a section. The `main` identifies the primary content. A `section` groups related material and usually has a heading. The `footer` contains closing or supporting information.

Use a `div` when you need a generic grouping and no more meaningful element fits. Do not choose a semantic element only because its name sounds useful. For example, use a `nav` for a major navigation group, not for every row of links.

## 5. Make headings form a clear outline

Use headings to describe the structure of the content. Usually, each page has one primary `h1`, followed by `h2` headings for main sections and `h3` headings for subsections.

```html
<main>
  <h1>Bootstrap Practice</h1>
  <section>
    <h2>What you will learn</h2>
    <p>Build layouts and style reusable components.</p>
    <h3>Responsive layout</h3>
    <p>Adapt content to available screen space.</p>
  </section>
</main>
```

Choose heading levels based on document hierarchy, not on the font size you want. Bootstrap provides display classes when you need a particular appearance while preserving a meaningful heading level.

## 6. Add a small Bootstrap-style welcome page

Here is a complete first page. It uses a few familiar classes and meaningful HTML:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Study Notes</title>
  </head>
  <body>
    <header class="container py-3">
      <p class="fw-bold mb-0">Study Notes</p>
    </header>

    <main class="container py-5">
      <section class="p-4 bg-light rounded-3" aria-labelledby="page-title">
        <p class="text-primary fw-semibold">A friendly starting point</p>
        <h1 id="page-title" class="display-5">Build your first responsive page</h1>
        <p class="lead">
          Learn how page structure, layout, and reusable styles fit together.
        </p>
        <a class="btn btn-primary" href="chapters.html">Start learning</a>
      </section>
    </main>

    <footer class="container py-3">
      <p class="text-muted">Study one idea, then practice it.</p>
    </footer>
  </body>
</html>
```

This page is valid as a starting document. It will look mostly unstyled until the project loads Bootstrap's CSS. The text and semantic structure remain useful even before styling loads.

## 7. Load your custom CSS after the toolkit CSS

When you later connect the Bootstrap stylesheet, add your own stylesheet after it:

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Study Notes</title>
  <!-- Load the Bootstrap stylesheet here. -->
  <link rel="stylesheet" href="css/styles.css">
</head>
```

The order matters when both stylesheets set the same property with similar selector strength. Loading your stylesheet after Bootstrap makes it easier for your project rules to override toolkit defaults. It does not guarantee an override in every case because CSS specificity and cascade layers also matter.

Keep custom style rules in `css/styles.css` rather than editing a downloaded dependency file.

## 8. Make the page work before styling it

It is useful to check the page's content and navigation even when the toolkit styles are absent:

- Is the page title descriptive?
- Is the main heading clear?
- Can someone understand the content in reading order?
- Do links have meaningful names?
- Are image alternatives provided when images are added?
- Does the page remain usable when styles fail to load?

Styling should improve a useful document, not hide missing content or confusing navigation.

## 9. Inspect the page in the browser

After saving `index.html`, open it in a browser or serve it from a local development server. Resize the browser or use the responsive device preview in developer tools.

Look for:

1. Text that overflows horizontally.
2. Long words or links that force the layout too wide.
3. Sections that lose their order or become hard to read.
4. Buttons and links that are too close together.
5. Headings that wrap in an awkward way.

Responsive design is not only about columns. Text length, image dimensions, button labels, and spacing all affect whether a page fits.

## 10. Common first-page mistakes

### Forgetting the viewport meta element

The page may appear zoomed out on a mobile browser. Add the viewport element to the document head.

### Putting visible content in the head

Visible page content belongs in the body. Keep metadata, title, and resource references in the head.

### Skipping heading structure

Use headings to organize the page. Do not use a paragraph merely because its default size looks convenient.

### Expecting classes to work without CSS

Class names are just text in the HTML until a stylesheet defines them. Load Bootstrap and your custom CSS before expecting visual changes.

### Making every control a button

Use an anchor when the user navigates and a button when the user performs an action. Styling does not change the control's meaning.

### Using a fixed page width

Avoid setting the whole page to a fixed pixel width. Use responsive layout tools and allow content to fit narrower viewports.

## 11. Exercises with solutions

### Exercise 1: Find the document parts

In a standard HTML page, where do the visible heading and paragraph go: inside `head` or inside `body`?

**Solution:** Put visible page content such as headings and paragraphs inside `body`. The `head` contains metadata, the title, and resource references.

### Exercise 2: Explain the viewport

Does the viewport meta element automatically create a responsive layout?

**Solution:** No. It gives mobile browsers a viewport that matches the device width and a normal initial scale. Responsive CSS and layout choices are still needed.

### Exercise 3: Choose heading levels

A page has a main heading, then a section called "Lessons," followed by a subsection called "Grid basics." Which heading levels are a sensible starting choice?

**Solution:** Use `h1` for the page's main heading, `h2` for "Lessons," and `h3` for "Grid basics," assuming that hierarchy matches the surrounding page structure.

### Exercise 4: Link or action control

A control opens another HTML page. Should it be an anchor or a button?

**Solution:** Use an anchor with an `href`, because the control navigates to another location.

### Exercise 5: Why does the class look plain?

You wrote `<p class="lead">Introductory text</p>`, but it looks like a normal paragraph. Give two possible reasons.

**Solution:** The Bootstrap stylesheet may not be loaded, or the loaded stylesheet may be from a version that does not define the class as expected. Check the stylesheet request and the selected version.

## 12. Solved coding challenge: create a first course page

### Challenge

Write a complete HTML page for a beginner course. It must have a descriptive browser title, a viewport declaration, one main heading, a short description, one navigation link, and a footer. Use a few Bootstrap-style classes but keep the HTML meaningful.

### Solution

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Responsive Web Basics Course</title>
  </head>
  <body>
    <header class="container py-3">
      <p class="fw-bold mb-0">Responsive Web Basics</p>
    </header>

    <main class="container py-5">
      <section class="p-4 bg-light rounded-3" aria-labelledby="course-title">
        <h1 id="course-title" class="display-5">Learn by building small pages</h1>
        <p class="lead">
          Practice page structure, responsive layouts, and interface components.
        </p>
        <a class="btn btn-primary" href="lessons.html">View the lessons</a>
      </section>
    </main>

    <footer class="container py-3">
      <p class="text-muted">Practice a little every day.</p>
    </footer>
  </body>
</html>
```

The title describes the page in the browser tab. The viewport declaration supports a mobile-width layout. The header, main section, and footer describe content roles. The anchor navigates to the lesson page. The Bootstrap classes style spacing and appearance when compatible Bootstrap CSS is loaded.

## Chapter checkpoint

You are ready for Chapter 005 if you can create a valid HTML document, explain the viewport setting, choose semantic elements for the page, and distinguish missing Bootstrap CSS from broken HTML structure.

## Quick recap

- Begin with a complete HTML document and a descriptive title.
- Put metadata in the head and visible content in the body.
- Add the viewport declaration to support mobile layout behavior.
- Use meaningful semantic elements and a clear heading hierarchy.
- Bootstrap classes need the matching stylesheet to affect appearance.
- Inspect the page at narrow and wide viewport sizes.

## References

- [Bootstrap starter template](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
