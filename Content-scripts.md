#### Content scripts

Content scripts are JavaScript files that run in the context of web pages. By using the standard Document Object Model (DOM), they can read details of the web pages the browser visits, or make changes to them.

Here are some examples of what content scripts can do:

 * Find unlinked URLs in web pages and convert them into hyperlinks
 * Increase the font size to make text more legible
 * Find and process microformat data in the DOM
 * However, content scripts have some limitations. They cannot:

Use chrome.* APIs (except for parts of chrome.extension)
 * Use variables or functions defined by their extension's pages
 * Use variables or functions defined by web pages or by other content scripts

These limitations aren't as bad as they sound. Content scripts can indirectly use the chrome.* APIs, get access to extension data, and request extension actions by exchanging messages with their parent extension. Content scripts can also make cross-site XMLHttpRequests to the same sites as their parent extensions, and they can communicate with web pages using the shared DOM. For more insight into what content scripts can and can't do, learn about the execution environment.

[![IMAGE ALT TEXT HERE](https://i.ytimg.com/vi/l2yYv4nF-eU/hqdefault.jpg?sqp=-oaymwEYCKgBEF5IVfKriqkDCwgBFQAAhkIYAXAB&rs=AOn4CLB5jEclthS14oZtASO1XfcK8Vw4zw)](https://youtu.be/laLudeUmXHM)

In Google chrome, we keep content scripts isolated form each other and from the pages they are running on with a system called 'isolated worlds'.
<br />
Each script that is accessing the DOM runs in its own isolated world. Each isolated world gets its own clean JavaScript environment, which ensures that libraries don't conflict which each other. Many isolated worlds can share access to a single DOM tree, but when they do, they each get their own complement of JS Objects to represent the nodes in the tree Since no JS Objects are shared between isolated worlds, it is not possible for web page JS to use the shared DOM to "break out" the normal web page sandbox and somehow get access to the content script or its API's with content scripts, extesion developes can take full advantage of the familiar DOM API to manipulate web pages. And because of isolated worlds, they can do this without having to worry about webpages or other extensions accidentally interfering.