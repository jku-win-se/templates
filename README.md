# JKU WIN-SE LaTeX Templates

> [!IMPORTANT]
> **For bachelor's, master's and PhD theses, seminar papers and reports, use the official JKU template:**
> **<https://github.com/michaelroland/jku-templates-report-latex>**
>
> Documentation and the latest version are on its [releases page](https://github.com/michaelroland/jku-templates-report-latex/releases/latest). 

This repository now maintains only one template: the **PhD exposé** of the Institute of Business Informatics – Software Engineering (WIN-SE), Johannes Kepler University Linz.

| Folder | Status | Use it for |
|---|---|---|
| [`phd_expose/`](phd_expose) | **Maintained** | PhD exposé / research proposal |
| [`legacy/bac_master/`](legacy/bac_master) | Deprecated, no longer maintained | Kept for existing theses only |
| [`legacy/seminar/`](legacy/seminar) | Deprecated, no longer maintained | Kept for existing seminar papers only |

If you've already started a document with one of the legacy templates, you can finish it there. For anything new, use the official template.


## Using the PhD exposé template

Each file belongs either to the template or to you. Edit only yours; replace the template's on updates.

| Template – replace on update | Yours – never overwritten |
|---|---|
| `main.tex`, `expose.sty`, `coversheet.tex`, `figures/cover/` | `config.tex` (title, names, `.bib` files, own macros), `chapters.tex`, `abstract.tex`, `sections/`, `acronyms.tex`, `glossary.tex`, `references.bib` |

```
  jku-win-se/templates  ◄── pull request ──  your fork, one branch per fix   (contribute)
          │
          │  git subtree split --prefix=phd_expose -b expose-flat
          ▼
     expose-flat  ── template files only ──►  your exposé (Overleaf, main)   (update)
```

**Start:** upload the contents of `phd_expose/` as a new Overleaf project.

**Update:** upload the template files over yours. With Overleaf's Git integration (no branches or submodules there, so template files are copied, not merged):

```sh
# in a clone of this repo, after each template change
git subtree split --prefix=phd_expose -b expose-flat
# in the clone of your Overleaf project
git remote add template <path or URL of that clone>   # once
git fetch template expose-flat
git checkout template/expose-flat -- main.tex expose.sty coversheet.tex figures/cover
git commit -m "Update template" && git push
```

**Contribute:** change template files only in a fork of this repo, one branch per change, and open a pull request. Never contribute from your exposé: it holds your content.

## Credits

- WIN-SE templates: Michael Vierhauser, Institute of Business Informatics – Software Engineering (2019)
- JKU cover sheet: Andreas Neubauer (2016)
- Official JKU report and thesis template: [Michael Roland](https://github.com/michaelroland/jku-templates-report-latex)

Maintained by the [JKU WIN-SE group](https://github.com/jku-win-se). Issues and pull requests for the PhD exposé are welcome.
