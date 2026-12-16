# Aguia

A lightweight, mobile-first responsive CSS grid & utility library.

Aguia gives you a twelve-column grid and a small set of responsive utility classes, and nothing else: no
component styles, so there are no defaults to fight and you keep full control of your design.
Organise your own CSS however you like, for example with the ABEM methodology.

**Docs and live demos:** [aguia-design.netlify.app](https://aguia-design.netlify.app/)

- About 12 KB gzipped (105 KB minified), every breakpoint included
- No JavaScript, no dependencies, no build step required
- Column widths exposed as CSS custom properties

## Install

```bash
npm i @devler/aguia-css    # compiled CSS
npm i @devler/aguia-scss   # SCSS sources, to customise
```

```css
@import "@devler/aguia-css/aguia.min.css";
```

Or use the CDN:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@devler/aguia-css@1.5.0/aguia.min.css">
```

## Usage

```html
<main class="-container">
  <div class="-display-row -gap -wrap">
    <article class="-col-12 -md-col-6 -lg-col-4">…</article>
    <article class="-col-12 -md-col-6 -lg-col-4">…</article>
    <article class="-col-12 -lg-col-4">…</article>
  </div>
</main>
```

## Breakpoints

Mobile-first: a prefixed class applies from its minimum width upwards.

| Screen         | Prefix   | Range           |
|----------------|----------|-----------------|
| Small mobile   | –        | 0 – 374px       |
| Mobile         | `-xsm-`  | 375px – 479px   |
| Phablet        | `-sm-`   | 480px – 639px   |
| Tablet         | `-md-`   | 640px – 1022px  |
| Small desktop  | `-ip-`   | 1023px – 1365px |
| Desktop HD     | `-lg-`   | 1366px – 1919px |
| Full HD and up | `-xl-`   | 1920px and wider |

## Customising with SCSS

```scss
$layout-grid-gutter: 1rem;    // default .75rem
$layout-grid-count: 12;
$layout-grid-max-width: lg;   // breakpoint name used as the container max width
$layout-grid-margin: 3%;

@import "@devler/aguia-scss/scss/main";
```

## Changelog

| Version | Date       | Notes                                          |
|---------|------------|------------------------------------------------|
| 1.5.0   | 2020-08-25 | Column widths exposed as CSS custom properties |
| 1.4.0   | 2020-08-11 | New `-gap` modifier for gutters between columns |
| 1.3.x   | 2020-07-07 | Container size fix and minified build          |
| 1.3.0   | 2020-07-01 | Overridable SCSS variables                     |
| 1.0.0   | 2020-07-01 | First public release                           |

## License

[MIT](LICENSE)
