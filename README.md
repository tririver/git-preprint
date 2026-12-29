# Git Preprint

We propose sharing preprints on GitHub, timestamping each version with immutable releases and Zenodo, and using GitHub Topics as searchable subject tags.

![A researcher shares an interactive preprint with a reader and an AI agent. The paper appears in a search for today’s hep-th papers.](assets/sharing-preprints.png)

## Why change how we share preprints?

1. **In the AI era, we can go beyond paper formats.**
   - Researchers who rely heavily on AI may wonder whether a small finding justifies the time it takes to write and format a full paper. They may still want to share preliminary results and explain what they haven’t had time to verify.
   - Researchers already share a great deal of work on GitHub, scattered across individual repositories. Beyond a few well-known projects, it’s hard to discover relevant research and even harder to follow new developments day by day.
   - On [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), readers can run code in notebooks, check proofs and calculations in Lean, vary simulation parameters and explore live plots and 3D models right in the paper. Authors can also embed animations, slides and recorded talks. An `AGENTS.md` file in the paper’s repository can help other researchers’ AI agents pick up where the authors left off.
2. **Authors should decide how and when to share their preprints.**
   - We find the focus on language tools in [arXiv’s AI policy](https://info.arxiv.org/help/moderation/index.html) too narrow. We are concerned that arXiv is putting a growing number of sound research papers on hold or rejecting them. As AI transforms how we do research, we should encourage new approaches and resist rules that stifle them.
   - We think [screening preprints before they appear on arXiv](https://info.arxiv.org/help/moderation/index.html) is outdated. Authors can share their work immediately, and readers can choose whose recommendations to follow.

We can share our research as a traditional preprint written for publication, as the working directory from an AI-assisted research project, or as an engaging, interactive web experience.

## How to share a preprint

With today’s internet infrastructure, we can easily do better if we agree on a few simple conventions.

1. **Share your preprint.** [Create a public GitHub repository](https://github.com/new) for each preprint. We recommend a [README](structure.md#readme-template) alongside your paper (HTML or PDF) or your research working directory. Other formats are welcome. Use **Add file → Upload files**, then click **Commit changes**.
2. **Add topics.** Shared topics make it easy to find your preprint by subject on GitHub. Click the gear next to **About**. Under **Topics**, enter `git-preprint` and your [subject topics](categories.csv), pressing Enter after each. We follow arXiv’s subject codes, such as `hep-th` and `gr-qc`. For codes with a dot, replace the dot with a hyphen and use lowercase, so `astro-ph.CO` becomes `astro-ph-co`. Click **Save changes**.
3. **Set up archiving before your first release.** GitHub locks the release files, and Zenodo independently records a timestamp for each deposit. In **Settings → Releases**, enable [release immutability](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/prevent-release-changes). Link your GitHub account to Zenodo and [switch on the repository](https://help.zenodo.org/docs/vcs/enable-repository/).
4. **Release and verify your preprint.** Under **Releases**, create a public release with a [version number](structure.md#version-numbering) (preferably using the arXiv version as the major version number if your preprint is also on arXiv). Archive each release on Zenodo, open the version DOI, check the archived files and link the DOI in your README.
5. **Using arXiv too?** Feel free to share your preprint on GitHub before or after it appears on arXiv, subject to your target journal’s policy.

If you work with an AI assistant, point the assistant to this page or turn [AGENTS.md](AGENTS.md) into a reusable agent skill.

## Find papers

Search GitHub for `topic:git-preprint topic:hep-th` or browse by subject.

[All preprints](https://github.com/search?q=topic%3Agit-preprint+is%3Apublic&type=repositories) · [hep-th](https://github.com/search?q=topic%3Agit-preprint+topic%3Ahep-th+is%3Apublic&type=repositories) · [gr-qc](https://github.com/search?q=topic%3Agit-preprint+topic%3Agr-qc+is%3Apublic&type=repositories) · [astro-ph.CO](https://github.com/search?q=topic%3Agit-preprint+topic%3Aastro-ph-co+is%3Apublic&type=repositories) · [hep-th ∩ gr-qc](https://github.com/search?q=topic%3Agit-preprint+topic%3Ahep-th+topic%3Agr-qc+is%3Apublic&type=repositories)

## FAQ

<!-- Keep “How to contribute?” last when adding questions. -->

1. **Should I follow these guidelines?**\
   Not necessarily. Use whichever guidelines work for you. Shared conventions make papers easier for everyone to find. If you use an AI assistant, specify any steps you want to change or skip.
2. **Which license should I use?**\
   Choose terms that fit your [target journal’s policy](preprint-licenses.md) and your funder’s requirements. CC BY 4.0 permits adaptations and commercial reuse with attribution. Before your first release, confirm which license Zenodo will apply.
3. **How do I search by author?**\
   On Zenodo, use [`creators.name:"Last, First"`](https://zenodo.org/search?q=creators.name%3A%22Last%2C%20First%22), replacing the placeholders with the author’s name. To distinguish namesakes, use [`creators.orcid`](https://help.zenodo.org/guides/search/) when available.
4. **How can my paper get indexed?**\
   **INSPIRE** [recommends posting preprints to arXiv](https://help.inspirehep.net/knowledge-base/adding-material-to-inspire/). Its daily imports cover categories including `hep-th`, `gr-qc` and `astro-ph.CO`. A GitHub release and Zenodo DOI alone do not trigger that import. **Google Scholar** can index a public PDF or HTML paper without arXiv. See our [optional guide to Google Scholar](google-scholar.md).
5. **Can citations to the arXiv and GitHub versions be combined?**\
   **Google Scholar** may group copies under [All versions](https://scholar.google.com/intl/en/scholar/help.html). If both appear separately in your profile, select them and click [Merge](https://scholar.google.com/intl/en/scholar/citations.html). Your profile counts each citing paper once. **INSPIRE** counts references linked to its records. If both copies have records, [report the duplicate](https://help.inspirehep.net/knowledge-base/corrections-2/) with both IDs. For a missing citation, [correct the reference](https://help.inspirehep.net/knowledge-base/correcting-references/) on the citing paper.
6. **What about sharing older papers?**\
   It's up to your choice. arXiv already does an excellent job of preserving older papers. Consider giving readers a modern HTML edition with recorded talks, slides and code. To make clear when the work first appeared, include the original date and link to the arXiv entry or publication record.
7. **How can I credit Git Preprint?**\
   No citation or other credit is needed to use the Git Preprint convention. We’d appreciate a star on GitHub to help more researchers discover the project.
8. **How to contribute?**
   - Tell your colleagues about Git Preprint.
   - Comment on our [Showcase](https://github.com/tririver/git-preprint/issues/1) to share papers featuring executable code and notebooks, machine-checkable proofs and calculations (e.g. in Lean), interactive simulations, real-time data visualizations, 3D models, animations, interactive figures, audio or videos. We especially welcome creative uses of the web that go beyond what a PDF can offer.
   - Submit a pull request to improve the website. Keep the core submission conventions unchanged so earlier papers remain easy to find without requiring authors to update their repositories. Any exception requires community consensus.
   - Work with [INSPIRE](https://inspirehep.net/) and [Google Scholar](https://scholar.google.com/) to improve indexing of preprints hosted on GitHub.
   - Work with publishers to replace arXiv-only policies with guidelines that also accept preprints shared on GitHub and other platforms. See our [guide to journal policies and preprint licenses](preprint-licenses.md).

## License

[MIT](LICENSE). Subject codes and names come from [arxiv-base](https://github.com/arXiv/arxiv-base/blob/56c3490e658d3aba5a146483089a6ce2f892e76f/arxiv/taxonomy/definitions.py) under its [MIT license](THIRD_PARTY_LICENSES/arxiv-base.txt).
