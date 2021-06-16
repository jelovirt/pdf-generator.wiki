Examples of theme files.

## Configure header and footer

### Simplex

```yaml
page:
  size: A4
  top: 20mm
  outside: 20mm
  bottom: 20mm
  inside: 20mm
header:
  content: "{title}"
  border-after: solid 1pt black
  text-align: center
footer:
  content: "{folio-with-total}"
  border-before: solid 1pt black
  text-align: center
```

### Duplex

```yaml
page:
  size: A4
  top: 20mm
  outside: 20mm
  bottom: 20mm
  inside: 30mm
mirror_page_margins: true
header:
  border-after: solid 1pt black
  text-align: end
  odd:
    content: "{title}"
  even:
    content: "{chapter}"
footer:
  border-before: solid 1pt black
  text-align: center
  odd:
    content: "{folio-with-total}"
  even:
    content: "{folio-with-total}"
```