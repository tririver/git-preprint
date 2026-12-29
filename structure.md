# Recommended repository structure

We recommend a `README.md` alongside your paper (HTML or PDF) or your research working directory. If you offer both HTML and PDF, link to both. Other formats, such as a notebook with rendered output, are welcome too.

## README template

Copy this into your repository’s `README.md`. For a working directory, link to the key files. Replace the placeholders and remove unused fields and links. Keep the title, authors, reading links and abstract at the top. Add the Zenodo version DOI to the current README once you’ve verified the archive.

```markdown
# {{Paper title}}

{{Authors in manuscript order}}

[HTML]({{paper_url}}) · [PDF](paper.pdf) · [Code](code/) · [Slides](slides/) · [Talk]({{video_url}})

## Abstract

{{Author-written abstract}}

## Paper information

- **Subjects** {{Subject codes}}
- **First shared** {{Original date and link to the first public version}}
- **arXiv** [{{arXiv ID and version}}]({{version_url}}) · [DOI]({{arxiv_doi_url}})
- **GitHub Release** [{{tag}}]({{release_url}}) {{Corresponding manuscript version and changes}}
- **Zenodo version DOI** {{Verified DOI link for this release}}
- **Journal reference** {{Publication details and journal DOI link}}
- **Licenses** {{Terms for the manuscript, figures, code and data, including exceptions}}

## Reproducibility

{{Command to reproduce a result and link to instructions}}

## Citation

{{Suggested citation for this version}}
```

## Version numbering

Choose any consistent numbering scheme. If you also use arXiv, consider matching the major number to the manuscript version and using minor numbers for GitHub-specific updates.

| GitHub Release | arXiv manuscript | What changed |
| --- | --- | --- |
| `v2` | v2 | First GitHub release of the existing preprint |
| `v2.1` | v2 | Added interactive figures |
| `v2.2` | v2 | Added code and data |
| `v3` | v3 | Revised the manuscript |

If your numbering already differs, keep it. For example, write “GitHub `v1` is based on arXiv v2” and link to that specific arXiv version. If you start on GitHub, a simple sequence such as `v1`, `v2`, `v3` works too.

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
