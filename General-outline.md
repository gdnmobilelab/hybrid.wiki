# General outline

## Why?

Service workers have the potential to be very powerful - allowing offline caching of assets, processing notifications, etc. - but they don't work on Safari. What if we made a webview shell app that provides some hooks that will allow us to do some of this stuff? It isn't as good as a browser but has potential for individual interactives to work offline etc.

## How?

* `WKWebView` provides an interface to inject JS into a page using `WKUserContentController`. We can use this to inject a JS file in the `<head>` of a page, creating a shim for `navigator.serviceWorker.register()`. This will fire off an AJAX request to...
* `GCDWebServer`, a locally running web server. This in turn will call native code to download and store the JS file as a blob inside a SQLite database, as well as make an entry in a table for the registered scope of the service worker.
* Then we can load the service worker inside `JavaScriptCore`, with shimmed operations for caching and so on, which will store more file content inside SQLite.
* Next time or `WKWebView` tries to navigate to a page within the scope of a service worker we'll use a `WKNavigationPolicy` to disallow it, then immediately navigate to a URL on our `GCDWebServer` instead.
* We then combine the `GCDWebServer` requests with our service worker running in `JavaScriptCore`. As the server receives requests, it will fire the `fetch` event inside the service worker, loading from SQLite or proxying out to the internet as required.

## Problems

* This means all service worker content will run on `http://localhost`, as we can't mess with DNS. So we'll probably need to prefix URLs with something like `http://localhost/www.gdnmobile.com/blah/url`, which is going to cause problems with any pages that use absolute URLs or ones relative to root. In a controlled environment that's fine, but we can't load in any old service worker-ed page.
* This also has other knock-on issues, like cookies.
* Service workers separate out push and notification events - you receive the push, then manually send the notification. iOS doesn't do this - the notification is sent directly without any code being invoked. This likely means we'll have to limit flexibility with notifications. Potentially this also has issues with service worker caches populating in the background, but notifications do have a `contentAvailable` flag. Need to explore.

## The dreaded WKWebView issues

Because WKWebView runs out of process, there seems to be some kind of syncing issue in detecting when a page has loaded successfully. If you push it into a navigation stack immediately on receiving the event it will be blank while it slides in. Need to work on a previous experiment I worked on where we listened for a change in the height of the `UIScrollView` inside the webview.

WKWebView also seems to have a (minimum) 250ms delay in any kind of URL navigation, even `loadHTMLString`. Initial experiments have shown that using `executeJavascript` doesn't have that delay. At a most basic level we could use `executeJavascript("document.body.innerHTML = 'code'")`, but can explore another previous experiment in preloading webviews off-screen, with the shell of a webapp, then firing a navigation event when we know which exact URL it will go to.