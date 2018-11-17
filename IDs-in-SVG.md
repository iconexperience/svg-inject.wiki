IDs in SVGs need special consideration if SVGs are inlined. Inline SVGs and all their elements are part of the DOM. If elements in two inlined SVGs use the same ID or if an SVG with the same ID is inlined multiple times, there will be multiple elements with the same ID in the DOM.

This is a problem for the following reasons:
- It is a violation of the HTML specification, which states that an ID "must be unique amongst all the IDs in the element’s home subtree" ( https://www.w3.org/TR/html51/dom.html#the-id-attribute )
- Rendering problems can occur (ToDo: explain)

### References in Properties

| property name    | referenceable elements   | comment |
|------------------|--------------------------|---|
| `clip-path`      | `clipPath` elements      | |
| `color-profile`  | `color-profile`elements  | |
| `cursor`         | unspecified "resources"  | removed in SVG 2 |
| `fill`           | paint servers            | |
| `filter`         | `filter` elements        | |
| `marker`         | `marker` elements        | |
| `marker-end`     | `marker` elements        | |
| `marker-mid`     | `marker` elements        | |
| `marker-start`   | `marker` elements        | |
| `mask`           | `mask` elements          | |
| `mask-image`     | `mask` elements          | added in SVG 2 (CSS Masking Module Level 1) |
| `shape-inside`   | path and shape elements  | added in SVG 2 |
| `shape-subtract` | path and shape elements  | added in SVG 2 |
| `stroke`         | paint servers            | |





### `href` and `xlink:href`

| element type          | target element types                  | comment          |
|-----------------------|---------------------------------------|------------------|
| `a`                   | | |
| `altGlyph`            | `altGlyphDef` or `glyph`              | removed in SVG 2 |
| `animate`             | | |
| `animateColor`        | | |
| `animateMotion`       | | |
| `animateTansform`     | | |
| `color-profile`       | ICC profile resource                  | |
| `cursor`              | cursor resource                       | removed in SVG 2 |
| `feImage`             | local or non-local resource           | |
| `filter`              | `filter`                              | |
| `image`               | local or non-local resource           | |
| `linearGradient`      | `linearGradient` or `radialGradient`  | |
| `pattern`             | `pattern`                             | |
| `radialGradient`      | `linearGradient` or `radialGradient`  | |
| `script`              | external resource                     | |
| `textPath`            | paths and basic shapes                | basic shapes added in SVG 2 |
| `tref`                | any SVG element                       | removed in SVG 2 |
| `set`                 | ?                                     | |
| `use`                 | SVG- or HTML-namespaced elements      | |


A `use`element can reference an SVG-namespaced element or an HTML-namespaced element like this:
```
<use xlink:href="#rect1"/>
```



### Algorithm

```
find all elements that have an "id" attribute (idElements)
iterate over all idElements
  add id to a set (idSet)

if any IDs were found
  iterate over all elements
    if element has a `href` or `xlink:href` attribute
      if referenced id is in idSet
        add suffix to referenced id
   
```
