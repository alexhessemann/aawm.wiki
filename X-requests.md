# X requests

|  #  | X request | XCB call | Xlib call(s) | Remarks |
|-----|-----------|----------|--------------|---------|
|  /  | (Connection)            | | | |
|  1  | CreateWindow            | | XCreateSimpleWindow, XCreateWindow | |
|  2  | ChangeWindowAttributes  | | XChangeWindowAttributes, XDefineCursor, XSelectInput, XSetWindowBackground, XSetWindowBackgroundPixmap, XSetWindowBorder, XSetWindowBorderPixmap, XSetWindowColormap, XUndefineCursor | |
|  3  | GetWindowAttributes     | | XGetWindowAttributes | |
|  4  | DestroyWindow           | | XDestroyWindow     | |
|  5  | DestroySubwindows       | | XDestroySubwindows | |
|  6  | ChangeSaveSet           | | XAddToSaveSet, XChangeSaveSet, XRemoveFromSaveSet | |
|  7  | ReparentWindow          | | XReparentWindow | |
|  8  | MapWindow               | | XMapRaised, XMapWindow | |
|  9  | MapSubwindows           | | XMapSubwindows         | |
|  10 | UnmapWindow             | | XUnmapWindow, XWithdrawWindow | |
|  11 | UnmapSubwindows         | | XUnmapSubWindows | |
|  12 | ConfigureWindow         | | XConfigureWindow, XLowerWindow, XMapRaised, XMoveResizeWindow, XMoveWindow, XRaiseWindow, XReconfigureWMWindow, XResizeWindow, XRestackWindows, XSetWindowBorderWidth | |
|  13 | CirculateWindow         | | XCirculateSubwindowsDown, XCirculateSubwindowsUp, XCirculateSubwindows | |
|  14 | GetGeometry             | | XGetGeometry, XGetWindowAttributes | |
|  15 | QueryTree               | | XQueryTree | |
|  16 | InternAtom              | | XGetWMColormapWindows, XGetWMProtocols, XIconifyWindow, XInternAtom, XSetWMColormapWindows, XSetWMProtocols | |
|  17 | GetAtomName             | | XGetAtomName | |
|  18 | ChangeProperty          | | XChangeProperty, XSetClassHint, XSetCommand, XSetIconName, XSetIconSizes, XSetNormalHints, XSetRGBColormaps, XSetSizeHints, XSetStandardProperties, XSetTextProperty, XSetTransientForHint, XSetWMClientMachine, XSetWMColormapWindows, XSetWMHints, XSetWMIconName, XSetWMName, XSetWMNormalHints, XSetWMProperties, XSetWMProtocols, XSetWMSizeHints, XSetZoomHints, XStoreBuffer, XStoreBytes, XStoreName | |
|  19 | DeleteProperty          | | XDeleteProperty | |
|  20 | GetProperty             | | XFetchBytes, XFetchName, XGetClassHint, XGetIconName, XGetIconSizes, XGetNormalHints, XGetRGBColormaps, XGetSizeHints, XGetTextProperty, XGetTransientForHint, XGetWMClientMachine, XGetWMColormapWindows, XGetWMHints, XGetWMIconName, XGetWMName, XGetWMNormalHints, XGetWMProtocols, XGetWMSizeHints, XGetWindowProperty, XGetZoomHints | |
|  21 | ListProperties          | | XListProperties | |
|  22 | SetSelectionOwner       | | XSetSelectionOwner | |
|  23 | GetSelectionOwner       | | XGetSelectionOwner | |
|  24 | ConvertSelection        | | XConvertSelection  | |
|  25 | SendEvent               | | XIconifyWindow, XReconfigureWMWindow, XSendEvent, XWithdrawWindow | |
|  26 | GrabPointer             | | XGrabPointer | |
|  27 | UngrabPointer           | | XUngrabPointer | |
|  28 | GrabButton              | | XGrabButton | |
|  29 | UngrabButton            | | XUngrabButton | |
|  30 | ChangeActivePointerGrab | | XChangeActivePointerGrab | |
|  31 | GrabKeyboard | | XGrabKeyboard | |
|  32 | UngrabKeyboard | | XUngrabKeyboard | |
|  33 | GrabKey | | XGrabKey | |
|  34 | UngrabKey | | XUngrabKey | | 
|  35 | AllowEvents | | XAllowEvents | |
|  36 | GrabServer  | | XGrabServer  | |
|  37 | UngrabServer | | XUngrabServer | |
|  38 | QueryPointer | | XQueryPointer | |
|  39 | GetMotionEvents | | XGetMotionEvents | |
|  40 | TranslateCoordinates | | XTranslateCoordinates | |
|  41 | WarpPointer   | | XWarpPointer   | |
|  42 | SetInputFocus | | XSetInputFocus | |
|  43 | GetInputFocus | | XGetInputFocus, XSync, XSynchronize | |
|  44 | QueryKeymap | | XQueryKeymap | |
|  45 | OpenFont  | | XLoadFont, XLoadQueryFont | |
|  46 | CloseFont | | XFreeFont, XUnloadFont    | |
|  47 | QueryFont | | XLoadQueryFont, XQueryFont | |
|  48 | QueryTextExtents | | XQueryTextExtents, XQueryTextExtents16 | |
|  49 | ListFonts | | XListFonts | |
|  50 | ListFontsWithInfo | | XListFontsWithInfo | |
|  51 | SetFontPath | | XSetFontPath | |
|  52 | GetFontPath | | XGetFontPath | |
|  53 | CreatePixmap | | XCreatePixmap, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  54 | FreePixmap | | XFreePixmap | |
|  55 | CreateGC | | XCreateGC, XCreateBitmapFromData, XCreatePixmapFromData, XOpenDisplay, XReadBitmapFile | |
|  56 | ChangeGC | | XChangeGC, XSetArcMode, XSetBackground, XSetClipMask, XSetClipOrigin, XSetFillRule, XSetFillStyle, XSetFont, XSetForeground, XSetFunction, XSetGraphicsExposures, XSetLineAttributes, XSetPlaneMask, XSetState, XSetStipple, XSetSubwindowMode, XSetTile, XSetTSOrigin | |
|  57 | CopyGC | | XCopyGC | |
|  58 | SetDashes         | | XSetDashes | |
|  59 | SetClipRectangles | | XSetClipRectangles | |
|  60 | FreeGC            | | XFreeGC, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  61 | ClearArea         | | XClearArea, XClearWindow        | |
|  62 | CopyArea          | | XCopyArea                       | |
|  63 | CopyPlane         | | XCopyPlane                      | |
|  64 | PolyPoint         | | XDrawPoint, XDrawPoints         | |
|  65 | PolyLine          | | XDrawLines                      | |
|  66 | PolySegment       | | XDrawLine, XDrawSegments        | |
|  67 | PolyRectangle     | | XDrawRectangle, XDrawRectangles | |
|  68 | PolyArc           | | XDrawArc, XDrawArcs             | |
|  69 | FillPoly          | | XFillPolygon                    | |
|  70 | PolyFillRectangle | | XFillRectangle, XFillRectangles | |
|  71 | PolyFillArc       | | XFillArc, XFillArcs             | |
|  72 | PutImage    | | XPutImage, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  73 | GetImage    | | XGetImage                  | |
|  74 | PolyText8   | | XDrawString, XDrawText     | |
|  75 | PolyText16  | | XDrawString16, XDrawText16 | |
|  76 | ImageText8  | | XDrawImageString           | |
|  77 | ImageText16 | | XDrawImageString16         | |
|  78 | CreateColormap      | | XCreateColormap      | |
|  79 | FreeColormap        | | XFreeColormap        | |
|  80 | CopyColormapAndFree | | XCopyColormapAndFree | |
|  81 | InstallColormap     | | XInstallColormap     | |
|  82 | UninstallColormap   | | XUninstallColormap   | |
|  83 | ListInstalledColormaps | | XListInstalledColormaps | |
|  84 | AllocColor       | | XAllocColor       | |
|  85 | AllocNamedColor  | | XAllocNamedColor  | |
|  86 | AllocColorCells  | | XAllocColorCells  | |
|  87 | AllocColorPlanes | | XAllocColorPlanes | |
|  88 | FreeColors       | | XFreeColors       | |
|  89 | StoreColors      | | XStoreColor, XStoreColors | |
|  90 | StoreNamedColor  | | XStoreNamedColor | |
|  91 | QueryColors       | | XQueryColor, XQueryColors             | |
|  92 | LookupColor       | | XLookupColor, XParseColor             | |
|  93 | CreateCursor      | | XCreatePixmapCursor                   | |
|  94 | CreateGlyphCursor | | XCreateFontCursor, XCreateGlyphCursor | |
|  95 | FreeCursor        | | XFreeCursor                           | |
|  96 | RecolorCursor     | | XRecolorCursor | |
|  97 | QueryBestSize         | | XQueryBestCursor, XQueryBestSize, XQueryBestStipple, XQueryBestTile | |
|  98 | QueryExtension        | | XInitExtension, XQueryExtension | |
|  99 | ListExtensions        | | XListExtensions        | |
| 100 | ChangeKeyboardMapping | | XChangeKeyboardMapping | |
| 101 | GetKeyboardMapping    | | XGetKeyboardMapping    | |
| 102 | ChangeKeyboardControl | | XAutoRepeatOff, XAutoRepeatOn, XChangeKeyboardControl | |
| 103 | GetKeyboardControl    | | XGetKeyboardControl | |
| 104 | Bell | | XBell | |
| 105 | ChangePointerControl | | XChangePointerControl | |
| 106 | GetPointerControl    | | XGetPointerControl    | |
| 107 | SetScreenSaver | | XGetScreenSaver, XSetScreenSaver | |
| 108 | GetScreenSaver
| 109 | ChangeHosts | | XAddHost, XAddHosts, XRemoveHost, XRemoveHosts | |
| 110 | ListHosts   | | XListHosts | |
| 111 | SetAccessControl | | XDisableAccessControl, XEnableAccessControl, XSetAccessControl | |
| 112 | SetCloseDownMode | | XSetCloseDownMode | |
| 113 | KillClient | | XKillClient | |
| 114 | RotateProperties | | XRotateBuffers, XRotateWindowProperties | |
| 115 | ForceScreenSaver | | XActivateScreenSaver, XForceScreenSaver, XResetScreenSaver | |
| 116 | SetPointerMapping  | | XSetPointerMapping  | |
| 117 | GetPointerMapping  | | XGetPointerMapping  | |
| 118 | SetModifierMapping | | XSetModifierMapping | |
| 119 | GetModifierMapping | | XGetModifierMapping | |
| 127 | NoOperation        | | XNoOp               | |

# References
[X Window System Protocol](https://www.x.org/releases/X11R7.5/doc/x11proto/proto.pdf)
[Xlib - C Language X Interface](https://www.x.org/releases/X11R7.6/doc/libX11/specs/libX11/libX11.pdf)