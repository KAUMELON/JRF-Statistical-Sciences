# JRF Entrance in Statistical Sciences

Quarto book for students preparing for the JRF examination in **Statistical Sciences for Agriculture**, prepared at the Department of Agricultural Statistics, College of Agriculture, Vellayani, Kerala Agricultural University.

**Online edition:** <https://kaumelon.github.io/JRF-Statistical-Sciences/>

## Contents

| Part | Status |
|:---|:---|
| Mathematics (Unit II): 11 chapters + mock test, 494 solved MCQs | available |
| Statistics | planned |
| Computer Applications | planned |
| Bioinformatics | planned |

Each chapter has theory with numbered equations, cross-referenced worked examples, JRF tips, a chapter summary, and practice MCQs in the *ISS Solved Papers* format: click **Solution** under any question to see the working and the correct answer.

## Building

```bash
quarto render        # writes the site to docs/
```

The site is served by GitHub Pages from the `docs/` folder of the `main` branch.

### Adding a new part

1. Add the chapter files (for example `stat-*.qmd`) to the repository root.
2. Add a new `- part:` block under `book: chapters:` in `_quarto.yml`.
3. For MCQs, follow the existing pattern: options `a.`–`d.`, then a collapsed `{.callout-note collapse="true" title="Solution"}` ending in a `::: {.answer}` badge, then `* * *`. Keep the `## Answer key` block at the end of the chapter in step with the solutions.

## Licence

© 2026 Statoberry LLP. Published by PAPAYA, the academic publishing division of Statoberry LLP. The online edition is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
