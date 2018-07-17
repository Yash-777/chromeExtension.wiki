#### Coordinates <sup>[javascript.info](https://javascript.info/coordinates)</sup>

Window coordinates: getBoundingClientRect
Window coordinates start at the left-upper corner of the window.

The method elem.getBoundingClientRect() returns window coordinates for elem as an object with properties:

 * top – Y-coordinate for the top element edge,
 * left – X-coordinate for the left element edge,
 * right – X-coordinate for the right element edge,
 * bottom – Y-coordinate for the bottom element edge.

Like this:<br />
![](https://javascript.info/article/coordinates/coords.png)

#### [Dimensions and scrolling elements](https://learn.javascript.ru/metrics)

![](https://learn.javascript.ru/article/metrics/metric-all.png)

#### Window visualViewport and Document view

![](https://i-msdn.sec.s-msft.com/dynimg/IC561968.png)

#### Document coordinates

![](https://i-msdn.sec.s-msft.com/dynimg/IC561970.png)
![](https://javascript.info/article/coordinates/document-window-coordinates-zero.png)

#### [What is the difference between screenX/Y, clientX/Y and pageX/Y](https://stackoverflow.com/questions/6073505/what-is-the-difference-between-screenx-y-clientx-y-and-pagex-y)

![](http://i.stack.imgur.com/4C3no.png)


#### Element [Layers](https://www.kirupa.com/html5/smooth_parallax_scrolling.htm)

<img src="https://www.kirupa.com/html5/images/layering_scrolling_v2_144.png" alt="" height="600px">

```

window.scrollY,window.pageYOffset			$(window).scrollTop()

window.innerHeight				$(window).height();

document.body.clientHeight 		$(document).height();

outerHeight : 728
outerWidth : 1366
pageXOffset : 0
pageYOffset : 79

Screen:Screen
	availHeight : 728
	availLeft : 0
	availTop : 0
	availWidth : 1366
	colorDepth : 24
	height : 768
	pixelDepth : 24
width : 1366
scrollX : 0
scrollY : 79

visualViewport : VisualViewport
	height : 150
	offsetLeft : 0
	offsetTop : 0
	onresize : null
	onscroll : null
	pageLeft : 0
	pageTop : 79
	scale : 1
	width : 1349
```