# SCRS VIT Vellore Website

The website of the Soft Computing Research Society (SCRS) student chapter at VIT, Vellore. It is a single-page static site that introduces the society, what it does, and the people who run it.

## Sections

| Section | Content |
|---|---|
| About Us | What the society is |
| What We Do | The society's activities |
| Executive Board | Board members with photos |
| Gallery | Photos from events |
| Get In Touch | Contact details |

Sections animate into view as you scroll (AOS, "animate on scroll").

## Tech

- HTML5 and CSS3
- Bootstrap (bundled in `assets/bootstrap/`) for the grid, navbar and components
- Font Awesome icons (bundled in `assets/fonts/`)
- AOS for scroll animations

## Structure

The site lives in the `SCRS-website-main/` folder of this repository:

```
SCRS-website-main/
  index.html              the whole page
  sitemap.xml
  SECURITY.md
  assets/
    bootstrap/            Bootstrap CSS and JS
    css/style.css         custom styles
    fonts/                Font Awesome
    board_members/        board member photos
    ...                   gallery and other images
  .github/workflows/      CodeQL code-scanning workflow
```

## View it locally

```bash
git clone https://github.com/TanmayAgarwal123/SCRS-website-main.git
cd SCRS-website-main/SCRS-website-main
open index.html
```

No build step is needed. To host it, point any static host (for example GitHub Pages) at the inner `SCRS-website-main/` folder.

## Updating content

- **Board members:** add the photo to `assets/board_members/` and copy an existing member block in the Executive Board section of `index.html`.
- **Gallery:** add the image under `assets/` and add an entry in the Gallery section.
- **Contact details:** edit the "Get In Touch" section at the bottom of `index.html`.

## Credits

Built by the web development team of SCRS VIT Vellore.
