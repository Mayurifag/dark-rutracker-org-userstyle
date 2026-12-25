# Contributing

For a style issue, include the page URL and a screenshot of the problem.

Edit `dark-rutracker-org.user.css` directly. Use two spaces for indentation
and reuse the `--rt-*` colors. Keep the palette neutral and preserve the
contrast between seed and leech counts.

Preview the change in Stylus on `rutracker.org` and `rutracker.net`.
Check the forum index, a topic list and a torrent thread with an expanded
spoiler. Leave version bumps to the maintainer.

Run the CSS and Markdown checks with Node.js 26 before opening a pull request:

~~~sh
npm ci --ignore-scripts
npm test
~~~
