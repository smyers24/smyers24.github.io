# Resume

`resume.pdf` is the copy published at scottmyers.dev/resume/. It is the general resume with **no email, phone or location**:
the header shows only the website and GitHub.

Build with XeLaTeX (MiKTeX on Windows):

```powershell
xelatex -interaction=nonstopmode resume.tex
```

`awesome-cv.cls`, `fontawesome.sty` and `fonts/` are the Awesome CV template. `backup/` holds the 2019 version.
Before committing a new version, check the PDF has no personal details: `pdftotext resume.pdf - | head`.
