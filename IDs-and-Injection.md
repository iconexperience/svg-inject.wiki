## IDs in SVG


According to the HTML 5.1 specification, an element's id must be *unique amongst all the IDs in the element’s home subtree* (https://www.w3.org/TR/html51/dom.html#the-id-attribute).

In SVG some style properties are referenced by ID. For example if a gradient is applied to an element, the element has the attribute `fill="url(#myGradient)"`, where `myGradient` is the ID of a gradient defined in the SVG's `<defs>` element.
