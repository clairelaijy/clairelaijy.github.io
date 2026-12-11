# My website

**[Open my website](https://clairelaijy.github.io/)**

This folder contains the text, pictures, PDFs, and code for my personal website. This README is a guide to editing it.

## How to change something

You can make small changes directly on GitHub. You do not need to install anything.

1. Open the file you want to change using the table below.
2. Click the pencil icon to edit it. If GitHub asks, sign in first.
3. Change the text.
4. Click **Commit changes**. A commit means saving a version of your changes.
5. Choose to save directly to the `main` branch, then confirm. The `main` branch is the version used for the live website.
6. Wait for GitHub to update the website. This usually takes a few minutes.

If you choose to create a new branch instead, your changes will need to be merged into `main` before they appear on the website.

## Which file should I edit?

| I want to change… | Open this file or folder |
| --- | --- |
| The short introduction on Home | [index.md](index.md) |
| My biography, education, skills, or languages | [about.md](about.md) |
| Research descriptions on Home and Research | [_themes](_themes) — open the file for that topic |
| A project's description or findings | [_works](_works) — open the file for that project |
| My email, LinkedIn, or name | [_config.yml](_config.yml) |
| The introduction on Contact | [contact.md](contact.md) |
| My CV PDF | [assets/Jiaying_Lai_CV.pdf](assets/Jiaying_Lai_CV.pdf) |
| The date shown on the CV page | `cv_updated` in [_config.yml](_config.yml) |
| My photo | [assets/images/portrait.jpg](assets/images/portrait.jpg) |
| The menu labels or their order | [_data/navigation.yml](_data/navigation.yml) |

Research descriptions are shared: editing a topic in `_themes` updates both Home and Research.

## How to edit the text

Files ending in `.md` are text files. They use a few simple marks:

```markdown
## A section heading

A normal paragraph.

- A bullet point
- Another bullet point

**Bold text**

[Text people click](https://example.com)
```

Some files start with settings between two lines of `---`:

```yaml
---
title: About
permalink: /about/
---
```

The page text goes below the second `---`. Keep `permalink` unchanged unless you want to change the page's web address.

## How to update a project

Open its file in [_works](_works). The settings at the top hold its details.

| Setting | What it means |
| --- | --- |
| `title` | Project title |
| `kind` | Type of work, such as Research Project |
| `completed` | Date displayed to visitors |
| `date` | Date used to sort projects; use `YYYY-MM-DD` |
| `abstract` | Short project summary |
| `question` | Research question |
| `method` | How the research was done |
| `findings` | Main results |
| `featured: true` | Also show this project on Home |
| `published: false` | Keep this project as a draft |
| `pdf` | Location of a downloadable PDF, if available |

To add a project, copy an existing project file and give the copy a new filename, such as `my-new-project.md`. Replace its details and remove fields you do not need. Keep `published: false` until it is ready; change it to `published: true` to publish it.

If a value contains a colon followed by a space, put the whole value in quotes:

```yaml
title: "My Project: A Short Description"
```

## How to replace my CV or photo

1. Open the relevant folder on GitHub: `assets` for the CV, or `assets/images` for the photo.
2. Choose **Add file → Upload files**.
3. Upload the new file with the exact same name:
   - CV: `Jiaying_Lai_CV.pdf`
   - Photo: `portrait.jpg`
4. Commit the change to `main`.

Using the same filename keeps the existing links working. After replacing the CV, update `cv_updated` in `_config.yml`, using a date such as `2026-12-11`.

## If my changes do not appear

- Check that you saved them to `main`.
- Open the repository's **Actions** tab. Wait for **pages build and deployment** to finish successfully.
- Refresh the website. On a Mac, press **Command + Shift + R**.
- If an Actions run has a red cross, open it to see the error. You can send me the error and ask me to fix it.

## Where the design code lives

You only need these folders when changing the site's appearance:

- `_layouts`: the overall structure of each type of page.
- `_includes`: shared pieces, such as the menu and project summaries.
- `_sass`: colors, fonts, spacing, and mobile layout.
- `assets/js/main.js`: how the mobile menu opens and closes.

For everyday text updates, use the files in the table above.
