# X requests

|  #  | X request    | ACU | Xlib call(s)                       | Remarks |
|-----|--------------|-----|------------------------------------|---------|
|  /  | (Connection) |     |                                    |         |
|  1  | CreateWindow | AC  | XCreateSimpleWindow, XCreateWindow |         |
|  2  | ChangeWindowAttributes | AC | XChangeWindowAttributes, XDefineCursor, XSelectInput, XSetWindowBackground, XSetWindowBackgroundPixmap, XSetWindowBorder, XSetWindowBorderPixmap, XSetWindowColormap, XUndefineCursor | |
|  3  | GetWindowAttributes | U | XGetWindowAttributes                              | |
|  4  | DestroyWindow       | C | XDestroyWindow                                    | |
|  5  | DestroySubwindows   | C | XDestroySubwindows                                | |
|  6  | ChangeSaveSet       | C | XAddToSaveSet, XChangeSaveSet, XRemoveFromSaveSet | |
|  7  | ReparentWindow      | C | XReparentWindow                                   | |
|  8  | MapWindow           | C | XMapRaised, XMapWindow                            | |
|  9  | MapSubwindows       | C | XMapSubwindows                                    | |
|  10 | UnmapWindow         | C | XUnmapWindow, XWithdrawWindow                     | |
|  11 | UnmapSubwindows     | C | XUnmapSubWindows                                  | |
|  12 | ConfigureWindow | AC | XConfigureWindow, XLowerWindow, XMapRaised, XMoveResizeWindow, XMoveWindow, XRaiseWindow, XReconfigureWMWindow, XResizeWindow, XRestackWindows, XSetWindowBorderWidth | |
|  13 | CirculateWindow | C | XCirculateSubwindowsDown, XCirculateSubwindowsUp, XCirculateSubwindows | |
|  14 | GetGeometry     | U | XGetGeometry, XGetWindowAttributes                                     | |
|  15 | QueryTree       | U | XQueryTree                                                             | |
|  16 | InternAtom      | U | XGetWMColormapWindows, XGetWMProtocols, XIconifyWindow, XInternAtom, XSetWMColormapWindows, XSetWMProtocols | |
|  17 | GetAtomName    | U | XGetAtomName | |
|  18 | ChangeProperty | C | XChangeProperty, XSetClassHint, XSetCommand, XSetIconName, XSetIconSizes, XSetNormalHints, XSetRGBColormaps, XSetSizeHints, XSetStandardProperties, XSetTextProperty, XSetTransientForHint, XSetWMClientMachine, XSetWMColormapWindows, XSetWMHints, XSetWMIconName, XSetWMName, XSetWMNormalHints, XSetWMProperties, XSetWMProtocols, XSetWMSizeHints, XSetZoomHints, XStoreBuffer, XStoreBytes, XStoreName | |
|  19 | DeleteProperty | C | XDeleteProperty | |
|  20 | GetProperty    | U | XFetchBytes, XFetchName, XGetClassHint, XGetIconName, XGetIconSizes, XGetNormalHints, XGetRGBColormaps, XGetSizeHints, XGetTextProperty, XGetTransientForHint, XGetWMClientMachine, XGetWMColormapWindows, XGetWMHints, XGetWMIconName, XGetWMName, XGetWMNormalHints, XGetWMProtocols, XGetWMSizeHints, XGetWindowProperty, XGetZoomHints | |
|  21 | ListProperties          | U  | XListProperties                                                                        | |
|  22 | SetSelectionOwner       | C  | XSetSelectionOwner                                                                     | |
|  23 | GetSelectionOwner       | U  | XGetSelectionOwner                                                                     | |
|  24 | ConvertSelection        | C  | XConvertSelection                                                                      | |
|  25 | SendEvent               | C  | XIconifyWindow, XReconfigureWMWindow, XSendEvent, XWithdrawWindow                      | |
|  26 | GrabPointer             | U  | XGrabPointer                                                                           | |
|  27 | UngrabPointer           | C  | XUngrabPointer                                                                         | |
|  28 | GrabButton              | C  | XGrabButton                                                                            | |
|  29 | UngrabButton            | C  | XUngrabButton                                                                          | |
|  30 | ChangeActivePointerGrab | C  | XChangeActivePointerGrab                                                               | |
|  31 | GrabKeyboard            | U  | XGrabKeyboard                                                                          | |
|  32 | UngrabKeyboard          | C  | XUngrabKeyboard                                                                        | |
|  33 | GrabKey                 | C  | XGrabKey                                                                               | |
|  34 | UngrabKey               | C  | XUngrabKey                                                                             | | 
|  35 | AllowEvents             | C  | XAllowEvents                                                                           | |
|  36 | GrabServer              | C  | XGrabServer                                                                            | |
|  37 | UngrabServer            | C  | XUngrabServer                                                                          | |
|  38 | QueryPointer            | U  | XQueryPointer                                                                          | |
|  39 | GetMotionEvents         | U  | XGetMotionEvents                                                                       | |
|  40 | TranslateCoordinates    | U  | XTranslateCoordinates                                                                  | |
|  41 | WarpPointer             | C  | XWarpPointer                                                                           | |
|  42 | SetInputFocus           | C  | XSetInputFocus                                                                         | |
|  43 | GetInputFocus           | U  | XGetInputFocus, XSync, XSynchronize                                                    | |
|  44 | QueryKeymap             | U  | XQueryKeymap                                                                           | |
|  45 | OpenFont                | C  | XLoadFont, XLoadQueryFont                                                              | |
|  46 | CloseFont               | C  | XFreeFont, XUnloadFont                                                                 | |
|  47 | QueryFont               | U  | XLoadQueryFont, XQueryFont                                                             | |
|  48 | QueryTextExtents        | U  | XQueryTextExtents, XQueryTextExtents16                                                 | |
|  49 | ListFonts               | U  | XListFonts                                                                             | |
|  50 | ListFontsWithInfo       | U  | XListFontsWithInfo                                                                     | |
|  51 | SetFontPath             | C  | XSetFontPath                                                                           | |
|  52 | GetFontPath             | U  | XGetFontPath                                                                           | |
|  53 | CreatePixmap            | C  | XCreatePixmap, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile           | |
|  54 | FreePixmap              | C  | XFreePixmap                                                                            | |
|  55 | CreateGC                | AC | XCreateGC, XCreateBitmapFromData, XCreatePixmapFromData, XOpenDisplay, XReadBitmapFile | |
|  56 | ChangeGC | AC | XChangeGC, XSetArcMode, XSetBackground, XSetClipMask, XSetClipOrigin, XSetFillRule, XSetFillStyle, XSetFont, XSetForeground, XSetFunction, XSetGraphicsExposures, XSetLineAttributes, XSetPlaneMask, XSetState, XSetStipple, XSetSubwindowMode, XSetTile, XSetTSOrigin | |
|  57 | CopyGC                 | C  | XCopyGC                                                                  | |
|  58 | SetDashes              | C  | XSetDashes                                                               | |
|  59 | SetClipRectangles      | C  | XSetClipRectangles                                                       | |
|  60 | FreeGC                 | C  | XFreeGC, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile   | |
|  61 | ClearArea              | C  | XClearArea, XClearWindow                                                 | |
|  62 | CopyArea               | C  | XCopyArea                                                                | |
|  63 | CopyPlane              | C  | XCopyPlane                                                               | |
|  64 | PolyPoint              | C  | XDrawPoint, XDrawPoints                                                  | |
|  65 | PolyLine               | C  | XDrawLines                                                               | |
|  66 | PolySegment            | C  | XDrawLine, XDrawSegments                                                 | |
|  67 | PolyRectangle          | C  | XDrawRectangle, XDrawRectangles                                          | |
|  68 | PolyArc                | C  | XDrawArc, XDrawArcs                                                      | |
|  69 | FillPoly               | C  | XFillPolygon                                                             | |
|  70 | PolyFillRectangle      | C  | XFillRectangle, XFillRectangles                                          | |
|  71 | PolyFillArc            | C  | XFillArc, XFillArcs                                                      | |
|  72 | PutImage               | C  | XPutImage, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  73 | GetImage               | U  | XGetImage                                                           | |
|  74 | PolyText8              | C  | XDrawString, XDrawText                                              | |
|  75 | PolyText16             | C  | XDrawString16, XDrawText16                                          | |
|  76 | ImageText8             | C  | XDrawImageString                                                    | |
|  77 | ImageText16            | C  | XDrawImageString16                                                  | |
|  78 | CreateColormap         | C  | XCreateColormap                                                     | |
|  79 | FreeColormap           | C  | XFreeColormap                                                       | |
|  80 | CopyColormapAndFree    | C  | XCopyColormapAndFree                                                | |
|  81 | InstallColormap        | C  | XInstallColormap                                                    | |
|  82 | UninstallColormap      | C  | XUninstallColormap                                                  | |
|  83 | ListInstalledColormaps | U  | XListInstalledColormaps                                             | |
|  84 | AllocColor             | U  | XAllocColor                                                         | |
|  85 | AllocNamedColor        | U  | XAllocNamedColor                                                    | |
|  86 | AllocColorCells        | U  | XAllocColorCells                                                    | |
|  87 | AllocColorPlanes       | U  | XAllocColorPlanes                                                   | |
|  88 | FreeColors             | C  | XFreeColors                                                         | |
|  89 | StoreColors            | C  | XStoreColor, XStoreColors                                           | |
|  90 | StoreNamedColor        | C  | XStoreNamedColor                                                    | |
|  91 | QueryColors            | U  | XQueryColor, XQueryColors                                           | |
|  92 | LookupColor            | U  | XLookupColor, XParseColor                                           | |
|  93 | CreateCursor           | C  | XCreatePixmapCursor                                                 | |
|  94 | CreateGlyphCursor      | C  | XCreateFontCursor, XCreateGlyphCursor                               | |
|  95 | FreeCursor             | C  | XFreeCursor                                                         | |
|  96 | RecolorCursor          | C  | XRecolorCursor                                                      | |
|  97 | QueryBestSize          | U  | XQueryBestCursor, XQueryBestSize, XQueryBestStipple, XQueryBestTile | |
|  98 | QueryExtension         | U  | XInitExtension, XQueryExtension                                     | |
|  99 | ListExtensions         | U  | XListExtensions                                                     | |
| 100 | ChangeKeyboardMapping  | C  | XChangeKeyboardMapping                                              | |
| 101 | GetKeyboardMapping     | U  | XGetKeyboardMapping                                                 | |
| 102 | ChangeKeyboardControl  | AC | XAutoRepeatOff, XAutoRepeatOn, XChangeKeyboardControl               | |
| 103 | GetKeyboardControl     | U  | XGetKeyboardControl                                                 | |
| 104 | Bell                   | C  | XBell                                                               | |
| 105 | ChangePointerControl   | C  | XChangePointerControl                                               | |
| 106 | GetPointerControl      | U  | XGetPointerControl                                                  | |
| 107 | SetScreenSaver         | C  | XGetScreenSaver, XSetScreenSaver                                    | |
| 108 | GetScreenSaver         | U  |                                                                     | |
| 109 | ChangeHosts            | C  | XAddHost, XAddHosts, XRemoveHost, XRemoveHosts                      | |
| 110 | ListHosts              | U  | XListHosts                                                          | |
| 111 | SetAccessControl       | C  | XDisableAccessControl, XEnableAccessControl, XSetAccessControl      | |
| 112 | SetCloseDownMode       | C  | XSetCloseDownMode                                                   | |
| 113 | KillClient             | C  | XKillClient                                                         | |
| 114 | RotateProperties       | C  | XRotateBuffers, XRotateWindowProperties                             | |
| 115 | ForceScreenSaver       | C  | XActivateScreenSaver, XForceScreenSaver, XResetScreenSaver          | |
| 116 | SetPointerMapping      | U  | XSetPointerMapping                                                  | |
| 117 | GetPointerMapping      | U  | XGetPointerMapping                                                  | |
| 118 | SetModifierMapping     | U  | XSetModifierMapping                                                 | |
| 119 | GetModifierMapping     | U  | XGetModifierMapping                                                 | |
| 127 | NoOperation            | C  | XNoOp                                                               | |

# References
* [X Window System Protocol](https://www.x.org/releases/X11R7.5/doc/x11proto/proto.pdf)
* [Xlib - C Language X Interface](https://www.x.org/releases/X11R7.6/doc/libX11/specs/libX11/libX11.pdf)
* [xcb/xproto.h](https://xcb.freedesktop.org/manual/xproto_8h_source.html)