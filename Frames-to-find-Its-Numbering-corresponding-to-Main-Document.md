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
// (OR) Test URL: https://www.w3schools.com/html/tryit.asp?filename=tryhtml_default
if( document === document.defaultView.parent.document ) {
    console.log('Main Window');
} else {
    console.log('IFRAME Window');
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

---

Frames listeners to receive data from main window.
```javascript
var framesMessage = '';
function postMessagelistener( event ) {
    if( event.data ) {
        var jsonObject = JSON.parse( event.data );
        console.log("DOM postMessagelistener: ", event.data);
        if( jsonObject['message~'] ) {
            framesMessage = jsonObject['message~'];
        }
    }
}
```
[Cross-Origin Resource Sharing](https://spring.io/understanding/CORS) (CORS) is a technique for relaxing the same-origin policy, allowing Javascript on a web page to consume a REST API served from a different origin.

```javascript
var framesCollection = window.document.getElementsByTagName('IFRAME');
for(var i = 0; i < framesCollection.length; i++) {
    var json = new Object();
    json['message~'] = '["IFRAME", "'+i+'"]';
    var jsonString = JSON.stringify( json );
    framesCollection[i].contentWindow.postMessage(jsonString, '*');
}
var framesCollection = window.document.getElementsByTagName('FRAME');
for(var i = 0; i < framesCollection.length; i++) {
    var json = new Object();
    json['message~'] = '["FRAME", "'+i+'"]';
    var jsonString = JSON.stringify( json );
    framesCollection[i].contentWindow.postMessage(jsonString, '*');
}
```

From `POPUP.js` we can get the frame numbering form the json Object.

```javascript
var s = '["Frame", "1"]';
var jarr = JSON.parse( s );
console.log( jarr ); // (2) ["Frame", "1"]
var framesPath = '';
if( jarr[0] == 'Frame' ) {
  framesPath = '//Frame['+jarr[1]+']';
}
console.log('FrameSet Path :', framesPath ); // FrameSet Path : //Frame[1]

jarr[0] = "IFrame"; // Update the value from 'Frame' to 'IFrame'
if( jarr[0] == 'IFrame' ) {
  framesPath = '//IFrame['+jarr[1]+']';
}
console.log('IFrames Path : ', framesPath ); // IFrames Path :  //IFrame[1]
```

Exception:
```
2paytmOauth.min.js?ver=1528710079656:77 POST https://accounts-service.paytm.com/socket.io/?... 502 (Bad Gateway)

accounts.paytm.com/oauth2/authorize?...#/login:1 Failed to load https://accounts-service.paytm.com/socket.io/?...: No 
'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'https://accounts.paytm.com' is 
therefore not allowed access. The response had HTTP status code 502.
```
> _**To overcome this problem use [Disable Content-Security-Policy](https://chrome.google.com/webstore/detail/disable-content-security/ieelmcmcagommplceebfedjlakkhpden?hl=en) extension.**_ 
>
> ![](https://lh3.googleusercontent.com/cfY27yEpci3xXGOhnsa85XHKJACG1BVdQxjGK3pWVFfY-rFKqEDnSpqY5y_EGNhkveL2LqV884g=w26-h26-e365) Disable Content-Security-Policy for web application testing. When the icon is colored, CSP headers are disabled.

```javascript
//"permissions": [ "webRequest", "webRequestBlocking", "browsingData", "http://*/*", "https://*/*" ]

// requestHeaderCSP.js
var isCSPDisabled = false;

var onHeadersReceived = function(details) {
  if (!isCSPDisabled) {
      return;
  }

  for (var i = 0; i < details.responseHeaders.length; i++) {
    if ('content-security-policy' === details.responseHeaders[i].name.toLowerCase()) {
      details.responseHeaders[i].value = '';
    }
  }

  return {
    responseHeaders: details.responseHeaders
  };
};

var filter = {
  urls: ["*://*/*"],
  types: ["main_frame", "sub_frame"]
};

chrome.webRequest.onHeadersReceived.addListener(onHeadersReceived, filter, ["blocking", "responseHeaders"]);

// Start, Stop Recording on funciton call use `isCSPDisabled = !isCSPDisabled;`
chrome.runtime.onMessage.addListener( function(request, sender, sendResponse){
    if(request.inspector == "startRecording") {
        isCSPDisabled = !isCSPDisabled;
    } else if( request.inspector == "stopRecording" ) {
        isCSPDisabled = !isCSPDisabled;
    }
});

var updateUI = function() {
  var iconName = isCSPDisabled ? 'on' : 'off';
  var title    = isCSPDisabled ? 'disabled' : 'enabled';

  chrome.browserAction.setIcon({ path: "images/icon38-" + iconName + ".png" });
  chrome.browserAction.setTitle({ title: 'Content-Security-Policy headers are ' + title });
};
```

---

From Frames to Main window messaging:

```javascript
try {
    //To send message to parent window, then reflecting the value in Editor
    var temp = window.document.referrer;
    var originurl = temp.substr(0,temp.length-1);
    if( originurl == '' ) {
        window.parent.postMessage( 'getFramePosition', '*' );
    } else {
        window.parent.postMessage( 'getFramePosition', originurl);
    }
} catch ( e ) {
    console.log('window.parent.postMessage « EXCEPTION');
}
```

----

#### Final Solution:

Add a listener on the event called [DOMSubtreeModified](https://developer.mozilla.org/en-US/docs/Web/Events/DOMSubtreeModified). Bind a function to it, and it gets called whenever there's a change.

[Example using jQuery](https://stackoverflow.com/a/11084925/5081877):

```javascript
function DOMModificationHandler(){
    $(this).unbind('DOMSubtreeModified.event1');
    
    setTimeout( function() {
        
        console.log('DOM get changed...');
        onClickFunction();
        
        $('body').bind('DOMSubtreeModified.event1',DOMModificationHandler);
    },3000 );
}
if( documentType === 'window' ) {
    //window.addEventListener('click', onClickFunction, false);
    $('body').bind('DOMSubtreeModified.event1',DOMModificationHandler);
}
function onClickFunction() {
    console.log('« « « Click action performed on window.');
    //framesChecking( window.document, 'IFRAME' );
    
    var framesCollection = window.document.getElementsByTagName('IFRAME');
    for(var i = 0; i < framesCollection.length; i++) {
        var jsonArr = new Array();
        jsonArr.push("IFRAME");
        jsonArr.push(""+i);
        
        var innerFrames = framesCollection[i].contentWindow;
        
        //json['message~'] = '["IFRAME", "'+i+'"]';
        var json = new Object();
        json['message~'] = JSON.stringify( jsonArr );
        var jsonString = JSON.stringify( json );
        innerFrames.postMessage(jsonString, '*');
        console.log('Frames : '+ jsonString);
    }
}
```
