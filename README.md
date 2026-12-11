# Personal Portfolio Website

A responsive, single-page portfolio website built with plain HTML, CSS, and JavaScript. The site is in [`outputs/index.html`](outputs/index.html); its styles and scripts are included in that file, so there is no build step or package installation.

The page currently contains Mohamed Meharish's portfolio content. Replace the profile details, links, and portrait with your own before publishing it as your portfolio.

## Preview the website

Open `outputs/index.html` in a web browser. The page works without a build tool. Inter and Silkscreen fonts are loaded from Google Fonts when you are online; system fonts are used as a fallback.

## Customize it

Edit `outputs/index.html` and update:

- The page title, name, headline, introduction, about section, and footer.
- Work samples, project descriptions, tags, and every project link.
- Experience, skills, education, location, and any achievements or statistics.
- Contact details. Update the visible email and phone, the `mailto:` link, the copy button's `data-copy` values, and the LinkedIn and GitHub URLs.
- The copyright year and name in the footer.

The portrait is embedded directly in the HTML as a Base64 image. To use your own photo, add it at `outputs/assets/profile.jpg`, replace the portrait image's long `data:image/...` value with `assets/profile.jpg`, and change its `alt` text to describe your photo. You can use a different image format or path; make sure the `src` points to the correct file relative to `outputs/index.html`.

Search the page for the original owner's name, employer names, email address, phone number, social links, and other personal details so none are accidentally published in your copy.

## Publish with GitHub Pages

The current page is inside `outputs/`. For the simplest GitHub Pages setup, place it in the repository's publishing folder as `index.html`—for example, move it to the repository root. Commit and push that change, then open the repository's **Settings → Pages**, choose **Deploy from a branch**, select your branch (usually `main`) and the folder containing `index.html` (usually `/(root)`), and save. GitHub will show the published site address in the Pages settings when deployment is ready.

## Reuse

This repository does not currently include a license file. Add a `LICENSE` file if you intend to grant others permission to reuse the code. Replace the original profile content and portrait with material you have permission to publish.
