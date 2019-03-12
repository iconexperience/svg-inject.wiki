IDs in SVGs need special consideration if SVGs are inlined, because inline SVGs and all their elements are part of the DOM. If elements in two inlined SVGs use the same ID or if an SVG with the same ID is inlined multiple times, there will be multiple elements with the same ID in the DOM.

This is a problem for the following reasons:
- It is a violation of the HTML specification, which states that an ID *"must be unique amongst all the IDs in the element’s home subtree"* ( https://www.w3.org/TR/html51/dom.html#the-id-attribute ).
- Rendering problems can occur. If two elements have the same ID, the first element in the DOM tree is used when the ID is referenced (https://dom.spec.whatwg.org/#interface-nonelementparentnode). As an example let's assume there is an inline SVG which contains a filter element with a certain ID. A second inline SVG contains another filter element with the same ID. If an element in the second SVG references the second filter, the first filter will actually be applied instead, because it is the first in the DOM tree with the referenced ID.

To avoid issues with duplicate IDs when inlining SVGs, IDs can be made unique for the whole DOM during the injection process. This can be done by adding a suffix string to each ID in the SVG. The same suffix can be used for each ID within one injected SVG if we assume that before injection each ID was unique within the SVG (which should be the case for a valid SVG).

When changing an ID, it is important that all references are updated to reference the new ID, otherwise they will point into the void. References can occur in different forms, like `fill="url(#gradient1)"` or `href="#symbol1"`. The can occur in SVG elements and CSS. Also, IDs can be referenced from Javascript and from outside the SVG. During injection all references from within the SVG must be changed to reference the new ids. Also, the suffix string used to make the IDs unique can be provided as an attribute, so it can be used to update references from outside the SVG. 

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
| `set`                 | Any valid href value                       | | yes |
| `use`                 | SVG- or HTML-namespaced elements           | | yes |

```
var HREF_REFERENCING_TYPES = ["a", "animate", "animateMotion", "animateTansform", "discard", "feImage", "filter", "image", "linearGradient", "pattern", "radialGradient", "script", "textPath", "set", "use", 
  // element types removed in SVG 2
  "altGlyph", "animateColor", "color-profile", "cursor", "tref"];
```

## `src`

SVG 1.1 mentions the CSS `@color-profile` rule to specify a color profile description. This can specify a `src` property, that could link to a color profile (https://www.w3.org/TR/SVG11/color.html#ColorProfileElement) . The property was probably never used to reference embedded color profile elements. Also the `color-profile` element was was removed in SVG 2, therefore we ignore the `src` property.



### Replacing IDs in SVG documents
```
Note: Unfinished!

collect all elements with an "id" attribute (idElements)
IF idElements is not empty THEN
  FOR EACH element IN idElements
    add ID to a set (idSet)
    IF type of element is property referenceable THEN
      add referenceable properties to a set (referencingPropertiesSet)
    ENDIF
  ENDFOR

  FOR EACH element IN all elements
    IF element has attributes THEN
    
      IF element has a `href` or `xlink:href` attribute THEN
        IF referenced ID is in idSet THEN
          add referencedID to a set (changedIdSet)
          add suffix to referenced ID
        ENDIF
      ENDIF
    
      FOR EACH property IN referencingPropertiesSet
        IF element's attribute value for property is url with ID THEN
          add ID in url to a set (changedIdSet)
          add suffix to ID in url
        ENDIF
      ENDFOR
    
    ENDIF
  ENDFOR

  FOR EACH element IN idElements
    IF ID in changedIdSet
    add suffix to element's ID
  ENDFOR
 
ENDIF

```

**ToDo:** We have to decide if all IDs should get the suffix or if only those IDs get the suffix that are referenced internally. In the first case the algorithm can be simplified.



### Replacing all IDs in XML String

IDs in an SVG XML string can occur in the following formats:
```
id="anyId"
href="#anyId" and  xlink:href="#anyId")
url(#anyId)
```
Pro:
- Simple implementation using regular expression 

Con:
 - Lack of fine grained control, for example when excluding certain IDs



### Matching IDs

The `id` attribute is specified in the SVG 2 standard in https://www.w3.org/TR/SVG/struct.html#IDAttribute

In standalone SVG documents, valid ID values are XML name tokens: https://www.w3.org/TR/xml/#NT-Name

However, the SVG spec says that "User agents should process ‘id’ values in SVG files irrespective of XML validity."
Browsers treat IDs differently, with Chrome and Firefox being most tolerant and WebKit being most strict on the validity of IDs. The following example works in Chrome, with the non-standard compliant ID ` #.. #a&#39;=@` (Note: `&#39;` and `%27` represent a single quote, `&#32;` and `%20` represent the space char).

```
<svg width="700" height="300">
  <defs>
    <linearGradient id=" #.. #a&#39;=@">
      <stop offset="0" stop-color="red"/>
      <stop offset="1" stop-color="blue"/>
    </linearGradient>
    <linearGradient id="id2" href="   #&#32;#..%20#a&#39;=@" />
    <linearGradient id="id3" href="#%20#..%20#a'=@   " />
  </defs>
  <circle cx="100" cy="150" r="50" fill="url(   #%20#..%20#a\'=@   )"/>  
  <circle cx="200" cy="150" r="50" fill="url( '  #%20#..%20#a%27=@  ' )"/>  
  <circle cx="300" cy="150" r="50" fill="url(#id2)"/>  
  <circle cx="400" cy="150" r="50" fill="url(#id3)"/>  
</svg>
```


### Regular Expressions

id attribute: `/.+/`

`url()` functional notation values: `/url\(\s*["']?\s*#(\S+)\s*["']?\s*\)/`



### Accessing Uniquified IDs
SVGInject adds the suffix "--inject-X" (where X is a running number) to IDs in order to make them unique. If the original ID was "myId", the uniquified IDs can be accessed as follows:

**CSS**

`#myId { ... }`  ->  `[id^="myId--inject-"] { ... }`

**Javascript**

`doc.getElementById("myId")` -> `doc.querySelector('[id="^myId--inject-"]');`

### Conversion from Uniquified ID to original ID

The original ID can be extracted from the uniquified ID with Javascript:

`var originalId = uniquifiedId.replace(/---inject-\d+/, '');`

