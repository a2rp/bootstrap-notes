# Chapter 003: Prepare Your Project and Development Tools

## What you will learn

You will prepare a small local project, understand the roles of the editor, browser, terminal, and package manager, decide how to manage a Bootstrap dependency, and check that your files are organized before adding page content.

## 1. The basic tools

A simple front-end project uses a few tools that have different jobs:

| Tool | Job |
| --- | --- |
| Code editor | Creates and edits HTML, CSS, and JavaScript files. |
| Browser | Displays the page and provides developer tools for inspection. |
| Terminal | Runs commands such as package installation and local development servers. |
| Package manager | Downloads and tracks project dependencies. |
| Version control | Records changes so you can review or recover your work. |

You do not need advanced tooling to understand Bootstrap. A basic HTML file and a browser are enough for the first exercises. A package manager becomes helpful when you want repeatable dependency versions, Sass compilation, or a larger application structure.

## 2. Make a clean project folder

Start with a dedicated folder for one practice project:

```text
bootstrap-practice/
  index.html
  css/
    styles.css
  js/
    app.js
  assets/
    images/
```

The folders are optional for a tiny first page, but they help as the project grows. Keep page files at the project root when there is only one page. Put custom styles in `css/styles.css`, custom scripts in `js/app.js`, and local images under `assets/images/`.

### Example using PowerShell

```powershell
New-Item -ItemType Directory -Path bootstrap-practice
Set-Location bootstrap-practice
New-Item -ItemType Directory -Path css, js, assets, assets/images
New-Item -ItemType File -Path index.html, css/styles.css, js/app.js
```

### Example using a Unix-like shell

```sh
mkdir -p bootstrap-practice/css bootstrap-practice/js bootstrap-practice/assets/images
cd bootstrap-practice
touch index.html css/styles.css js/app.js
```

Use the commands for your shell. If you prefer, create the same folders with your file manager and editor.

## 3. Open the project at its root

Open the `bootstrap-practice` folder itself in your editor. This matters because many tools resolve paths relative to the opened folder. If the editor opens only `index.html`, it may be harder to see the stylesheet, scripts, or project configuration beside it.

Before continuing, check that the files appear like this:

```text
bootstrap-practice
├── assets
│   └── images
├── css
│   └── styles.css
├── js
│   └── app.js
└── index.html
```

The tree shows one possible organization, not a rule that every project must follow.

## 4. Choose how Bootstrap will be included

There are two common approaches for a small learning project.

### 4.1 Use hosted CSS and JavaScript files

A page can load Bootstrap CSS and JavaScript from a hosted file service. This is quick for a temporary demo because there is no dependency installation step. The page needs the correct stylesheet reference and, for interactive components, the JavaScript bundle. The exact version and integrity attributes should come from the release chosen for the project.

For these notes, examples that need Bootstrap styles will assume the project has loaded a compatible version. To keep chapter files free of external references, later examples focus on the markup and class names rather than embedding hosted URLs.

### 4.2 Install Bootstrap as a project dependency

For a project that should have repeatable dependencies, use a package manager. First check that Node.js and npm are installed:

```sh
node --version
npm --version
```

Then initialize a project and install a chosen Bootstrap release. For a course project following Bootstrap 5 examples, one option is:

```sh
npm init -y
npm install bootstrap@5
```

The package manager records dependencies in `package.json` and creates a lock file that records the resolved package versions. Commit both files in a real project so another developer can install the same dependency tree.

The bare command `npm install bootstrap` chooses the package manager's current default version. That may not match the version used by an existing code sample. Select a version deliberately when compatibility matters.

## 5. Understand the important project files

### `package.json`

This file describes the project and records its direct dependencies and commands.

Simplified example:

```json
{
  "name": "bootstrap-practice",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "serve ."
  },
  "dependencies": {
    "bootstrap": "^5.3.0"
  }
}
```

The exact values depend on how the project is created. A package manager may generate and update this file. Avoid copying a version number from an old tutorial without checking what your project actually installed.

### The lock file

The package manager writes a lock file, commonly `package-lock.json` for npm. It pins the resolved dependency tree. Keep the lock file in version control for an application so installations are repeatable.

### `node_modules`

This folder contains installed packages. It can become large and is normally recreated from the package manifest and lock file. It is usually excluded from version control.

## 6. A minimal install workflow

From inside the project folder:

```sh
npm init -y
npm install bootstrap@5
```

To see what is installed:

```sh
npm list bootstrap
```

To reinstall dependencies from the manifest and lock file later:

```sh
npm install
```

The command does not itself make the page use Bootstrap. The HTML still needs to load the compiled CSS file, and interactive components need the JavaScript bundle. Chapter 005 explains dependency loading in more detail.

## 7. Use a local server when your project needs one

For a page that only uses local HTML, CSS, and images, opening `index.html` directly may be enough to preview its layout. A local development server is preferable when a project uses JavaScript modules, fetch requests, routing, or browser features that expect an HTTP origin.

A development server serves files from your project folder to your own browser. It is not automatically a public website. Use the server command supplied by your chosen editor or development tool, and start it from the project root so file paths resolve correctly.

If the page cannot find a file, check:

1. Is the server running from the intended folder?
2. Does the file path match the actual folder and filename?
3. Does the filename use the correct extension?
4. Is capitalization consistent? Some systems treat `Images` and `images` as different names.

## 8. Keep custom files separate from installed files

Do not edit files directly inside `node_modules`. Those are dependency files and can be replaced the next time packages are installed. Keep your changes in your own project files:

```text
bootstrap-practice/
  css/styles.css       Your custom CSS
  js/app.js            Your custom JavaScript
  node_modules/        Installed dependencies
```

If you want to change a Bootstrap color or spacing rule, use your own CSS or a Sass customization workflow. The relevant later chapters explain both approaches.

## 9. Check the project before writing page code

Use this short setup checklist:

- The project folder is open in the editor.
- `index.html` exists at the project root.
- The project has a clear location for custom CSS and JavaScript.
- The Bootstrap version is chosen and recorded if using a package manager.
- The browser can display a basic HTML page.
- The page is tested at a narrow width as well as a wide width.
- Custom code is not being saved inside the dependency folder.

## 10. Common setup problems

### `node` or `npm` is not recognized

The runtime or package manager may not be installed, or the terminal may not have refreshed its environment after installation. Close and reopen the terminal, then check the version commands again. If the commands still fail, use a plain HTML file for the initial lessons while resolving the setup.

### The browser shows unstyled HTML

The page might not have loaded the Bootstrap CSS file. Check the browser's developer tools for a failed stylesheet request, confirm the file path, and ensure the CSS reference is inside the document head. Also confirm that the selected file contains Bootstrap CSS rather than only your custom stylesheet.

### The styles load but a dropdown does not open

Visual styles and interactive behavior are separate. Check that the appropriate JavaScript bundle is loaded, that the markup uses attributes for the same Bootstrap release, and that the browser console has no script errors.

### A package install appears to succeed but the page has no change

Installing a dependency only adds files to the project. Your HTML or build setup must still load those files. Verify the installed package, the file path, and the browser's network panel.

### A copied command changes the wrong folder

Check the terminal's current directory before creating files or installing packages:

```sh
pwd
```

In PowerShell, use:

```powershell
Get-Location
```

Move into the project root before running project commands.

## 11. Exercises with solutions

### Exercise 1: Identify the tool

Which tool should you use to inspect a missing stylesheet request: the editor, terminal, or browser developer tools?

**Solution:** Use the browser developer tools to inspect the network request and console. Use the editor to correct the path after identifying the problem.

### Exercise 2: Locate custom code

Where should your own site-specific CSS go: inside `node_modules` or inside the project's `css/styles.css` file?

**Solution:** Put it in `css/styles.css`. Dependency files can be replaced during package installation, while the project stylesheet belongs to your application.

### Exercise 3: What does installation do?

After `npm install bootstrap@5`, is Bootstrap automatically visible on every page in the project?

**Solution:** No. The package is installed, but the page or build process must load its CSS. Interactive components also need the JavaScript bundle.

### Exercise 4: Choose direct file preview or a local server

Your page uses a JavaScript module and fetches a local JSON file. Which preview approach is more appropriate?

**Solution:** Use a local development server. Modern browser security rules can block some module and file requests when a page is opened directly from the filesystem.

### Exercise 5: Why keep a lock file?

What problem does the package manager lock file help prevent?

**Solution:** It records resolved package versions so the project can restore a consistent dependency tree instead of unexpectedly resolving different versions later.

## 12. Solved coding challenge: prepare the project skeleton

### Challenge

Create a minimal project structure for a one-page Bootstrap practice site. Include one HTML file, one custom stylesheet, and one custom JavaScript file. Install Bootstrap as a dependency and explain which files belong in version control.

### Solution

Create the folders and files:

```text
bootstrap-practice/
  index.html
  css/styles.css
  js/app.js
```

Initialize the package and install a compatible release:

```sh
npm init -y
npm install bootstrap@5
```

The package manager creates `package.json`, a lock file, and `node_modules`. Keep `index.html`, `css/styles.css`, `js/app.js`, `package.json`, and the lock file in version control. Normally exclude `node_modules`, because it can be recreated by installing the recorded dependencies.

### Example starter HTML

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Bootstrap Practice</title>
    <link rel="stylesheet" href="css/styles.css">
  </head>
  <body>
    <main class="container py-4">
      <h1>Bootstrap Practice</h1>
      <p>Project setup is ready.</p>
    </main>
    <script src="js/app.js"></script>
  </body>
</html>
```

This starter includes your stylesheet and script, but Bootstrap itself still needs to be wired into the page by the chosen local or hosted loading method. That separation is intentional: package installation and page loading are two different steps.

## Chapter checkpoint

You are ready for Chapter 004 if you can create a project folder, explain what `package.json` and the lock file do, and tell the difference between installing Bootstrap and loading it into a page.

## Quick recap

- Keep each practice project in its own folder and open that folder in the editor.
- Use a browser to inspect the rendered page and a terminal to run project commands.
- A package manager records dependencies; it does not automatically place them on a page.
- Keep custom CSS and JavaScript outside installed dependency folders.
- Use a local server when browser modules or local requests require an HTTP origin.
- Choose compatible versions and keep the manifest and lock file together.

## References

- [Bootstrap download and install](https://getbootstrap.com/docs/5.3/getting-started/download/)
