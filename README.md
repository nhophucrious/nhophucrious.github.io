# nhophucrious.github.io

Personal portfolio for Toby Nguyen, built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Layout

- `portfolio-hugo/` - Hugo site (custom layouts, no theme). Site settings and social links live in `hugo.toml` under `[params]`.
- `resume/` - LaTeX resume source (`main.tex`). See `resume/README.md`.
- `.github/workflows/hugo.yaml` - builds the resume PDF, builds the site, deploys to Pages on every push to `main`.

## Local development

```bash
cd portfolio-hugo
hugo server -D      # dev server, includes drafts
hugo --minify       # production build into portfolio-hugo/public (gitignored)
```

The resume PDF is generated in CI, so the "Download resume" link 404s locally unless you build the PDF and copy it to `portfolio-hugo/static/docs/PhucNguyen-Mobile-developer-resume.pdf` (gitignored).

## Content

New posts and projects default to `draft = true`; remove it to publish.

```bash
hugo new blogs/my-post.md
hugo new projects/my-project.md
```

For posts with images, keep the Markdown and screenshots together in a page bundle:

```text
portfolio-hugo/content/blogs/dark-mode/
  index.md
  dark.png
  light.png
```

Reference a screenshot from that post with `![Description](dark.png)`.

For a draggable before/after comparison, use this shortcode in the Markdown:

```go-html-template
{{< image-compare before="light.png" after="dark.png" beforeLabel="Light" afterLabel="Dark" beforeAlt="Home page in light mode" afterAlt="Home page in dark mode" >}}
```

Capture both screenshots at the same window size and scroll position so they line up. The dark mode announcement already uses this shortcode: it shows `dark.png` on its own until you add `light.png` beside it. With both images present, readers can drag the divider or use the slider's arrow keys. Without JavaScript, both images appear stacked. An optional `caption="..."` adds a caption.
