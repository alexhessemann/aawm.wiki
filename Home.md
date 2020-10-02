Welcome to the aawm wiki!

I'm starting this wiki in an informal / unstructured style, or I will never start it :)

## XCB vs Xlib
XCB advertises itself as being asynchronous, but it's actually a misnomer. When making an X call, you don't get the result asynchronously, but instead you get a cookie which allows you to **defer** the retrieval of the result, though the retrieval call itself is blocking.

XCB is poorly documented, so you better use the Xlib documentation. However, XCB is lower level and only implements X calls (protocol requests). Xlib contains an [annex](https://tronche.com/gui/x/xlib/appendix/a.html) mapping Xlib calls to X calls, which is helpful to map Xlib calls to XCB calls and vice-versa.

## X.org vs Wayland
I intend AAWM to support both X.org and Wayland. However, Wayland is a whole different beast, and my understanding is that it requires more code to get to basic functionality, as X manages the mapping of windows, focus and input by default, while Wayland doesn't: a Wayland compositor assumes the roles of an X server, compositor, and WM, plugging in libevent and routing these events to the clients. A goal for AAWM would be to decouple some of these functionalities to facilitate the development of more Wayland compositors. Well, that'll be when I'm sufficiently satisfied with the X version :)

## What's an X window manager anyway ?
At the most basic, an X window manager is an X client that is interested in events covered by `SubstructureRedirectMask` on the root window.
These events are:
* `MapRequest`: Usually the entry point by which the WM acknowledges the existence of the window. The WM might deny the mapping if the window is to be displayed on an inactive virtual desktop. The WM is likely to reconfigure the window before mapping it.
* `ConfigureRequest`: By default, many X clients will position themselves in either the top-left corner, or centered on the screen. The WM will usually have to alter the request for different reasons:
  * A re-parenting WM need to make room for decorations
  * Positioning is relative to the parent window, so a re-parenting window manager will have to convert coordinates if a client wants to move
  * Some clients don't check for screen size, so a WM might want to ensure the window fits on the screen
  * A WM might want to avoid window overlap (especially tiling ones), so will dictate the window placement
  * …
* `CirculateRequest`: I'm not sure that X clients are actually using that one. They rather configure their window using the sibling and stack-mode arguments.

Most basic WMs do little more than that and defining shortcuts for basic user management (window configuration, switching virtual desktops, launching an xterm…) which is why some of them fit in the low hundreds of line of code.