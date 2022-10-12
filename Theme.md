The `com.elovirta.pdf` plug-in for DITA-OT extends the built-in PDF2 plug-in by adding support for the `theme` property. The `theme` property takes a path to a theme file and changes the styling of the PDF2 output without needing to extend the transtype with XSLT.

## Theme file

A theme is either JSON or YAML file.

```yaml
page:
  size: A4
header:
  content: "{title}"
  border-after: solid 1pt black
footer:
  content: "{folio}"
  text-align: center
style:
  body:
    font-family: Times New Roman
  topic:
    font-family: Arial
    font-size: 26pt
    font-weight: bold
    color: gray
```

## Page

Page size and orientation can be set with `size` and `orientation` keys. Page margins are set with `top`, `outside`, `bottom`, and `inside` keys.

```yaml
page:
  size: A4
  orientation: portrait
  top: 20mm
  outside: 20mm
  bottom: 20mm
  inside: 30mm
mirror-page-margins: true
```

The `size` key supports the following values:

- `A3`
- `A4`
- `A5`
- `Executive`
- `JIS B5`
- `Tabloid`
- `Legal`
- `Letter`
- `PA4`

If a required page size is not supported, `height` and `width` keys can be used to define the page size.

Mirror pages are set with `mirror-page-margins` key; mirror margins defaults to `false`.

## Header and footer

The `content` key in `header` or `footer` can be fixed text or can reference fields using curly braces. Supported fields are:

- `title`: Map title
- `chapter`: Map chapter title
- `folio`: current page number
- `folio-with-total`: current page number with total number of pages
- `page-number`: current page number
- `page-count`: total number of pages
- `year`: current year

```yaml
header:
  content: "{title} — {chapter}"
  border-after: solid 1pt black
```

For separate header or footer definition for recto and verso pages, use `odd` and `even` keys.

```yaml
header:
  border-after: solid 1pt black
  odd:
    content: "{title}"
    text-align: end
  even:
    content: "{chapter}"
    text-align: start
```

## Styles

Keys under `style` fall into block and in-line categories. Each category takes XSL-FO key definitions and keys specific to that style.

While the style keys may look like CSS, the keys are XSL-FO properties and the underlying PDF2 plug-in does not use CSS compatibility properties.

- Instead of `padding-top`, use `padding-before`.
- Instead of `margin-left`, use `start-indent`. Note that these two keys do not have matching semantics, see [XSL 1.1][refine-margin-space-indent].

[refine-margin-space-indent]: https://www.w3.org/TR/xsl11/#refine-margin-space-indent

There is no default theme that defines base key values. Instead, a theme extends the PDF2 default styling. If you want to set sane defaults, use [`extends` key](#extending-themes) to set defaults.

Block keys:

- [`body`](#body)
- [`h1`](#h1)
- [`h2`](#h2)
- [`h3`](#h3)
- [`h4`](#h4)
- [`cover`](#cover)
- [`cover-title`](#cover-title)
- [`section`](#section)
- [`section-title`](#section-title)
- [`dl`](#dl)
- [`example`](#example)
- [`example-title`](#example-title)
- [`fig`](#fig)
- [`fig-caption`](#fig-caption)
- [`note`](#note)
- [`note-tip`](#note-tip)
- [`note-fastpath`](#note-fastpath)
- [`note-restriction`](#note-restriction)
- [`note-important`](#note-important)
- [`note-remember`](#note-remember)
- [`note-attention`](#note-attention)
- [`note-caution`](#note-caution)
- [`note-notice`](#note-notice)
- [`note-danger`](#note-danger)
- [`note-warning`](#note-warning)
- [`note-trouble`](#note-trouble)
- [`note-other`](#note-other)

- [`ol`](#ol)
- [`ul`](#ul)
- [`pre`](#pre)
- [`codeblock`](#codeblock)
- [`table`](#table)
- [`table-caption`](#table-caption)
- [`toc-1`](#toc_1)
- [`toc-2`](#toc_2)
- [`toc-3`](#toc_3)
- [`toc-4`](#toc_4)

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

Inline keys:

- [`link`](#link)
- [`tm`](#tm)

The styling properties that can be used are listed in [XSL fo:inline](https://www.w3.org/TR/xsl11/#fo_inline).

```yaml
style:
  body:
    font-family: serif
    font-size: 12pt
    space-after: 6pt
    space-before: 6pt
    start-indent: 25py
  topic:
    font-family: sans-serif
    font-size: 26pt
  link:
    color: blue
    text-decoration: underline
```

### `body`

Default body text, for example `<p>` elements.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `h1`

First level topic titles.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `title-numbering = boolean`

### `h2`

Second level topic titles.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `title-numbering = boolean`

### `h3`

Third level topic titles.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `title-numbering = boolean`

### `h4`

Fourth level topic titles.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `title-numbering = boolean`

### `cover`

Cover page.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `cover-title`

Cover page title.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `content = content-template`

### `section`

Section element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `section-title`

Section element title.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `dl`

Definition list element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `dl-type = 'table' | 'list' | 'html'` — style definition list as bulleted list or intended list

### `example`

Example element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `example-title`

Example element title.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `fig`

Figure element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `caption-number = 'chapter' | 'document'` — number figures with chapter prefix or use whole document numbering.
- `caption-position = 'before' | 'after'` — place figure caption before or after figure.

### `fig-caption`

Figure caption.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note`

Note element with `@type` `note` or without `@type`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-tip`

Note element with `@type` `tip`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-fastpath`

Note element with `@type` `fastpath`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-restriction`

Note element with `@type` `restriction`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-important`

Note element with `@type` `important`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-remember`

Note element with `@type` `remember`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-attention`

Note element with `@type` `attention`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-caution`

Note element with `@type` `caution`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-notice`

Note element with `@type` `notice`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-danger`

Note element with `@type` `danger`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-warning`

Note element with `@type` `warning`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-trouble`

Note element with `@type` `trouble`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note-other`

Note element with `@type` `other`.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `note`

Note element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `ol`

Ordered list.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `ul`

Unordered list.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `pre`

Preformatted element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `codeblock`

Code block element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `table`

Table element.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

- `caption-number = 'chapter' | 'document'` — number figures with chapter prefix or use whole document numbering.
- `caption-position = 'before' | 'after'` — place figure caption before or after figure.
- `table-continued = boolean` — output "table continued" when table breaks across pages.

### `table-caption`

Table caption.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `toc-1`

First level TOC entry.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `toc-2`

Second level TOC entry.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `toc-3`

Third level TOC entry.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `toc-4`

Fourth level TOC entry.

The styling properties that can be used are listed in [XSL fo:block](https://www.w3.org/TR/xsl11/#fo_block).

### `link`

Link elements.

The styling properties that can be used are listed in [XSL fo:inline](https://www.w3.org/TR/xsl11/#fo_inline).

- `link-url = 'true' | 'false'` — output URL for external links after explicitly defined link text.

### `tm`

Trademark element.

The styling properties that can be used are listed in [XSL fo:inline](https://www.w3.org/TR/xsl11/#fo_inline).

- `symbol-scope = 'always' | 'chapter' | 'never'` — output trademark symbol always, once per chapter, or never.

## Variables

Theme keys can use variables in key values. Variable references are text values that start with a dollar sign. Variable declarations are normal keys where the name of the key is concatenated value of flattened key names separated with a hyphen.

```yaml
brand:
  primary-color: orange
  font:
    header: Helvetica
style:
  topic:
    color: $brand-primary-color
    font-family: $brand-font-header
```

## Extending themes

A theme can extend another theme using `extends` key. The value of `extends` is a URL to the theme being extended.

`base.yaml`

```yaml
brand:
  primary-color: orange
page:
  size: A4
```

`product/theme.yaml`

```yaml
extends: ../base.yaml
page:
  size: Letter
style:
  topic:
    color: $brand-primary-color
```
