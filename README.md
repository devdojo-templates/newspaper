# Newspaper

<img src="./thumbnail.png" style="width:100%; height:auto" />

The Newspaper template for DevDojo.

A monochrome broadsheet: centered serif masthead, a real front-page lead package, desk sections, a full-bleed photo feature, and eight reported stories.

Three pages: Home, All Stories and About.

It is written in the HTML syntax of
[DevDojo Framework](https://github.com/thedevdojo/framework).

## What is in it

```
public/              served as it is: images, js, favicon.svg, robots.txt
src/
  pages/             one file for each page
    articles/[articles.slug].html   one page for each entry of articles
  components/
    layouts/article.html           another page frame
    layouts/main.html              the page frame: head, nav, footer
    sections/                      the sections pages are made of
    footer.html, logo.html, nav.html  parts every page shares
  data/
    site.json                      the site's name, navigation and settings
    collections/*.json             articles, opinions, staff, ticker
  css/site.css       the theme: colours, type and motion
  css/theme.css      the colours and fonts the theme sets
template.json        how DevDojo lists the template
thumbnail.png        the picture DevDojo shows for it
```

A section is a file in `src/components/sections/`. It names what it takes in
`<Props />`, and the `.yml` beside it says how DevDojo's editor shows those
fields.

## Running it

With the `devdojo` command from DevDojo Framework:

```bash
devdojo serve
```

serves the site at `http://localhost:8000` and reloads the page as you edit.

```bash
devdojo lint .
```

checks every page and prints anything that does not compile.
