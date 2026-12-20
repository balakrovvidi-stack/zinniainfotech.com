# zinniainfotech.com

Static marketing site for Zinnia FZE (Dubai), hosted on GitHub Pages.

- `index.html` – single-page site (hero, services, why choose us, testimonial, contact)
- `why-choose-us/` – redirect kept for the old Wix URL `/why-choose-us`
- `thanks.html` – landing page after the contact form is submitted
- `404.html` – not-found page
- `CNAME` – custom domain for GitHub Pages

The contact form posts to [FormSubmit](https://formsubmit.co) and delivers to `info@zinniainfotech.com`.
The first submission after deployment triggers a one-time activation email to that inbox; click the link in it once.

Deploy: push to `main`. GitHub Pages serves the root of the branch.
