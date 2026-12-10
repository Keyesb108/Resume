# CV: how to update it

The CV page (`cv.html`) shows and links to two PDFs in this folder:

| File | What it is |
|---|---|
| `cv_fr.tex` | French CV source. **Edit this.** |
| `cv_en.tex` | English CV source. **Edit this.** |
| `CV_FR.pdf`, `CV_EN.pdf` | The PDFs the website shows. Built from the `.tex` files. |

## Easiest way (no software needed)

1. On GitHub, open `cv/cv_fr.tex` or `cv/cv_en.tex` and click the pencil icon.
2. Change the text, then click **Commit changes**.
3. Wait about a minute. A GitHub Action (`.github/workflows/build-cv.yml`) rebuilds the PDFs and the website picks them up.

You can follow the build under the **Actions** tab. If it shows a red cross, open it to see the LaTeX error.

## From your computer or Overleaf

- Edit `cv_fr.tex` / `cv_en.tex`, compile them yourself, and replace `CV_FR.pdf` / `CV_EN.pdf` (keep these exact names, since the website links to them).
- With a local TeX install: `cd cv && latexmk -pdf cv_fr.tex cv_en.tex`, then rename the outputs to `CV_FR.pdf` and `CV_EN.pdf`.
- Pushing changed `.tex` files also triggers the automatic rebuild, so the PDFs end up in sync either way.

## Tips

- Each `.tex` file is self-contained (its own fonts, colours and margins at the top), so changing the look of one does not change the other.
- Keep FR and EN in sync: a new job or project goes in both files.
- Each entry is a `\role{Organisation}{Dates}{Title}` block followed by an `itemize` list. Copy an existing block to add one.
- The `.tex` files must stay in the `cv/` folder (the workflow only runs for changes there).
