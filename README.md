# www.emanuelmoench.com

Personal website of Emanuel Mönch, built with [Jekyll](https://jekyllrb.com) and hosted for free on GitHub Pages.
Every change saved to the `main` branch goes live automatically within about a minute.

PDFs and replication code are stored in the site itself, in `files/papers/` and `files/code/`
(the CV is `files/CV_Emanuel_Moench.pdf`), so the PDF and Code buttons download the file directly.
Photos and media screenshots are in `assets/images/`.

---

## Everyday editing (in the browser, no software needed)

Open a file on github.com, click the **pencil icon** (✎), make the change, then click **Commit changes**.

| I want to… | Edit this file |
|---|---|
| Add or change a journal publication | `_data/journal_publications.yml` |
| Add or change a working paper | `_data/working_papers.yml` |
| Add a policy brief, column or blog post | `_data/other_publications.yml` |
| Add a media appearance | `_data/media.yml` |
| Add a news item (new paper, publication, LinkedIn post …): appears on the “News” page and, if among the latest 5, on the home page | `_data/news.yml` (instructions at the top of the file) |
| Change the advisory roles on “Advisory” | `_data/affiliations.yml` |
| Change the bio | `index.md` (English) and `german/uber-mich.md` (German) |
| Change address, e-mail, phone | `_config.yml` |
| Replace the CV | upload a new `files/CV_Emanuel_Moench.pdf` |
| Change the imprint / privacy text | `imprint.md`, `data-protection.md`, `german/impressum.md`, `german/datenschutz.md` |
| Change menu words or button labels | `_data/i18n.yml` |
| Forward an old or renamed address (e.g. after renaming a PDF) | `_data/redirects.yml` |

The publication and media lists are shared by the English and German pages, so you only edit them once.

### Adding a new paper

Copy an existing entry in the YAML file, paste it at the **top** (lists are shown in file order) and edit it:

```yaml
- title: My New Paper
  url: https://link-to-journal-or-ssrn
  with: Jane Doe and John Smith          # leave this line out for a solo paper
  details: CEPR Discussion Paper No. 12345, March 2027
  abstract: >-
    The abstract goes here. It can run over
    several lines as long as each line is indented.
  bibtex: |-
    @article{...}
  links:
    - { label: PDF, url: "/files/papers/MyNewPaper.pdf" }
    - { label: Code, url: "https://..." }
```

Rules of thumb for YAML:
- Keep the indentation (two spaces) exactly as in the other entries.
- If a title or detail contains a colon followed by a space (`Title: Subtitle`), wrap it in double quotes.
- In `details` you can use `*italic*`, `**bold**` and `[link text](https://...)`.

### Uploading a PDF

On github.com, open the folder `files/papers` (on the `main` branch), click **Add file → Upload files**,
drop the PDF and commit. Then put this in the paper's `links:` in the YAML file:

```yaml
  links:
    - { label: PDF, url: "/files/papers/MyNewPaper.pdf" }
```

Links that start with `/files/` download directly when clicked. To replace a PDF with a new version, upload a file
with exactly the same name; GitHub overwrites it and the link keeps working. Replication code goes in `files/code`
the same way. To update the CV, upload the new one as `files/CV_Emanuel_Moench.pdf`.

### Adding a media screenshot

Upload a JPG/PNG (about 800 px wide is plenty) to `assets/images/media/` on the `main` branch and put its file name in
the `image:` field of the media entry. Entries without an image simply show the text card.

### Changing a banner photo

Each page's banner is set by the `hero:` line at the top of the page file (e.g. `other-publications.html` and `german/weitere-publikationen.html`).
Upload the photo (about 2000 px wide) to `assets/images/photos/` and write its path:

```yaml
hero: /assets/images/photos/new-york-fed.jpg
hero_position: center 40%     # optional: which part of the photo stays visible (left/centre/right, top %)
```

A plain file name such as `hero: portrait-08.jpg` refers to the portraits in `assets/images/portraits/`.
Photos under a CC BY or CC BY-SA licence need a credit line in `imprint.md` and `german/impressum.md`.

### When a working paper is published

Cut its entry from `_data/working_papers.yml`, paste it at the top of `_data/journal_publications.yml`, and update `details`.

---

## One-time setup: switching the domain to GitHub Pages

*Done on 14 October 2026 – www.emanuelmoench.com is served from this repository. The steps are kept for reference. The previous DNS settings are saved in Dropbox (`CV/Website/Claude/Log files/ROLLBACK_DNS_old-website_2026-10-14.md`).*

1. **Publish the site from this repo.** GitHub → this repo → **Settings → Pages** → *Build and deployment*:
   Source **Deploy from a branch**, Branch **main**, folder **/ (root)** → Save.
   (This repo also has an old `gh-pages` branch; make sure **main** is selected.)
2. **Verify the domain** (protects it from takeover): GitHub → your profile picture → **Settings → Pages → Add a domain**,
   enter `emanuelmoench.com`. GitHub shows a TXT record; add it in Namecheap (step 4) and click **Verify**.
3. **Set the custom domain**: back in the repo's **Settings → Pages**, enter `www.emanuelmoench.com` under *Custom domain* → Save.
   (The `CNAME` file in this repo already contains it.)
4. **Namecheap DNS**: Namecheap → Domain List → **Manage** → **Advanced DNS**. Delete the existing A / CNAME records for
   `@` and `www` that point to the current web developer's hosting, then add:

   | Type | Host | Value |
   |---|---|---|
   | A Record | @ | 185.199.108.153 |
   | A Record | @ | 185.199.109.153 |
   | A Record | @ | 185.199.110.153 |
   | A Record | @ | 185.199.111.153 |
   | CNAME Record | www | emanuelmoench.github.io. |
   | TXT Record | (as shown by GitHub in step 2) | (as shown) |

   Leave any MX/e-mail records untouched. Changes usually take effect within an hour (up to 24 h).
5. **HTTPS**: once GitHub shows the DNS check as successful, tick **Enforce HTTPS** in **Settings → Pages**.
6. **Cancel the old hosting** only after the new site is live at www.emanuelmoench.com.

---

## Visitor statistics (Umami)

The site can show anonymous, cookie-free visitor statistics with Umami Cloud (free "Hobby" plan: 1 website, 100k events/month, 6 months history).

1. Create a free account at https://cloud.umami.is, then **Add website**: name "Emanuel Mönch", domain `www.emanuelmoench.com`.
2. Copy the **Website ID** shown under the website's tracking code.
3. Paste it into `_config.yml` → `analytics: umami_website_id: "…"` and commit.

That's all: the tracking script and the matching section in the privacy statement (EN + DE) switch on automatically. To switch statistics off, empty the quotes again. The dashboard is at https://cloud.umami.is.

## Previewing on your own computer (optional)

Not needed for normal edits. If you want to see changes before publishing:

```bash
brew install ruby        # macOS, once
bundle install           # in this folder, once
bundle exec jekyll serve # then open http://localhost:4000
```

## Structure

```
_config.yml          site settings, contact details
_data/               all lists (publications, media, roles) and translations
_layouts/, _includes/ page templates (normally no need to touch)
assets/css/style.css colours, fonts, layout
assets/images/       logo, portraits, partner logos, media screenshots
files/               PDFs (papers/), replication code (code/), CV
index.md …           English pages     german/ …  German pages
```
