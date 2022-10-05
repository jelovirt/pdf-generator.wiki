The theme files can contain [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar) to make writing files easier. When theme files are read, they are "desugared" before passing the theme files to stylesheet generator.

## Content

The authoring format of `content` key is DSL that support field and variable references mixed with text.

```yaml
content: "{#copyright} {year} ACME Corporation"
```

desugars to

```yaml
content:
  - kind: variable
    value: copyright
  - kind: text
    value: " "
  - kind: field
    value: year
  - kind: text
    value: " ACME Corporation"
```

this could result in for example

> © 2022 ACME Corporation

## Page dimensions

When page dimensions are defined using `size` and `orientation` and keys, they are desugared to `width` and `height` keys using mapping table for known page sizes.

```yaml
page:
  size: A4
```

desugars to

```yaml
page:
  width: 210mm
  height: 297mm
```

## Header and footer

Style keys for `header` and `footer` are collected under `odd` and `even` keys.

```yaml
header:
  color: silver
  odd:
    font-weight: bold
```

desugars to

```yaml
header:
  odd:
    font-weight: bold
    color: silver
  even:
    color: silver
```

## Topic titles

Style keys `h1`, `h2`, `h3`, and `h4` are desugared to `topic`, `topic_topic`, `topic_topic_topic`, and `topic_topic_topic_topic`, respectively.

```yaml
style:
  h2:
    font-weight: bold
```

desugars to

```yaml
header:
  topic_topic:
    font-weight: bold
```
