# Media Phenomenon: Personal Websites

A single-page web publication on personal websites as a media phenomenon: how they evolved, why they matter in the job market, and how they compare with LinkedIn. The site is built on the BootstrapMade iPortfolio template so that it mirrors a real personal website.

Live site: https://new-media.vercel.app/

## Sections

- **Personal Websites**: overview, with an embedded Google Slides presentation
- **Evolution of Personal Websites**: from the early web and Slashdot era to today
- **Job Market**: economic context (2008 recession, COVID-19) and why standing out matters
- **Case Study**: personal websites vs. LinkedIn, with a written comparison, an embedded PDF (`LINKEDIN V WEB.pdf`), and a feature table
- Embedded examples of real personal websites
- **Testimonials**: quotes from career experts in a Swiper carousel
- **Bibliography** and **Contact**

`feedback.md` lists the revisions made to the project in response to feedback.

## Tech stack

- Static HTML and CSS (`index.html`, `assets/css/style.css`, `table1.css`)
- Bootstrap 5 and Bootstrap Icons / Boxicons
- JavaScript: `assets/js/main.js` plus vendor libraries (AOS, Swiper, GLightbox, Isotope, Typed.js, PureCounter, Waypoints)

## Running locally

There is no build step. Serve the repository root with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

The contact form posts to `forms/contact.php`, which needs the PHP Email Form library from the paid version of the template; it is not included, so the form does not send mail.

## Project structure

```
index.html            # the publication
assets/               # CSS, JS, images, and vendor libraries
forms/contact.php     # contact form handler (template stub)
*.png, g.gif          # figures used in the page
LINKEDIN V WEB.pdf    # case study comparison
feedback.md           # revision notes
```
