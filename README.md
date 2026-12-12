# Sunplus HD channel-file library

Channel files for Sunplus HD satellite receivers, published so they stay downloadable
independently of any other copy.

- `index.json` lists every file: name, path, family, bytes, sha256, edition date, type, url.
- Files are grouped by family: `daqi`, `vanilla`, `combo`, `qalb`, `hub`, `other`.
- `hub/` holds the daily generated editions; each file name carries its edition date.
- Downloads are anonymous: any `url` in `index.json` opens directly.

New files are added daily; existing ones are never rewritten.
