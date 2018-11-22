IDs in SVGs need special consideration if SVGs are inlined. Inline SVGs and all their elements are part of the DOM. If elements in two inlined SVGs use the same ID or if an SVG with the same ID is inlined multiple times, there will be multiple elements with the same ID in the DOM.

This is a problem for the following reasons:
- It is a violation of the HTML specification, which states that an ID "must be unique amongst all the IDs in the element’s home subtree" ( https://www.w3.org/TR/html51/dom.html#the-id-attribute )
- Rendering problems can occur (ToDo: explain)

### References in Properties

| property name    | referenceable elements   | comment |
|------------------|--------------------------|---------|
| `clip-path`      | `clipPath` elements      | |
| `color-profile`  | `color-profile` elements | removed in SVG 2 |
| `cursor`         | `cursor` elements        | removed in SVG 2 |
| `fill`           | [paint servers](https://www.w3.org/TR/SVG2/pservers.html) | |
| `filter`         | `filter` elements        | since SVG 2 a list of urls can be specified |
| `marker`         | `marker` elements        | |
| `marker-end`     | `marker` elements        | |
| `marker-mid`     | `marker` elements        | |
| `marker-start`   | `marker` elements        | |
| `mask`           | `mask` elements          | |
| `mask-image`     | `mask` elements          | added in SVG 2 (CSS Masking Module Level 1) |
| `shape-inside`   | [shape elements](https://www.w3.org/TR/2018/CR-SVG2-20180807/shapes.html#TermShapeElement)  | added in SVG 2 |
| `shape-subtract` | [shape elements](https://www.w3.org/TR/2018/CR-SVG2-20180807/shapes.html#TermShapeElement)  | added in SVG 2 |
| `stroke`         | [paint servers](https://www.w3.org/TR/SVG2/pservers.html) | |

```
var IRI_TAG_PROPERTIES_MAP = {
  circle: ['shape-inside', 'shape-subtract'],
  clipPath: ['clip-path'],
  ellipse: ['shape-inside', 'shape-subtract'],
  filter: ['filter'],
  line: ['shape-inside', 'shape-subtract'],
  linearGradient: ['fill', 'stroke'],
  marker: ['marker', 'marker-end', 'marker-mid', 'marker-start'],
  mask: ['mask', 'mask-image'],
  pattern: ['fill', 'stroke'],
  path: ['shape-inside', 'shape-subtract'],
  polygon: ['shape-inside', 'shape-subtract'],
  polyline: ['shape-inside', 'shape-subtract'],
  radialGradient: ['fill', 'stroke'],
  rect: ['shape-inside', 'shape-subtract'],
  // in SVG 2 deprecated/removed properties
  'color-profile': ['color-profile'],
  cursor: ['cursor']  
};
```

```
// optimized for minification
// - null value it indicates there is only one property, and its name is identical to the element type
// - using a temporary variable works around multiple instances of the same property array in the code
var NULL = null;
var tmpVal;
var IRI_TAG_PROPERTIES_MAP = {
  clipPath: ['clip-path'],
  filter: NULL,
  marker: ['marker', 'marker-end', 'marker-mid', 'marker-start'],
  mask: ['mask', 'mask-image'],
  // paint servers
  linearGradient: tmpVal = ['fill', 'stroke'],
  pattern: tmpVal,
  radialGradient: tmpVal,
  // shape elements
  circle: tmpVal = ['shape-inside', 'shape-subtract'],
  ellipse: tmpVal,
  line: tmpVal,
  path: tmpVal,
  polygon: tmpVal,
  polyline: tmpVal,
  rect: tmpVal, 
  // in SVG 2 removed elements and properties
  'color-profile': NULL,
  cursor: NULL   
};
```



### `href` and `xlink:href`

| element type          | target element types                  | comment          | relevant |
|-----------------------|---------------------------------------|------------------|----------|
| `a`                   | local or non-local resource                | | yes |
| `altGlyph`            | `altGlyphDef` or `glyph`                   | removed in SVG 2 | yes |
| `animate`             | animation target element                   | | yes |
| `animateColor`        | animation target element                   | deprecated in SVG 1.1, removed in SVG 2 | yes |
| `animateMotion`       | path or shape element                      | | yes |
| `animateTansform`     | animation target element                   | href seems to be removed in SVG 2 | yes |
| `color-profile`       | ICC profile resource                       | removed in SVG 2 | yes |
| `cursor`              | cursor resource                            | removed in SVG 2 | yes |
| `discard`             | animation target element                   | | yes |
| `feImage`             | image resource or an element               | | yes |
| `filter`              | `filter`                                   | | yes |
| `image`               | document that can be processed as an image | | ? |
| `linearGradient`      | `linearGradient` or `radialGradient`       | | yes |
| `pattern`             | `pattern`                                  | | yes |
| `radialGradient`      | `linearGradient` or `radialGradient`       | | yes |
| `script`              | external resource                          | | no |
| `textPath`            | paths and basic shapes                     | basic shapes added in SVG 2 | yes |
| `tref`                | any SVG element                            | removed in SVG 2 | yes |
| `set`                 | Any valid href value                       | href seems to be removed in SVG 2 | yes |
| `use`                 | SVG- or HTML-namespaced elements           | | yes |

```
var HREF_REFERENCING_TYPES = ["a", "animate", "animateMotion", "animateTansform", "discard", "feImage", "filter", "image", "linearGradient", "pattern", "radialGradient", "script", "textPath", "set", "use", 
  // element types removed in SVG 2
  "altGlyph", "animateColor", "color-profile", "cursor", "tref"];
```


Note: The `color-profile` element had a `src` property, that could link to a color profile (https://www.w3.org/TR/SVG11/color.html#ColorProfileElement) . The property was probably never used this way and was removed in SVG 2, therefore we will ignore it.


A `use`element can reference an SVG-namespaced element or an HTML-namespaced element like this:
```
<use xlink:href="#rect1"/>
```



### Replacing IDs in SVG documents
```
Note: Unfinished!

collect all elements with an "id" attribute (idElements)
IF idElements is not empty THEN
  FOR EACH element IN idElements
    add id to a set (idSet)
    IF type of element is property referenceable THEN
      add referenceable properties to a set (referencingPropertiesSet)
    ENDIF
  ENDFOR

  FOR EACH element IN all elements
    IF element has a `href` or `xlink:href` attribute THEN
      IF referenced id is in idSet THEN
        add suffix to referenced id
      ENDIF
    ENDIF
    
    IF element has attributes THEN
      FOR EACH property IN referencingPropertiesSet
        IF element's attribute value for property is url with id THEN
          add suffix to id in url
        ENDIF
      ENDFOR
    ENDIF
  ENDFOR
 
ENDIF

```



### Replacing all IDs in XML String

Ids in an SVG XML string can occur in the following formats:
```
id="anyId"
href="#anyId" and  xlink:href="#anyId")
url(#anyId)
```
Pro:
- Simple implementation using regular expression 

Con:
 - Lack of fine grained control, for example when excluding Ids



### Matching IDs

The id attribute is specified in the SVG 2 standard in https://www.w3.org/TR/SVG/struct.html#IDAttribute

In standalone SVG documents, valid id values are XML name tokens: https://www.w3.org/TR/xml/#NT-Name

However, the SVG spec says that "User agents should process ‘id’ values in SVG files irrespective of XML validity."
The only restrictions that browsers have to Ids seems to be that ids may not contain any whitespace. The following example with the non-standard compliant id `#..#a&#39;=@` actually works (`&#39;` represents a single quote, the example also works with `id="#..#a'=@"`).

```
<svg width="700" height="300">
  <defs>
    <linearGradient id=" #..#a&#39;=@">
      <stop offset="0" stop-color="red"/>
      <stop offset="1" stop-color="blue"/>
    </linearGradient>
    <linearGradient id="id2" href="   #&#32;#..#a&#39;=@" />
    <linearGradient id="id3" href="#%20#..#a'=@   " />
  </defs>
  <circle cx="100" cy="150" r="50" fill="url(   #%20#..#a\'=@)   "/>  
  <circle cx="200" cy="150" r="50" fill="url(   #%20#..#a%27=@)   "/>  
  <circle cx="300" cy="150" r="50" fill="url(#id2)"/>  
  <circle cx="400" cy="150" r="50" fill="url(#id3)"/>  
</svg>
```

Any leading or trailing whitespace in the id attribute value makes it impossible to reference the id. The following example with leading whitespace in the id does not work:

```
<svg width="600" height="300">
  <defs>
    <linearGradient id="  myId">
      <stop offset="0" stop-color="red"/>
      <stop offset="1" stop-color="blue"/>
    </linearGradient>
  </defs>
  <circle cx="150" cy="150" r="100" fill="url(#  myId)"/>  
  <circle cx="350" cy="150" r="100" fill="url(#myId)"/>  
</svg>
```

Therefore a simple regular expression that mimics the browsers' behavior for matching ids seems to be `/\S+`


The `id` and `href` attributes are html text, which can contain [numeric character references](https://en.wikipedia.org/wiki/Numeric_character_reference) and [character entity references](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references)

The `url` referencing attributes contain url encoded strings.


