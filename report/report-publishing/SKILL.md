---
name: report-publishing
description: Deliver technical reports as Markdown (.md), standalone LaTeX (.tex and optional PDF), or genuine Word (.docx) documents. Use for report templates, Pandoc conversion, bibliography handling, document builds, and export validation.
---

# Report publishing

## Choose the source and output

- Markdown only: write readable Markdown with verified author-date references.
- Markdown plus Word/LaTeX: prefer one Pandoc Markdown source and a verified
  BibTeX bibliography. Use `[@key]` citations and `$...$` / `$$...$$` mathematics.
- Native LaTeX: preserve an existing LaTeX template, or use the local starter.
  Use one bibliography system consistently.
- Word means a genuine Office Open XML `.docx` package, not renamed text, HTML,
  or RTF. Preserve its editable source. Do not promise legacy `.doc` support.

Starters:

- [Pandoc Markdown report](templates/report.md)
- [Native LaTeX report](templates/report.tex)
- [Empty bibliography](templates/references.bib)

These are structure templates, not completed reports or evidence. Replace their
bracketed placeholders; remove sections that do not serve the report. Do not
overwrite existing sources or outputs without approval.

## Preflight

Confirm output names, template, citation style, and length constraints. Detect
`pandoc` for conversion and `latexmk` plus a TeX distribution for PDF compilation.
Check versions and available formats. Markdown and native `.tex` source writing
do not require converters; a verified PDF does require a successful build.

Do not install global tools automatically. If a tool is missing, explain what
cannot be generated/verified, keep the source, and request approval if installation
is appropriate. Never report an export as generated when conversion did not run.

Commands below are PowerShell examples run from the report directory. Resolve
and enter the actual agreed directory first. They assume a populated
`report.md` and `references.bib`; all paths and assets must exist.

```powershell
Get-Command pandoc -ErrorAction Stop
pandoc --version
pandoc --list-output-formats
```

## Markdown

For ordinary Markdown, use normal links and a readable reference list.
For a cross-format master, use the starter's YAML metadata and Pandoc syntax.
Pandoc citation tokens are not resolved by a plain Markdown viewer. If standalone
readable Markdown is also requested, generate a separate resolved-citation copy
and keep the master separate:

```powershell
pandoc .\report.md --from=markdown --to=gfm --citeproc --bibliography=.\references.bib --fail-if-warnings --output=.\report-readable.md
if ($LASTEXITCODE -ne 0) { throw 'Readable Markdown export failed.' }
```

Check heading order, relative links, assets, equations in the intended viewer,
and reference readability. Do not assume GFM renders every math construct.

## Word (.docx)

```powershell
pandoc .\report.md --from=markdown --to=docx --standalone --citeproc --bibliography=.\references.bib --toc --number-sections --fail-if-warnings --output=.\report.docx
if ($LASTEXITCODE -ne 0) { throw 'Word export failed.' }
```

Omit `--toc` or `--number-sections` for a short memo. Use
`--reference-doc=.\reference.docx` only if an actual approved reference document
exists. Use `--csl=.\style.csl` only with an actual chosen CSL file; otherwise
Pandoc's default citation style applies. Reference DOCX styles control layout,
not the report's substantive content.

Use real heading styles, editable tables, and equations where supported.
Do not depend on raw LaTeX blocks, raw HTML, or external filters to survive Word
conversion; replace them with portable content or document the limitation.

After conversion, check that the output is a ZIP package with at least
`[Content_Types].xml`, `_rels/.rels`, and `word/document.xml`, and that its XML
parses. This structural check is not visual inspection.

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
$docxPath = (Resolve-Path .\report.docx -ErrorAction Stop).Path
$archive = [System.IO.Compression.ZipFile]::OpenRead($docxPath)
try {
    foreach ($name in @('[Content_Types].xml', '_rels/.rels', 'word/document.xml')) {
        $entry = $archive.GetEntry($name)
        if ($null -eq $entry) { throw "DOCX missing required part: $name" }
        $reader = [System.IO.StreamReader]::new($entry.Open())
        try { [xml]$xml = $reader.ReadToEnd() } finally { $reader.Dispose() }
    }
} finally { $archive.Dispose() }
```

For a content smoke check, round-trip the produced file:

```powershell
pandoc .\report.docx --from=docx --to=markdown --output=.\docx-check.md
if ($LASTEXITCODE -ne 0) { throw 'Word round-trip check failed.' }
```

Compare substantive headings, numbers, table entries, equations, citations, and
reference text against the master. Round-trip conversion is lossy and cannot
prove layout fidelity. Remove the named check file after comparison.

When a suitable viewer is available, open the document and check pagination,
heading styles, table widths, captions, equations, headers/footers, and TOC.
Update Word fields as needed. If no viewer is accessible, report visual
inspection as not performed; ask for desktop access only when necessary.

## LaTeX

Generate a standalone source from the Markdown master with resolved references:

```powershell
pandoc .\report.md --from=markdown --to=latex --standalone --citeproc --bibliography=.\references.bib --toc --number-sections --variable=documentclass:report --fail-if-warnings --output=.\report.tex
if ($LASTEXITCODE -ne 0) { throw 'LaTeX export failed.' }
```

This route renders references through citeproc; do not additionally enable
BibTeX or biblatex in that generated file. Use separate names if native LaTeX
already exists. Native [report.tex](templates/report.tex) instead uses natbib
and BibTeX after its bibliography lines are enabled and populated.

Build ASCII/pdflatex-compatible source with:

```powershell
Get-Command latexmk -ErrorAction Stop
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error .\report.tex
if ($LASTEXITCODE -ne 0) { throw 'LaTeX PDF build failed.' }
```

For Unicode or a specified font setup, choose and verify a compatible engine
such as LuaLaTeX; adapt the template rather than silently stripping characters.
Do not enable shell escape or execute untrusted document code.

Check logs for undefined references/citations, missing assets, and overfull
boxes. Inspect the actual PDF for clipping, legibility, equation layout,
captions, bibliography, and page limits. A successful TeX exit is necessary
but not sufficient for publication readiness.

## Delivery gate

Verify the requested files and relative dependencies exist at persistent paths.
Resolve all placeholder markers in final reports. Confirm citation keys and
values survive conversion; check actual page count when a page limit exists.
Keep source, bibliography, and necessary assets beside exports.

Report separately:

`Format | Output path | Generation status | Content checks | Visual checks | Blockers`

Missing tools or inaccessible viewers are explicit limitations, not success.
Only call a report ready after the substantive
[review gate](../report-review/SKILL.md) and required output checks pass.
