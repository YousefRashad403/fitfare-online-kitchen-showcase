# FitFare: online kitchen website

The website for FitFare, an online kitchen in Port Said. Arabic-first and right-to-left, three pages: home, menu and contact.

**The code is private.** The kitchen's own site, not a public project, so the repository stays closed. If you would like to see it, ask me and I will give you access: [LinkedIn](https://www.linkedin.com/in/yousefrashad06/).

![Home page](fitfare-home.png)

## What it is

A marketing site for a food business: a hero carousel of dishes, an about block, the menu as product cards, customer testimonials, and a contact page with opening details and a form.

| Page | What it holds |
| --- | --- |
| `index.html` | Hero carousel, about, menu preview, testimonials |
| `product.html` | The full menu, as a grid of dishes |
| `contact.html` | Contact details and form |

![Menu page](fitfare-menu.png)

![Contact page](fitfare-contact.png)

## Stack

- **HTML5** and Bootstrap 5 markup, RTL variant
- **CSS**: a hand-written `style.css` on top of the compiled Bootstrap, with the SCSS sources kept so the theme can be rebuilt
- **JavaScript**: Bootstrap bundle plus four small libraries: Owl Carousel, WOW.js, Animate.css, Waypoints
- **Type**: Cairo for Arabic
- No framework, no build step, no backend

## Run it

Static files, so any web server works:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Notes

- The contact form is markup only. There is no handler behind it, so it needs wiring to a form service or a small backend before it sends anything.
- The menu is hard-coded in the markup, so adding a dish means editing the HTML.
- The screenshots above are the pages rendered locally in a headless browser.
