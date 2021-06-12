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