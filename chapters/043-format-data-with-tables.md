# Chapter 043: Format Data with Tables

## What you will learn

You will style tabular data with Bootstrap, use correct table semantics, add captions and row or column emphasis, and keep wide tables usable on small screens.

## 1. When to use a table

Use a table when information has meaningful row and column relationships, such as a course schedule or an inventory. Do not use a table only to position page content. Use layout tools such as grid or flexbox for page structure.

## 2. Create a semantic table

```html
<table class="table">
  <caption>Upcoming course sessions</caption>
  <thead>
    <tr>
      <th scope="col">Course</th>
      <th scope="col">Date</th>
      <th scope="col">Seats</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">CSS foundations</th>
      <td>June 12</td>
      <td>8</td>
    </tr>
    <tr>
      <th scope="row">Responsive design</th>
      <td>June 19</td>
      <td>4</td>
    </tr>
  </tbody>
</table>
```

Use `<thead>` and `<tbody>` to group table content. Header cells use `<th>`, and `scope="col"` or `scope="row"` clarifies the relationship. A caption explains what the data represents.

## 3. Add common visual styles

Bootstrap table classes can add striping, hover feedback, borders, compact spacing, or a dark color treatment:

```html
<table class="table table-striped table-hover table-bordered">
  <!-- semantic table content -->
</table>
```

Choose only styles that help readers scan and compare values. Do not add hover styling to suggest that a row is interactive unless it actually is.

For a compact table, use `table-sm`. For dark styling, use the table color classes supported by your Bootstrap version, and verify text and border contrast in the chosen theme.

## 4. Emphasize a row or cell

Use contextual classes to draw attention to a relevant row or cell:

```html
<tr class="table-success">
  <th scope="row">Completed lesson</th>
  <td>Finished</td>
  <td>100%</td>
</tr>
```

Color should not be the only signal. Include text such as “Finished” or an icon with an accessible name. Apply emphasis sparingly so the table remains easy to scan.

## 5. Make a wide table responsive

Wrap a wide table in a responsive container so it can scroll horizontally on a small viewport:

```html
<div class="table-responsive">
  <table class="table">
    <caption>Monthly course activity</caption>
    <thead>
      <tr><th scope="col">Learner</th><th scope="col">January</th><th scope="col">February</th><th scope="col">March</th></tr>
    </thead>
    <tbody>
      <tr><th scope="row">Asha</th><td>4 lessons</td><td>6 lessons</td><td>5 lessons</td></tr>
    </tbody>
  </table>
</div>
```

The wrapper allows horizontal scrolling at all widths when using the base class. Responsive variants can activate at configured breakpoints. A screen reader and keyboard user still need to understand the table structure. Do not hide important columns without providing another way to access their information.

## 6. Keep columns understandable

Write concise headings and keep values in the correct columns. If a table has many columns, consider splitting it into focused tables or adding a way to select which data is shown. A table that requires constant horizontal scrolling can be difficult to compare.

Use consistent formats for dates, currency, and numbers. Align values in a way that helps comparison, while preserving readability.

## 7. Accessibility checks

- Add a descriptive caption or an accessible name.
- Use `<th>` for headers and specify scope where useful.
- Preserve a logical reading order.
- Do not rely only on color or hover to convey status.
- Check keyboard access to a horizontally scrolling wrapper.
- Verify that text remains readable when zoomed.
- Avoid using tables as a page layout technique.

## 8. Common mistakes

### Missing header relationships

Data cells become difficult to interpret when the row and column headings are not marked up.

### No caption or context

Tell users what the table describes.

### Using hover to imply action

Only use row hover styles as a scanning aid, unless rows are actually interactive and operable.

### Hiding overflow

Do not clip columns in a way that makes values impossible to reach. Use a responsive wrapper or redesign the data view.

### Using a table for layout

Use layout components for page composition. Tables are for data relationships.

## 9. Exercises with solutions

### Exercise 1: Mark a column heading

What element should contain a heading such as “Price” in a table header row?

**Solution:** Use `<th scope="col">Price</th>`.

### Exercise 2: Mark a row heading

How should the name of a product in each row be marked?

**Solution:** Use a row header such as `<th scope="row">Notebook</th>`.

### Exercise 3: Choose a wrapper

What can prevent a wide table from forcing the entire page to overflow on a phone?

**Solution:** Place the table inside a `.table-responsive` wrapper.

### Exercise 4: Interpret a status color

Should green background alone mean “Complete”?

**Solution:** No. Include text or another accessible status indicator.

### Exercise 5: Choose a layout element

Should a table be used to make two page sections sit side by side?

**Solution:** No. Use CSS layout such as grid or flexbox. Tables represent data.

## 10. Solved coding challenge: learner progress table

### Challenge

Create a compact, striped, hoverable table showing learner names and completed lessons. Include a caption, column headers, row headers, and a responsive wrapper.

### Solution

```html
<div class="table-responsive">
  <table class="table table-sm table-striped table-hover">
    <caption>Learner progress by course</caption>
    <thead>
      <tr>
        <th scope="col">Learner</th>
        <th scope="col">Course</th>
        <th scope="col">Completed lessons</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Asha</th>
        <td>HTML foundations</td>
        <td>8 of 10</td>
      </tr>
      <tr>
        <th scope="row">Ravi</th>
        <td>Responsive design</td>
        <td>5 of 8</td>
      </tr>
    </tbody>
  </table>
</div>
```

The caption describes the table, the header scope clarifies relationships, and the wrapper handles narrow widths. The hover class is only a visual scanning aid, not a claim that rows are clickable.

### Verification checklist

- Read the table from top to bottom and confirm headings make each value understandable.
- Scroll the table horizontally on a narrow screen if needed.
- Confirm no important value is clipped.
- Check color contrast and do not infer status from color alone.

## Chapter checkpoint

You are ready to continue when you can build a semantic table, style it for scanning, and make a wide data set usable on small screens.

## Quick recap

- Tables represent row and column data relationships.
- Use captions, header cells, and scope to explain the data.
- Apply striping and hover only when they improve scanning.
- Wrap wide tables responsively and preserve access to all values.

## References

- [Bootstrap tables](https://getbootstrap.com/docs/5.3/content/tables/)
