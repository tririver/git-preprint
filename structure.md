# Recommended repository structure

We recommend a `README.md` and the full paper in HTML or PDF. If you offer both, link to both. Other formats, such as a notebook with rendered output, are welcome too.

Put the title, authors, abstract and reading links at the top of the README.

## A PDF and a README

```text
README.md
paper.pdf
```

Link to the paper with `[Read the PDF](paper.pdf)`. Add the version DOI once the archive is available.

## An HTML edition on GitHub Pages

```text
README.md
docs/
  index.html       Full paper
  assets/          Images, styles and scripts, if needed
```

1. Put the HTML paper in `docs/index.html`. Use relative paths such as `assets/figure1.svg` so links work under the repository’s URL.
2. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/docs`, then click **Save**. See [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
3. Open **Visit site** and copy the live URL into the README, for example `[Read the HTML paper](https://username.github.io/my-paper/)`.

Include the HTML and its local assets in each tagged version so readers can open the archived edition after the live site changes.

## Starting from LaTeX

You can share the compiled PDF directly. For an HTML edition, try [LaTeXML](https://math.nist.gov/~BMiller/LaTeXML/ussage.html). This example starts at the repository root and converts `src/main.tex`.

```sh
mkdir -p docs
cd src
latexmlc main.tex --dest=../docs/index.html
```

Compare the result with the PDF, especially equations, figures, cross-references and citations. Keep any custom scripts or styles separate from the generated HTML so you can reuse them after each conversion.

## Optional materials

- `src/` for manuscript sources, figures and bibliography.
- `code/`, `data/` and `notebooks/` for reproducing results.
- `AGENTS.md` for instructions on how to reproduce a figure or extend the analysis.
- `slides/` for presentations. Link to recorded talks from the README.
