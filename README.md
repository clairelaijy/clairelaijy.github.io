# Claire (Jiaying Lai)'s Personal Website

👉 **[Click here to visit the site](https://clairelaijy.github.io/)**

## What is this

This is Claire's personal academic website. Here you can find:

- Who she is, and her educational and research background
- The research areas she is interested in
- The projects she has worked on
- Her CV (available as a downloadable PDF)
- How to contact her

If you are a professor, a researcher, or someone who would like to collaborate with her, the website is the quickest way to get to know her. **If you just want to browse the site, you don't need to read anything below.**

---

## For people who want to edit or reuse this site

### Want to change the text on the website? Edit these files

Each page of the website corresponds to a file in this repository:

| What you want to change | File |
| --- | --- |
| Home page, bio, education | `index.md`, `about.md` |
| Research interests | `research.md`, `_themes/` folder |
| Project list and each project's description | `works.md`, `_works/` folder |
| CV page and PDF download | `cv.md`, `assets/Jiaying_Lai_CV.pdf` |
| Contact details and basic site settings | `contact.md`, `_config.yml` |

`.md` files are plain text files written in Markdown. You can open and edit them with any basic text editor.

After editing, upload (push) your changes to GitHub. The website updates automatically, usually within a few minutes.

### Want to preview the site on your own computer first?

First install three free tools: Git, Ruby, and Bundler. Then run these commands one after another:

```bash
git clone https://github.com/clairelaijy/clairelaijy.github.io.git
cd clairelaijy.github.io
bundle install
bundle exec jekyll serve
```

Finally, open http://localhost:4000 in your browser to see the site. (This address only works on your own computer.)

### Glossary

- **Jekyll**: a tool that automatically turns Markdown text files into web pages
- **GitHub Pages**: GitHub's free website hosting service, where this site is hosted
- **Markdown**: a simple writing format, for example `#` marks a heading
