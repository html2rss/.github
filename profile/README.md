<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://html2rss.github.io/brand/wordmark-on-dark.svg">
  <img alt="html2rss" src="https://html2rss.github.io/brand/wordmark-on-light.svg" height="48">
</picture>

Most websites have abandoned RSS feeds, leaving users without control over their content consumption.
We're building the infrastructure to bring RSS back.

## Start here

Run [html2rss-web](https://github.com/html2rss/html2rss-web): paste a page URL, get a feed.

- No selectors to write.
- Reads pages in 29 languages and in legacy encodings such as Shift_JIS, GBK, Big5 and Windows-125x.
- Turns podcast and media pages into feeds with audio and video enclosures.
- Switches to a real browser when a page blocks plain requests or comes back empty.
- Serves RSS or JSON Feed from your own instance.

If auto-source misses a page, Customize fixes it; YAML configs are the escape hatch. [See what html2rss handles](https://html2rss.github.io/#what-it-handles)

## Repositories

- [html2rss-web](https://github.com/html2rss/html2rss-web) - Ruby/Roda web app and Preact frontend for creating feeds and serving the Feed Directory.
- [html2rss](https://github.com/html2rss/html2rss) - Ruby gem that generates RSS 2.0 feeds from HTML or JSON pages using CSS selectors or auto-detection.
- [html2rss-configs](https://github.com/html2rss/html2rss-configs) - Curated feed configs, packaged as the `html2rss-configs` gem and listed in the Feed Directory.
- [html2rss.github.io](https://github.com/html2rss/html2rss.github.io) - Documentation site and feed directory presentation.
- [botasaurus-scrape-api](https://github.com/html2rss/botasaurus-scrape-api) - Dockerized API that fetches JavaScript-rendered pages with Botasaurus.
- [workspace](https://github.com/html2rss/workspace) - Clone once and run `make bootstrap` to check out every repository above side by side.

## Links

[Docs](https://html2rss.github.io/) · [Discussions](https://github.com/orgs/html2rss/discussions) · [Kanban board](https://github.com/orgs/html2rss/projects/3/views/1) · [Sponsor](https://github.com/sponsors/gildesmarais)
