# Engineering Portfolio: Akshaj Shandilya

Portfolio site for Principles of Engineering (POE). Plain HTML and CSS: no build step, no backend.

**Live site:** https://akshaj-shell.github.io/engineering-portfolio/
(Submit this homepage link, not a subpage.)

## Files

| File | Page | Rubric section |
| --- | --- | --- |
| `index.html` | Home / About Me | 1. Photo or avatar, intro, interests, strengths, link to case study |
| `resume.html` + `resume.pdf` | Resume | 2. Readable on the page + printable PDF |
| `projects.html` | Projects | 3. One card per POE project, plus independent projects |
| `case-study.html` | Featured Case Study | Challenge, concepts, evidence, skills, impact |
| `goals.html` | Goals | 4. Fields, careers, paths, one thing to add by May |
| `styles.css` | Look of every page | One consistent look, one accent color |
| `favicon.svg`, `images/` | Tab icon, pictures | Favicon; images uploaded to the site |

## What's left to do

All placeholder text is filled in. Still worth doing before you submit:

- [ ] **Winch Lab and Gear Train cards** (`projects.html`) use diagrams, not photos. Swap in real photos if you have them (change the `src`, alt text and caption).
- [ ] **Read every page once** and fix anything that isn't true for you.
- [ ] **Resume PDF**: if you edit `resume.html`, re-create `resume.pdf` (see below).
- [ ] **Peer test** in an incognito window, make one change from the feedback, and log it on the Portfolio v1 Worksheet.

If you add new text later, spell out abbreviations the first time (POE, CAD, and so on), caption every image, and keep phone numbers and addresses off the site.

### Adding a photo

1. Copy the image file into `images/` (use simple names like `truss-test.jpg`; no Google Drive links).
2. In the HTML, point the `<img>` at it and describe it:
   ```html
   <img src="images/truss-test.jpg" alt="What the photo shows">
   ```
3. Write a real caption in the `<figcaption>` right below it.

### Re-creating the resume PDF

Open `resume.html` in Chrome, then File > Print > Destination: **Save as PDF** > save as `resume.pdf` in this folder (replace the old one). The site hides the menu and buttons when printing. Or from the terminal:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer --print-to-pdf=resume.pdf "file://$PWD/resume.html"
```

## Preview on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish your changes

The site is hosted free on GitHub Pages from the `main` branch. After you edit anything:

```bash
git add -A
```

```bash
git commit -m "Update portfolio"
```

```bash
git push
```

The live site updates about a minute later. Check it in an incognito window and click every link.

## How it was first deployed (for reference)

```bash
git init -b main
git add -A
git commit -m "Portfolio v1"
gh repo create engineering-portfolio --public --source=. --push
gh api -X POST "repos/{owner}/{repo}/pages" -f "source[branch]=main" -f "source[path]=/"
```

Without the `gh` tool: create a public repository on github.com, push this folder to it, then go to
**Settings > Pages > Build and deployment > Deploy from a branch**, pick `main` and `/ (root)`, and save.
