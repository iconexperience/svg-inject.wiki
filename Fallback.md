## Fallback solutions for older Browsers

Here fallback solutions for old browsers are described.

### Fallback for no SVG and no Javascript support

This will display an image on every browser, but it has the disadvantage that on Internet Explorer 9-11 the PNG will be loaded in addition to the SVG.

```
<html>
<head>
  <script src="svg-inject.min.js"></script>
  <script>
    // Wrapper for SVGInject that does a little preprocessing
    SVGInject2 = function(img, options) {
      if (typeof SVGRect != 'undefined') { // check if SVG is supported
        // replace src with srcset if srcset is provided
        var srcset = img.srcset;
        if (srcset) {          
          img.src = srcset;
        }
        SVGInject(img, options);
      }
    }
  </script>
</head>
<body>
  <img src="image.png" srcset="image.svg" width="128" height="128" onload="SVGInject2(this)" />
</body>
</html>
```