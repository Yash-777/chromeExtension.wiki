[Chrome Extensions: Dangerously Awesome](https://adpearance.com/blog/chrome-extensions-dangerously-awesome)

Creating a Chrome extension is very similar to creating a website, as you have HTML, JS and CSS files. The main difference is that extensions require a manifest.json file that acts as the controller where you define file locations and permissions, along with details of your extension like a name, description, version and icons.

There are a few things to note about the manifest, including popup HTML and scripts, permissions, background scripts, and content scripts:

##### POPUP HTML AND SCRIPTS

The popup is the window displayed when you click on the extension icon in the top of your browser (see below). This HTML file is just like any other HTML file, except you can’t have inline JavaScript. I created this popup much the same way I would have created a small web page, with CSS files to control the styles and JS files to control the UI and events.

* `browser_action` « `default_popup` « The problem is when we click on document it get disappear.

![](https://developer.chrome.com/static/images/browser-action.png) 

```javascript
{
"browser_action": {
    "default_icon": {
      "16": "images/Logo_16.png",
      "20": "images/Logo_20.png",
      "64": "images/Logo.png"
    },
    "default_title": "SPY"
    ,"default_popup" : "src/MyPopUP_Tab.html"
}
}
```

![](https://developer.chrome.com/static/images/overview/arch-2.gif)
![](https://developer.chrome.com/static/images/overview/arch-cs.gif)

 * `options_page` get displayed in new seaperate TAB.
```javascript
{
    "offline_enabled": false,
    "options_page": "src/mypopup.html",
}
```

![](https://raw.githubusercontent.com/Yash-777/chromeExtension/master/images/wiki/content_scripts.png)

##### PERMISSIONS
The permissions array defines the permissions for the extension. In the case of my extension, the only permission I need is permission to perform cross-domain AJAX requests to fourevents.adpearance.com (I use AJAX to monitor pending events and mark events as posted). Without adding the FourEvents URL, the extension would throw a same origin policy error if I made an AJAX request to that URL.

##### BACKGROUND & CONTENT SCRIPTS
The heart of the manifest file is the background and content script declarations.  **Background scripts** are the main scripts that run behind your extension and can communicate with both your popup scripts and your content scripts. **Content scripts** run on each page in your Chrome browser, and they can communicate with your background scripts but not your popup scripts. Think of content scripts as custom scripts that you inject on every website you visit while your extension is running.

See below for a diagram that helps tie everything together:

![](https://adpearance.com/images/blog/manifestdiagram.png)

All extension scripts have access (with limitations) to the Chrome extension APIs that contain various methods and events. With the APIs you can control just about everything within your Chrome browser. Explore the Chrome JavaScript APIs to find the complete API index.

For the FourEvents extension, I have a popup.html file that loads the popup when you click on the extension icon. The html file includes a popup.js file that performs an AJAX request to fourevents.adpearance.com to grab pending events.

Clicking on “post all pending” (controlled by popup.js) opens a new window with a tab for each site with an event to post. On creation of a new tab, I store the event object (containing all event details) in the background script along with the associating tab id.

When the tab opens, the content script grabs the event object from the background script and navigates the event posting site’s DOM to inject the event details on the page. I then append a custom “Post” button at the bottom of the event form that, when clicked, AJAX’s fourevents.adpearance.com to inform the system that the event was posted.

Finally, I trigger a click event to the event form’s actual submit button and the event is submitted. Voila.

Hopefully you learned a thing or two about Chrome extensions. As is true with most things, the best way to learn is to try it for yourself, and Google provides very good documentation and tutorials so you can get your feet wet. Check out the Chrome extension resources to get started.

---------

#### Notifications

Use the [`chrome.notifications`](https://developer.chrome.com/apps/notifications) API to create rich notifications using templates and show these notifications to users in the system tray. 


![](https://developer.chrome.com/static/images/app_codelab/notification-example.png)

When the user clicks on the notification, the Todo app window should come into view.

###### Update app permissions

In `manifest.json`, request the "**notifications**" permission:

```javascript
"permissions": ["storage", "notifications"],
```

###### Update background scripts

In `background.js`, If there is at least one open todo item, create a notification popup via [`chrome.notifications.create()`](https://developer.chrome.com/apps/notifications#method-create).

```javascript
chrome.notifications.create(string notificationId, NotificationOptions options, function callback)
```

[Create a notification](https://developer.chrome.com/apps/app_codelab_alarms#create-notification)

```javascript
chrome.notifications.create('reminder', {
	type: 'basic',
	iconUrl: 'images/Logo_20.png',
	title: 'Event Fired',
	message: 'You have * things to do. Wake up, dude!'
}, function(notificationId) {});
```

[Rich Notifications](https://developer.chrome.com/extensions/desktop_notifications) web notifications API has been deprecated.

----

#### [chrome.tabs](https://developer.chrome.com/extensions/tabs)

![](https://developer.chrome.com/static/images/tabs.png)

Use the chrome.tabs API to interact with the browser's tab system. You can use this API to create, modify, and rearrange tabs in the browser.
> _**You must declare the "tabs" permission in the manifest file.**_

[Working with the Tabs API](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Working_with_the_Tabs_API)
<br />
Tabs let a user open several web pages in their browser window and then switch between those web pages. With the Tabs API, you can work with and manipulate these tabs to create utilities that provide users with new ways to work with tabs or to deliver the features of your extension.

```javascript
chrome.tabs.query({}, function(tabs) {
    var message = {foo: bar};
    for (var i=0; i<tabs.length; ++i) {
        chrome.tabs.sendMessage(tabs[i].id, message);
    }
});
```

---

##### [chrome.windows](https://developer.chrome.com/extensions/windows)

![](https://developer.chrome.com/static/images/windows.png)