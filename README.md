# Christoph Clement

Personal website, built with [Jekyll](https://jekyllrb.com/).

Visit: [https://chris-clem.github.io](https://chris-clem.github.io)

## Local development

Requires Ruby 3.3, Bundler 2.6.9 and Node.js/npm.

```bash
gem install bundler -v 2.6.9
bundle _2.6.9_ config set --local path vendor/bundle
bundle _2.6.9_ install
npm ci
bundle _2.6.9_ exec jekyll serve --host 127.0.0.1 --port 4000
```

On Apple Silicon Macs with Homebrew Ruby, prepend `/opt/homebrew/opt/ruby@3.3/bin`
to `PATH` before running the Ruby commands. Open <http://localhost:4000>.

Check formatting with `npx prettier . --check`.

## Content

- `_pages/about.md`: introduction and personal motivation.
- `_data/profile.yml`: experience and education, shared by the homepage and CV.
- `_data/socials.yml`: contact details and profile links.
- `_posts/`: technical notes.
- `assets/css/site.css`: all styles; `syntax.css` colors code in notes.
- `assets/img/christoph-clement.png`: portrait, also used for link previews.
  After replacing it, regenerate the sizes the homepage serves:

  ```bash
  for w in 480 800; do
    magick assets/img/christoph-clement.png -resize ${w}x -quality 85 assets/img/christoph-clement-$w.webp
  done
  ```

Publications link directly to Google Scholar. `/about/` redirects to the homepage,
and `/publications/` redirects to the Scholar profile.

Pushes to `main` build the site, check its internal links and publish it to GitHub
Pages. Pull requests run the same build and checks without publishing.

## License

The site started from [al-folio](https://github.com/alshedivat/al-folio), whose MIT
license is in `LICENSE`.
