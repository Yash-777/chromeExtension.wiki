https://developer.mozilla.org/en-US/docs/Web/API/Window/frames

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