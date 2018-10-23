# Internet Explorer

SVG Inject works for Internet Explorer versions 9-10



### Internet Explorer 8 and older

Internet Explorer 8 and older versions do not support SVG, therefore SVG injection does not work.


### Internet Explorer 9

Internet Explorer 9 does not support SVG filters. As a result some SVGs may look different on Internet Explorer 9 than on other browsers.

### Responsive SVGs in Internet Explorer 11

To make SVGs responsive on our website with Internet Explorer 11 there is a trick introduced by Nicholas Gallagher, which uses an extra canvas element to make a SVG keeps the aspect ratio. The important part is that **the canvas must have the same aspect ratio as the SVG**.

With this trick applied, the structure of the inline SVGs may look like this:

```stylesheet
<div style="position:relative;width:100%;">
  <canvas width="256" height="256"></canvas>
  <svg viewBox="0 0 256 256" preserveAspectRatio="xMaxYMax meet">
    ...
  </svg>
</div>
```

```
canvas {
    display: block;
    width: 100%;
    visibility: hidden;
}

svg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
}
```

With SVG-Inject the structure can be created automatically. The following script (using jQuery) uses SVGInject's `afterInject` hook to add a canvas next to the SVG in Internet Explorer. This has to go into the `<head>` section of the document.

```html
<script src="svg-inject.js"></script>
<script>
SVGInject.setOptions({afterInject: function(img, svg) {
  if (/Trident|MSIE/.test(window.navigator.userAgent)) { // if Internet Explorer
    var $svg = $(svg);
    var viewBoxVals = ($svg.attr('viewBox') || '').split(/[\s,]+/);
    var width = parseInt(viewBoxVals[2]);
    var height = parseInt(viewBoxVals[3]);
    if (width > 0 && height > 0) {
      // Use Euclidean algorithm to find the greatest common divisor of width and height in
      // order to create the smallest canvas possible with the SVG's width/height ratio.
      var whGcd = function gcd(a,b){ return b ? gcd(b, a%b) : a; }(width, height);
      // Add canvas using aspect ratio from viewBox
      $svg.before('<canvas height="' + height / whGcd + '" width="' + width / whGcd + '"' +
       'style="display: block; width: 100%; height: auto; visibility: hidden;"></canvas>');
      // Adjust style of SVG and its parent to make SVG fill the space reserved by canvas
      // Also set overflow: hidden to work around a layout bug in IE 11.
      $svg.css({position: 'absolute', top: 0, left: 0, overflow: 'hidden'});
      $svg.parent().css({position: 'relative'});
    }
  }
}});
</script>
```

Note that this also adds `overflow: hidden` to the SVG to work around a layout bug in Internet Explorer 11. Here is an example to reproduce the bug. Internet Explorer displays scrollbars when displaying the test case.

```html
<!DOCTYPE html>
<html>
<head>
  <title>Internet Explorer SVG Layout Issue</title>
</head>
<body>
  <div style="position: relative; width: 200px; height: 200px; overflow: auto;">
    <canvas width="1" height="1" style="display: block; width: 100%;"> </canvas>
    <svg style="position: absolute; top: 0; left: 0; width: 100%; height: auto;" viewBox="0 0 100 100">
      <defs>
        <filter id="f1" color-interpolation-filters="sRGB">
          <feGaussianBlur stdDeviation="32" />
        </filter>
      </defs>
      <rect x="0" y="0" width="100" height="100" fill="red" filter="url(#f1)"/>
    </svg>
  </div>
</body>
</html>
```

