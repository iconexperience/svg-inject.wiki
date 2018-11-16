IDs in SVGs need special consideration if SVGs are inlined. Inline SVGs and all their elements are part of the DOM. If elements in two inlined SVGs use the same ID or if an SVG with the same ID is inlined multiple times, there will be multiple elements with the same ID in the DOM.

THis is a problem for the following reasons:
- It is a violation of the HTML specification, which states that an ID "must be unique amongst all the IDs in the element’s home subtree" ( https://www.w3.org/TR/html51/dom.html#the-id-attribute )
- Rendering problems can occur (ToDo: explain)


A `use`element can link to any SVG element like this:
```
<use xlink:href="#rect1"/>
```

