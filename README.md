# Zahed Khan — Personal portfolio

A responsive single-page portfolio for a Data Analyst and Web Developer in Pune. It uses plain HTML, CSS, and JavaScript; open `index.html` in a browser or publish the folder on a static web host. No build step or JavaScript dependencies are needed.

## Personalize the portfolio

- Edit text, contact links, and page metadata directly in `index.html`.
- Update the skills list and the `cases` object near the bottom of `index.html` with confirmed skills and real project-specific problem statements, tools, methods, insights, and verified results.
- Replace the illustrative project art and analytics samples with portfolio work you can share publicly. Add your GitHub and live demo URLs to each relevant case study.
- Edit `resume.md`; the résumé button downloads this file. Export a PDF and change the hero link if you prefer a PDF résumé.
- Add any additional education, certifications, testimonials, or achievements when available.
- Adjust the color variables at the top of the `<style>` block. Cream `#fffdf2` and black are the default palette.

## Interactive features

- Light/dark theme saved in local storage.
- Responsive navigation, smooth scrolling, reduced-motion support, and reveal transitions.
- Scroll-aware navigation underline that follows the current section.
- Minimal animated dot-and-ring cursor on mouse/trackpad devices; native cursor remains on touch screens and when reduced motion is enabled.
- Filterable project cards and detailed case-study dialogs.
- Sample analytics chart with selectable time range. Its figures are illustrative, not personal performance claims.
- Portfolio assistant with local, rule-based responses; it does not send prompts to an AI service.
- Interactive terminal with `help`, `about`, `projects`, `skills`, `experience`, `education`, and `contact` commands.
- Privacy-friendly visit counts stored in the visitor's browser only. No third-party analytics script is included.
- Contact form validates fields and opens the visitor's email app with a prefilled message. To collect submissions directly, connect a server-side form endpoint with spam protection and rate limiting; never put private API keys in this static page.

## Before publishing

Confirm all résumé details, replace illustrative dashboard values and project art, and add project links and any verified outcomes. Serve over HTTPS. Connect an HTTPS form backend if you need server-side contact submissions.
