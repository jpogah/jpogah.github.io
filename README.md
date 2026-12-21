# Johnpaul Ogah

Academic website for Johnpaul Ogah: AI safety and security research.

<https://jpogah.github.io/>

Plain static HTML and CSS, served by GitHub Pages from `master`. No build step.

- `index.html`: home page (bio, research interests, publications)
- `papers/<slug>/index.html`: one page per paper (abstract, citation, Google Scholar meta tags)
- `papers/<slug>/*.pdf` holds each paper alongside its abstract. The original JPEG paper URL under `papers/` still works for existing links.
- `sitemap.xml` lists public pages and the preferred PDF URLs. `robots.txt` points crawlers to the sitemap.
- `daily-nigeria-news/contact/`: app support page (linked from the footer)

To add a paper, create `papers/<slug>/` and use `papers/jpeg-prompt-backdoors/index.html` as a template. Save the PDF in the same folder as the abstract and update the citation tags, including the absolute `citation_pdf_url`. Add the paper to the Publications section of the homepage and list its page and PDF in `sitemap.xml`.
