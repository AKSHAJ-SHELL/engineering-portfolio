# Engineering Portfolio: Akshaj Shandilya

Portfolio site for Principles of Engineering (POE). Plain HTML and CSS: no build step, no backend.

**Live site:** https://akshaj-shell.github.io/engineering-portfolio/
(Submit this homepage link, not a subpage.)

## Files

| File | Page | Rubric section |
| --- | --- | --- |
| `index.html` | Home / About Me | 1. Photo or avatar, intro, interests, strengths, link to case study |
| `resume.html` + `resume.pdf` | Resume | 2. Readable on the page + printable PDF |
| `projects.html` | Projects | 3. One card per POE project |
| `case-study.html` | Featured Case Study | Challenge, concepts, evidence, skills, impact |
| `goals.html` | Goals | 4. Fields, careers, paths, one thing to add by May |
| `styles.css` | Look of every page | One consistent look, one accent color |
| `favicon.svg`, `images/` | Tab icon, pictures | Favicon; images uploaded to the site |

## What you still need to fill in

Everything highlighted in yellow on the site is a placeholder. In the code, each one looks like
`<span class="todo">[...]</span>`. Replace the whole span with your real text. To find what's left:

```bash
grep -n 'class="todo"' *.html
```

- [ ] **Home** (`index.html`): finish the 2–3 sentence intro; 3 interests; 3 strengths. Optional: swap the "AS" avatar for a photo.
- [ ] **Resume** (`resume.html`): city/state, optional school email, summary, school and graduation year, the six POE skill lines, 2–3 projects, activities. No phone number or home address.
- [ ] **Resume PDF**: after editing the resume, re-create `resume.pdf` (see below). The current PDF is a placeholder copy.
- [ ] **Projects** (`projects.html`): one card for **every** POE project this semester. The capping press card is done; there are 2 blank cards (copy or delete to match). Each needs a title, one strong photo with a caption, 2–3 sentences, skills used, what you learned.
- [ ] **Featured Case Study** (`case-study.html`): the capping press is written up. Still missing: your gear ratio, what the 318 N value is, an Onshape CAD screenshot, a sketch/decision matrix/graph, and one sentence on how it shaped your career ideas. Check the project title and the table labels are right.
- [ ] **Goals** (`goals.html`): fields, careers, college or training paths, and one thing to add by May.
- [ ] Spell out POE, IED (Introduction to Engineering Design), and CAD (computer-aided design) the first time you use each on a page.
- [ ] Before submitting: peer test in an incognito window, make one change from the feedback, log it on the Portfolio v1 Worksheet.

### Adding a photo

1. Copy the image file into `images/` (use simple names like `truss-test.jpg`; no Google Drive links).
2. In the HTML, replace the whole `<div class="placeholder"> ... </div>` block with:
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
