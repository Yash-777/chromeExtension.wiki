 * `browser_action` « `default_popup` « The problem is when we click on document it get disappear.

![default_popup](https://developer.chrome.com/static/images/overview/page_color.png)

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

 * `options_page` get displayed in new seaperate TAB.
```javascript
{
    "offline_enabled": false,
    "options_page": "src/mypopup.html",
}
```