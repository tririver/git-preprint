# Helping Google Scholar find your preprint

Google Scholar can index preprints directly from the web. Follow the steps for the format you already share. If you only want to know whether a paper appears in search results, [check indexing](#check-indexing).

## A PDF on the web

[Google Scholar recommends](https://scholar.google.com/intl/en/scholar/inclusion.html) that individual authors link directly to the PDF from a personal or group publications page.

- Use a stable public URL ending in `.pdf` that opens the paper directly. On [GitHub Pages](structure.md#an-html-edition-on-github-pages), `docs/paper.pdf` can be served at `https://username.github.io/my-paper/paper.pdf`.
- Use searchable text. Put the title in large type at the top of the first page, the authors on the next line and a clearly labeled **References** section at the end.

## An HTML paper or abstract

Give each paper a stable URL. Put the title, authors, date and complete abstract at the top of the initial HTML, visible without JavaScript, sign-in or extra clicks. Keep the full HTML paper on one page. For an abstract page, link directly to the full text.

Add these [Highwire tags](https://scholar.google.com/intl/en/scholar/inclusion.html) inside `<head>`. Replace the example values with the paper’s details.

```html
<meta name="citation_title" content="Example paper title">
<meta name="citation_author" content="Alex Rivera">
<meta name="citation_author" content="Sam Lee">
<meta name="citation_publication_date" content="2025/03/14">
<meta name="citation_pdf_url" content="https://username.github.io/my-paper/paper.pdf">
```

- Use one `citation_author` per author in paper order, without affiliations. Generate tags and visible text from the same source and escape special characters in HTML attributes.
- Use the date readers would cite for this version (`YYYY/MM/DD` or the year). When sharing an older preprint, keep the original date. For a journal article, include the journal, volume, issue and page metadata where applicable.
- For HTML alone, omit `citation_pdf_url`. If you also offer a PDF, put it beside the HTML file, for example `docs/index.html` and `docs/paper.pdf`. Use the PDF’s absolute URL in the tag and link to the same file from the page.

## Format the references

Google Scholar [extracts references automatically](https://scholar.google.com/intl/en/scholar/inclusion.html). Put the bibliography at the end of the paper under a standalone **References** or **Bibliography** heading. Use a standard citation style and keep commentary in the main text.

- **PDF** — Number each entry with `[1]`, `[2]`, … or `1.`, `2.`, …
- **HTML** — Use an ordered list (`<ol>`) with one reference per `<li>`.

```html
<h2>References</h2>
<ol>
  <li>J. M. Maldacena, The Large N Limit of Superconformal Field Theories
    and Supergravity, <a href="https://arxiv.org/abs/hep-th/9711200">arXiv:hep-th/9711200</a> (1997).</li>
  <li>E. Witten, Anti De Sitter Space And Holography,
    <a href="https://arxiv.org/abs/hep-th/9802150">arXiv:hep-th/9802150</a> (1998).</li>
</ol>
```

If you use BibTeX, check that the bibliography appears in each rendered version of the paper.

## Check the files

1. Keep each HTML or PDF file intended for indexing within Scholar’s 5 MB limit. Load large media separately.
2. Link to the paper from your repository README and, where available, a publications page. Use ordinary HTML links that crawlers can follow.
3. Open the live links while signed out. Check for HTTP 200 responses, correct file types and crawler access. Verify the tags in the HTML source against the paper. Search for a sentence in the PDF to check text extraction.

## Check indexing

Search [Google Scholar](https://scholar.google.com/) for the full title in quotation marks. Check the main result and [All versions](https://scholar.google.com/intl/en/scholar/help.html) for the exact URL. If only the arXiv copy appears, report that the GitHub copy was not found. New papers can take several weeks to appear.

If the same paper appears twice in your author profile, select both entries and choose [Merge](https://scholar.google.com/intl/en/scholar/citations.html). This combines citation counts in your profile and counts each citing paper once.
