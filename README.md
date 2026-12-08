# PWGC — People Who Give Cars

A single-page site for a fictional car-donation nonprofit, built for a school project. Plain HTML, CSS, and JavaScript in one file — no build step.

**Live site:** https://prothe92.github.io/pwgc/

## Sections

- **Mission** — what the organization is for
- **The donation lifecycle** — submission, multi-point inspection, handing over the keys
- **Donate your car** — vehicle qualifications plus an intake form
- **Footer** — credits

The intake form is a mock: submitting it shows a confirmation alert and sends nothing anywhere.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Editing

Everything is in `index.html`. Styles live in the `<style>` block at the top, content below it. Colors are CSS variables at the top of the style block:

```css
--primary: #059669;
--secondary: #0284c7;
```

Change those two and the whole page follows.

## Credits

Created by Vincent Gross, Lucas Bailey, and Elijah McBride (2026).
