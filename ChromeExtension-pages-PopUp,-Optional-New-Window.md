 * chrome.[browserAction](https://developer.chrome.com/extensions/browserAction)

A popup is below the icon of extension Over right side of the address bar.

**manifest.json** [Background scripts](https://developer.chrome.com/extensions/background_pages) are registered in the manifest under the "background" field. They are listed in an array after the "scripts" key, and "persistent" should be specified as false.
 ```javascript
{
  "browser_action": {
    "default_icon": {
      "16": "images/github_16.png",
      "20": "images/github_20.png"
    },
    "default_title": "SPY",
	"default_popup" : "src/mypopup.html"
  }
  "background": {
    "persistent": true,
    "scripts": ["background.js", "background_scripts/script_files.js"]
  }
}
 ```
 
**popup.js**  sends a message to background page to inform popup get opened and extension appears in Chrome's task manager.

Background Scripts Load and [Unload](https://developer.chrome.com/extensions/background_pages#unloading)
![](https://developer.chrome.com/static/images/taskManager)
![](https://developer.chrome.com/static/images/browser-action.png)
<br />
Data should be persisted periodically so that important information is not lost if an extension crashes without receiving onSuspend. Use the [storage API](https://developer.chrome.com/apps/storage) to assist with this.
```javascript
 chrome.storage.local.set({variable: variableInformation});
```
[Message Passing](https://developer.chrome.com/extensions/messaging) « Sending a request from a content script looks like this:
```javascript
chrome.runtime.sendMessage({greeting: "hello"}, function(response) {
  console.log(response.farewell);
});
```

```javascript
(function loadJSFileTest() {
	console.log("PopUP File Loaded Successfully.");
	
	// Sending message to extension background script files.
	chrome.runtime.sendMessage( { type:"popupOpened" }, function (response) {

	});
	chrome.storage.local.get(['msg'], function (result) {
		var text_of_message = result.msg;
		console.log(text_of_message);
	});
	chrome.storage.local.set({
		'startRecording': 'start'
	});
	
	// Sending message to Content Script files. [targetOrigin: any(*)]
	window.postMessage( { type:"popupOpenedContext" }, '*' );
})();
```

**background.js** with events.
```javascript
chrome.runtime.onMessage.addListener(function(request, sender, sendResponse){
	console.log("popup.js messages...", request);
	if(request.type == "popupOpened") {
		console.log("popup.js messages to backgroung script file.");
		
		chrome.storage.local.set({
			'msg': 'LocalStorage: background script message received...'
		});

	} else if(request.type == "domClick") {
		console.log("DOM Click : ", sender);
		sendResponse = "OK CLICK";
	}
});
```

[![IMAGE ALT TEXT HERE](https://i.ytimg.com/vi/l2yYv4nF-eU/hqdefault.jpg?sqp=-oaymwEYCKgBEF5IVfKriqkDCwgBFQAAhkIYAXAB&rs=AOn4CLB5jEclthS14oZtASO1XfcK8Vw4zw)](https://youtu.be/laLudeUmXHM)
 [contentScript.js](http://www.adambarth.com/experimental/crx/docs/content_scripts.html)
```javascript
chrome.storage.local.set({
	'startRecording': 'stop'
});
var timeout = setTimeout(timeOutFun(), 1000 * 10 );
function timeOutFun() {
	console.log('Loop : ');
	chrome.storage.local.get(['startRecording'], function (result) {
		var text_of_message = result.startRecording;
		if( text_of_message == 'start' ) {
			console.log('Loop : ', text_of_message);
			clearTimeout( timeout );
			
			// Our Function Call after POPUP Open
		} else {
			timeout = setTimeout( timeOutFun(), 1000 * 20 );
		}
	});
}
// ...
```

-----

Declare [Options Page](https://developer.chrome.com/extensions/options) Behavior
<br />
There are two available types of extension options pages, full page and embedded. The type of options is determined by how it is declared in the manifest.

* Full Page Options
An extension's options page will be displayed in a new tab. The options HTML file is listed registered under the options_page field.

```
{
  "name": "My extension",
  "browser_action": {
    /*"default_popup" : "src/mypopup.html"*/
  }
  ...
  "options_page": "options.html",
  ...
}
```
![](https://developer.chrome.com/static/images/options/full_page_options.png)

* Embedded Options
Embedded options allows users to adjust extension options without navigating away from the extensions management page inside an embedded box. To declare an embedded options, register the HTML file under the options_ui field in the extension manifest, with the open_in_tab key set to false.

```
{
  "name": "My extension",
  ...
  "options_ui": {
    "page": "options.html",
    "open_in_tab": false
  },
  ...
}
```

![](https://developer.chrome.com/static/images/options/embedded_options.png)

```javascript
(function () {
	
	console.log("background File loaded.");
	var openOptionsPanel = function( tab ) {
		 let contentWindowId = tab.windowId;
		    console.log('contentWindowId', contentWindowId );
		    
		  alert("init : "+contentWindowId);
		  var features = "titlebar=no,menubar=no,location=no," +
		    "resizable=no,scrollbars=no,status=no," + 
		    "width=553, height=742,";
		  window.open("src/mypopup.html", "SeWinID", features);
		};
	var initialize = function() {
	 // debugger;
	  // click on the chrome-extension icon working only if using Option HTML file.
	  chrome.browserAction.onClicked.addListener( openOptionsPanel );
	};

	initialize();
})();
```