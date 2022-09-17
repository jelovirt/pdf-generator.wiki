# Configure header and footer

Examples of theme files.

## Page size

```yaml
page:
  size: A4
  top: 20mm
  outside: 20mm
  bottom: 20mm
  inside: 20mm

```

## Simple header and footer

```yaml
header:
  content: "{title}"
  start-indent: 10mm
  end-indent: 10mm
  border-bottom: solid 1pt black
  text-align: center
footer:
  content: "{folio-with-total}"
  start-indent: 10mm
  end-indent: 10mm
  border-top: solid 1pt black
  text-align: center
```

![](simplex.png)

## Header and footer size

```yaml
page:
  size: A4
  top: 30mm
  outside: 20mm
  bottom: 30mm
  inside: 20mm
header:
  extent: 20mm
  content: "{title}"
  display-align: after

footer:
  extent: 20mm
  content: "{folio-with-total}"
  display-align: before
```

## Duplex header and footer

```yaml
mirror_page_margins: true
header:
  start-indent: 10mm
  end-indent: 10mm
  padding-after: 6pt
  border-bottom: solid 1pt black
  odd:
    content: "{title}"
    text-align: end
  even:
    content: "{chapter}"
    text-align: start
footer:
  start-indent: 10mm
  end-indent: 10mm
  padding-after: 6pt
  border-bottom: solid 1pt black
  odd:
    content: "{folio-with-total}"
    text-align: end
  even:
    content: "{folio-with-total}"
    text-align: start
```

![](duplex.verso.png) ![](duplex.recto.png)

## Header image

```yaml
header:
  content: "DITA-OT"
  start-indent: 25mm
  space-before: 10mm
  line-height: 10mm
  padding-left: 15mm
  text-align: start
  font-family: Helvetica
  dominant-baseline: middle
  background-image: dita-ot-logo.svg
  background-repeat: no-repeat
```

![](header-image.png)

