# Claire Lai: academic website
Jekyll, Markdown, Liquid, SCSS. No build tools beyond Jekyll; works on GitHub Pages. Layout inspired by the editorial, research-first structure of luweiying.org; all code and copy here are original.

## Publish on GitHub Pages
1. Create a GitHub repository and push this folder to the `main` branch.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**. The workflow in `.github/workflows/pages.yml` builds and deploys on every push.
3. In `_config.yml` set `url` to `https://USERNAME.github.io` (or your domain). For a project site without a custom domain, also set `baseurl: "/repo-name"`.

## Run locally
`bundle install && bundle exec jekyll serve`, then open http://localhost:4000

## Edit content (all Markdown)
- `index.md`, `about.md`, `cv.md`, `contact.md`: page text
- `_themes/*.md`: the four research themes (`order` sets the sequence)
- `_works/*.md`: one file per project. Front matter holds context, abstract, question, method, findings, limitations, `references`, `chart`, `themes`. Add any extra Markdown below the front matter. Use `published: false` to hide a project, `featured: true` to show it on the home page.

## Files, figures, PDFs
- Portrait: add `assets/images/portrait.jpg`, then uncomment `portrait:` in `_config.yml`.
- CV PDF: add it to `assets/files/`, then uncomment `cv_pdf:` in `_config.yml`. Do not publish a resume that lists a phone number.
- Project PDF: add to `assets/files/` and uncomment `pdf:` in that project's front matter.
- Figures inside a project: `{% include figure.html src="/assets/images/fig1.png" alt="Describe the figure" caption="Figure 1. ..." %}`

## Custom domain
Rename `CNAME.example` to `CNAME` and put your domain in it. At your registrar add the DNS records listed in GitHub's custom-domain guide, set the domain in **Settings → Pages**, and enable **Enforce HTTPS**. Update `url` in `_config.yml`.

## Notes
The contact page uses a plain email link, so there is no backend. Both PS139 projects are marked published; set `published: false` on any you have not approved.
