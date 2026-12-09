# fbabd.github.io

Personal academic website, built with Jekyll and hosted on GitHub Pages.
GitHub builds the site automatically on every push, so you only need the
steps below if you want to preview changes on your Mac first.

## Where things live

| What | Where |
|---|---|
| Name, bio links, CV link, job-market note, thumbnails on/off | `_config.yml` |
| One file per paper | `_publications/` |
| One file per news item | `_news/` |
| Software list on the homepage | `_data/software.yml` |
| Menu (About / Publications / ...) | `_data/navigation.yml` |
| Homepage text (bio, research themes, education) | `index.html` |
| Experience, teaching, service, skills | `experience.html` |
| Shared header, footer, `<head>` | `_layouts/default.html` |
| How one paper is displayed | `_includes/publication.html` |
| Styles | `css/style.css` |

## Add a publication

Create a file in `_publications/`, for example `_publications/2027-my-paper.md`:

```yaml
---
title: "My new paper title"
authors: "F. B. Ashraf, A. Coauthor, S. Lonardi"   # "F. B. Ashraf" is bolded automatically
venue: "Bioinformatics"
venue_note: ""            # optional, e.g. "Web Server Issue" or "FMs4Bio Workshop"
also: ""                  # optional, e.g. "ISMB 2027" for a second venue
year: 2027
date: 2027-03-15          # only used to order papers within a year
type: journal             # journal | conference | workshop | preprint | abstract
selected: true            # true = also shown on the homepage
url: "https://doi.org/..."
image: /images/pubs/my-paper.jpg   # optional teaser figure
links:
  - name: paper
    url: "https://doi.org/..."
  - name: code
    url: "https://github.com/fbabd/..."
bibtex: |                 # optional; paste from Google Scholar
  @article{ashraf2027,
    title={...},
    ...
  }
---
The abstract goes here, as plain text. It appears behind the "abstract" link.
```

When a preprint is published, edit its file (change `type`, `venue`, `links`)
instead of adding a new one.

## Add a news item

Create a file in `_news/`, for example `_news/2027-01-15-new-paper.md`:

```markdown
---
date: 2027-01-15
---
Our paper on X is accepted at [ISMB 2027](https://example.org)!
```

The homepage shows the latest 6 items (change `news_on_home` in `_config.yml`);
the News page shows all of them, grouped by year.

## Preview on your Mac

One-time setup (about 5 minutes). macOS ships an old system Ruby that you should
not use, so install a current one with Homebrew:

```bash
# 1. Install Homebrew if you don't have it: https://brew.sh
brew install ruby

# 2. Put Homebrew's Ruby first on your PATH (Apple Silicon path shown;
#    on Intel Macs use /usr/local/opt/ruby/bin instead).
echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
ruby -v        # should print 3.x or newer, not 2.6

# 3. In the website folder, install the gems into ./vendor (no sudo needed).
#    If you ran `bundle install` here before, delete the old lock file first.
cd path/to/fbabd.github.io
rm -f Gemfile.lock
bundle config set --local path vendor/bundle
bundle install

# 4. Check the versions: this must print "jekyll 3.10.0"
bundle exec jekyll -v
```

Every time you want to preview:

```bash
bundle exec jekyll serve --livereload
```

Then open <http://localhost:4000>. Pages reload as you save files.
Stop the server with `Ctrl+C`. Changes to `_config.yml` need a restart.

### Troubleshooting

* **`undefined method 'tainted?'`** or **jekyll 3.9.x** in the output: Bundler
  picked an old github-pages release. Make sure you are using this repo's
  `Gemfile` (it requires github-pages 232 or newer), then run
  `rm -f Gemfile.lock && bundle install` and check `bundle exec jekyll -v` again.
  Always start the server with `bundle exec`, not plain `jekyll serve`.
* **`bundle install` says it can't satisfy github-pages >= 232** on the newest
  Ruby: use Ruby 3.3 for this folder instead, then repeat step 3:

  ```bash
  brew install rbenv
  eval "$(rbenv init - zsh)"
  rbenv install 3.3.6
  rbenv local 3.3.6          # applies to this folder only
  ruby -v                    # 3.3.6
  ```

## Publish

Commit and push to the `main` branch. GitHub Pages rebuilds the site in a minute
or two (watch the "Actions" tab of the repository). Make sure the repository
does **not** contain a `.nojekyll` file, because that turns Jekyll off.
