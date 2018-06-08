#### [Window.frames](https://developer.mozilla.org/en-US/docs/Web/API/Window/frames)
Returns the window itself, which is an array-like object, listing the direct sub-frames of the current window.

 * Each item in the window.frames pseudo-array represents the window object corresponding to the given [`<frame>'s`](https://developer.mozilla.org/en/HTML/Element/frame) or [`<iframe>'s`](https://developer.mozilla.org/en/HTML/Element/iframe) content, not the (i)frame DOM element (i.e., `window.frames[ 0 ]` is the same thing as `document.getElementsByTagName( "iframe" )[ 0 ].contentWindow`).

Example: Run the below code in `https://paytm.com/` and execute it to get the cross-origin issue.
```javascript
var frames = window.frames; // or // var frames = window.parent.frames;
for (var i = 0; i < frames.length; i++) { 
  // do something with each subframe as frames[i]
  frames[i].document.body.style.background = "red";
}
```

Result:
```
VM8290:4 Uncaught DOMException: Blocked a frame with origin "https://paytm.com" from accessing a cross-origin frame.
    at <anonymous>:4:13
```

Another Sample Script:
```javascript
function injectInlineScript( documentWindow, inlineScript ) {
    var script = documentWindow.createElement( 'script' );
    script.type = 'text/javascript';
    script.id = 'extensionID_777';
    script.innerHTML = inlineScript;
    $("head").append( script );
}

// For ever click action call this method.
var frameSet = [];
function framesChecking( documentWindow, frameType ) {
    var iframes = documentWindow.getElementsByTagName( frameType );
    for(var i = 0; i < iframes.length; i++) {
        frameSet.push( i + "" );
        var frameDocument = iframes[i].contentWindow.document;
        injectInlineScript( frameDocument, 'var a = "'+frameType + "[" + frameSet.toString() + ']";');
        
        var inner_iframes = frameDocument.getElementsByTagName( frameType );
        if( inner_iframes.length != 0 ) {
            framesChecking( inner_iframes[i].contentWindow.document );
            frameSet.pop();
        }
    }
}
framesChecking( window.document,'IFRAME' );
```

#### [window.parent](https://developer.mozilla.org/en-US/docs/Web/API/Window/parent)
Returns a reference to the parent of the current window or subframe.
<br />
If a window does not have a parent, its parent property is a reference to itself.

```javascript
window.parent.functionName();

// ContentScript.js
var documentType = 'window';
if( window.self !== window.top ) {
	console.log('IFRAME document where Content Script is executing');
	
	documentType = 'iframe';
} else {
	console.log('window document where Content Script is executing');
}
```
 * [window.top](https://developer.mozilla.org/en-US/docs/Web/API/Window/top)
Returns a reference to the topmost window in the window hierarchy. Where the window.parent property returns the immediate parent of the current window, window.top returns the topmost window in the hierarchy of window objects.

 * [Window.self](https://developer.mozilla.org/en-US/docs/Web/API/Window/self)
The Window.self read-only property returns the window itself, as a WindowProxy. It can be used with dot notation on a window object (that is, window.self) or standalone (self). The advantage of the standalone notation is that a similar notation exists for non-window contexts, such as in Web Workers. By using self, you can refer to the global scope in a way that will work not only in a window context (self will resolve to window.self) but also in a worker context (self will then resolve to WorkerGlobalScope.self).

main application Window
```html
<script type="text/javascript" id="extensionID_777">
	function frameFunctionCallBack() {
	  console.log('Function called. frameFunctionCallBack');
	  return '777';
	}
	function frameFunctionCall() {
	  console.log('Function called. frameFunctionCall');
	}
</script>
```
frame window to access parent window function.
```javascript
var res = parent.frameFunctionCallBack();
console.log( res );

parent.frameFunctionCall();
```
Output:
```
Uncaught DOMException: Blocked a frame with origin "https://accounts.paytm.com" from accessing a cross-origin frame.
    at <anonymous>:1:8
```

#### [Cross-compartment access](https://developer.mozilla.org/en-US/docs/Mozilla/Gecko/Script_security)

| Same-origin | Cross-origin |
| :--: | :--: |
| <img src="https://mdn.mozillademos.org/files/9731/cross-origin-wrapper.png" alt="" style="display: block; margin-left: auto; margin-right: auto; width: 443px;"> | <img src="https://mdn.mozillademos.org/files/9737/xray-wrapper.png" alt="" style="display: block; margin-left: auto; margin-right: auto; width: 443px;"> |

---

 * [SecurityError: Blocked a frame with origin from accessing a cross-origin frame](https://stackoverflow.com/q/25098021/5081877)
 * [Chrome Extensions PPT](https://www.slideshare.net/bantic/chrome-extensions-at-manhattan-js)