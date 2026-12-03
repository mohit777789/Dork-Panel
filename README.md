# Dork-Panel
# Dork Panel: Web Panel for Advanced Google Dorking

A single-page web tool that builds Google search queries (dorks) from simple form fields, so you do not have to remember operator syntax. It also has a small library of templates that explain what each exposure pattern reveals and how to fix it.

Built for the TSN Security summer internship (Project 6, category: OSINT / search-based reconnaissance).

> **For educational use and authorised checks only.** Use it on domains you own or have written permission to assess.

---

## What it does

- Builds a correctly quoted and grouped Google query from 10 input fields
- Shows the finished query live, so you can review it before using it
- Gives a short hint under every field explaining what the operator does
- Has 9 ready-made templates in 6 categories, each with a **What it reveals** and a **How to fix it** note
- Lets you **copy** the query or **open it in Google** (the Open button stays locked until you confirm authorisation)
- Saves your last 30 queries in your own browser
- Works on phone and desktop, in light and dark mode

## Supported operators

| Field | Operator |
|---|---|
| Domain | `site:` |
| File types | `filetype:` |
| Title contains | `intitle:` |
| URL contains | `inurl:` |
| Page text contains | `intext:` |
| Exact phrase | `"phrase"` |
| Extra keywords | plain words |
| Exclude terms | `-term` |
| After date | `after:` |
| Before date | `before:` |

Several values in one field are joined as `(a OR b)` automatically.

## Template library

| Category | Templates |
|---|---|
| Exposed documents | Internal-looking documents; Spreadsheets and data exports |
| Login panels | Admin and login pages; Login page titles |
| Exposed directories | Open directory listings |
| Config files | Configuration and environment files; Log files |
| Backups | Backup and old copies |
| Error messages | Database and stack-trace errors |

## How to run (no installation)

1. Download `dork-panel.html`.
2. Put it in any folder.
3. Double-click the file. It opens in Chrome, Edge or Firefox.

That is all. No server, no internet and no libraries are needed (the page falls back to system fonts if it is offline). Opening Google needs an internet connection.

**Optional: run on a local server**

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/dork-panel.html`.

## How to use

1. Type your own domain in **Domain** (for example `example.com`).
2. Fill any other fields, or open the **Template library**, pick a tab and press **Load into builder**.
3. Read the generated query.
4. Tick the authorisation box, then press **Open in Google**, or press **Copy query**.
5. Copied or opened queries appear under **Saved queries**.

**Example**

| Input | Value |
|---|---|
| Domain | `example.com` |
| File types | `pdf, docx` |
| Page text contains | `confidential` |

Generated query:

```
site:example.com (filetype:pdf OR filetype:docx) intext:confidential
```

If Google shows no results, that only means nothing matching is indexed for that domain. Try a broader query first, such as only the domain.

## Technology

- HTML5, CSS3 and plain JavaScript (no frameworks, no libraries)
- Browser `localStorage` for query history
- Clipboard API with a fallback copy method

This is a **frontend-only** project. There is no backend, database or API, and nothing you type leaves your browser.

## Project structure

```
dork-panel.html    the whole application (HTML + CSS + JavaScript)
README.md          this file
```

## Testing

The page was tested with 44 automated test cases run in a real browser (Playwright with Chromium). They cover query building, button and authorisation rules, templates, history, safe handling of typed text, the Open in Google link, phone layout and dark mode. All 44 passed.

## Limitations

- It builds queries only; results open in Google, not inside the page
- The authorisation box is self-declared, so it cannot verify ownership
- It follows Google syntax only, and Google may change its operators
- History is kept per browser and is lost if browser data is cleared
- 9 templates cover only the common patterns

## Future scope

- Server version (Flask or Express) with the Google Custom Search API
- AI-assisted operator suggestions with educational explanations
- Proof of domain ownership before searching
- Export and import of history; templates loaded from a file
- Operator support for other search engines

## Responsible use

- Use only on domains you own or have written permission to assess
- Look at what a result is, but do not open, download or use data that belongs to someone else
- If you find a problem on a site that is not yours, report it privately to the owner
- Do not use the template list as a list of targets

## Author

**Mohit Verma**
BCA, JIMS Engineering Management Technical Campus, Greater Noida
Summer internship at TSN Security, 22 June 2026 to 31 July 2026
