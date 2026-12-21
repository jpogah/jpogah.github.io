# Johnpaul Unazi Ogah

Academic website for Johnpaul Unazi Ogah: AI safety and security research.

<https://jpogah.github.io/>

Plain static HTML and CSS, served by GitHub Pages from `master`. No build step.

- `index.html`: home page (bio, research interests, publications)
- `papers/<slug>/index.html`: one page per paper (abstract, citation, Google Scholar meta tags)
- `papers/*.pdf`: downloadable paper PDFs
- `daily-nigeria-news/contact/`: app support page (linked from the footer)

To add a paper, copy `papers/jpeg-prompt-backdoors/`, put the PDF in `papers/`, and add an `<article class="pub">` entry to the Publications section of `index.html`.
