DITA-OT plug-in `com.elovirta.pdf` extends the built-in PDF2 plug-in by adding support for `template` property. The `template` property takes a path to a template file and changes the styling of the PDF2 output without needing to extend the transtype with XSLT.

## Template file

The template is either JSON or YAML file.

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

Page size and orientation can be set with `size` and `orientation` properties. Page margins are set with `top`, `outside`, `bottom`, and `inside` properties.

```yaml
page:
  size: A4
  orientation: portrait
  top: 20mm
  outside: 20mm
  bottom: 20mm
  inside: 30mm
```

The `size` property supports the following values:

* `A3`
* `A4`
* `A5`
* `Executive`
* `JIS B5`
* `Tabloid`
* `Legal`
* `Letter`
* `PA4`

If a required page size is not supported, properties `height` and `width` can be used to define the page size.

## Header and footer

The `content` property in `header` or `footer` can be fixed text or can reference fields using curly braces. Supported fields are:

*   `title`: Map title
*   `chapter`: Map chapter title
*   `folio`: current page number
*   `folio-with-total`: current page number with total number of pages

```yaml
header:
  content: "{title} — {chapter}"
  border-after: solid 1pt black
```

For separate header or footer definition for recto and verso pages, `odd` and `even` properties can be used.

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

Properties under `style` fall into block and in-line categories. Each category takes XSL-FO property definitions and properties specific to that style.

While the style properties may look like CSS, the properties are XSL-FO and the underlying PDF2 plug-in does not use CSS compatibility properties.

* Instead of `padding-top`, use `padding-before`.
* Instead of `margin-left`, use `start-indent`. Note that these two properties do not have matching semantics, see [XSL 1.1][refine-margin-space-indent].

[refine-margin-space-indent]: https://www.w3.org/TR/xsl11/#refine-margin-space-indent

There is no default theme that defines base property values. Instead a template extends the PDF2 default styling. If you want to set sane defaults, use [`extends` property](#extending-templates) to set defaults.

Block properties:

* `body`
* `topic`
* `topic_topic`
* `topic_topic_topic`
* `topic_topic_topic_topic`
* `section`
* `dl`
* `example`
* `example_title`
* `fig`
* `note`
* `ol`
* `ul`
* `pre`
* `codeblock`
* `table`
* `toc_1`
* `toc_2`
* `toc_3`
* `toc_4`

Inline properties:

* `link`
* `tm`

```yaml
style:
  body:
    font-family: serif
    font-size: 12pt
    space-after: 6pt
    space-before: 6pt
    start-indent:
  topic:
    font-family: sans-serif
    font-size: 26pt
  link:
    color: blue
    text-decoration: underline
```

## Variables

Template properties can use variable in property values. Variable references are text values that start with a dollar sign. Variable declarations are normal properties where the name of the property is concatenated value of flattened property names separated with a hyphen.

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

## Extending templates

A template can extend another template using `extends` property. The value of `extends` is a URL to template being extended.

`base.yaml`
```yaml
brand:
  primary-color: orange
page:
  size: A4
```
`theme.yaml`
```yaml
extends: base.yaml
page:
  size: Letter
style:
  topic:
    color: $brand-primary-color
```