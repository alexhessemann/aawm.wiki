# X requests

|  #  | X request | XCB call | Xlib call(s) | Remarks |
|-----|-----------|----------|--------------|---------|
|  /  | (Connection) |
|  1  | CreateWindow | | XCreateSimpleWindow, XCreateWindow | |
|  2  | ChangeWindowAttributes | | XChangeWindowAttributes, XDefineCursor, XSelectInput, XSetWindowBackground, XSetWindowBackgroundPixmap, XSetWindowBorder, XSetWindowBorderPixmap, XSetWindowColormap, XUndefineCursor | |
|  3  | GetWindowAttributes
|  4  | DestroyWindow     | | XDestroyWindow     | |
|  5  | DestroySubwindows | | XDestroySubwindows | |
|  6  | ChangeSaveSet | | XAddToSaveSet, XChangeSaveSet, XRemoveFromSaveSet | |
|  7  | ReparentWindow
|  8  | MapWindow
|  9  | MapSubwindows
|  10 | UnmapWindow
|  11 | UnmapSubwindows
|  12 | ConfigureWindow | | XConfigureWindow, XLowerWindow, XMapRaised, XMoveResizeWindow, XMoveWindow, XRaiseWindow, XReconfigureWMWindow, XResizeWindow, XRestackWindows, XSetWindowBorderWidth | |
|  13 | CirculateWindow | | XCirculateSubwindowsDown, XCirculateSubwindowsUp, XCirculateSubwindows | |
|  14 | GetGeometry | | XGetGeometry, XGetWindowAttributes | |
|  15 | QueryTree
|  16 | InternAtom
|  17 | GetAtomName | | XGetAtomName | |
|  18 | ChangeProperty | | XChangeProperty, XSetClassHint, XSetCommand, XSetIconName, XSetIconSizes, XSetNormalHints, XSetRGBColormaps, XSetSizeHints, XSetStandardProperties, XSetTextProperty, XSetTransientForHint, XSetWMClientMachine, XSetWMColormapWindows, XSetWMHints, XSetWMIconName, XSetWMName, XSetWMNormalHints, XSetWMProperties, XSetWMProtocols, XSetWMSizeHints, XSetZoomHints, XStoreBuffer, XStoreBytes, XStoreName | |
|  19 | DeleteProperty | | XDeleteProperty | |
|  20 | GetProperty | | XFetchBytes, XFetchName, XGetClassHint, XGetIconName, XGetIconSizes, XGetNormalHints, XGetRGBColormaps, XGetSizeHints, XGetTextProperty, XGetTransientForHint, XGetWMClientMachine, XGetWMColormapWindows, XGetWMHints, XGetWMIconName, XGetWMName, XGetWMNormalHints, XGetWMProtocols, XGetWMSizeHints, XGetWindowProperty, XGetZoomHints | |
|  21 | ListProperties
|  22 | SetSelectionOwner
|  23 | GetSelectionOwner
|  24 | ConvertSelection | | XConvertSelection | |
|  25 | SendEvent
|  26 | GrabPointer
|  27 | UngrabPointer
|  28 | GrabButton
|  29 | UngrabButton
|  30 | ChangeActivePointerGrab | | XChangeActivePointerGrab
|  31 | GrabKeyboard
|  32 | UngrabKeyboard
|  33 | GrabKey
|  34 | UngrabKey
|  35 | AllowEvents | | XAllowEvents
|  36 | GrabServer
|  37 | UngrabServer
|  38 | QueryPointer
|  39 | GetMotionEvents | | XGetMotionEvents | |
|  40 | TranslateCoordinates
|  41 | WarpPointer
|  42 | SetInputFocus
|  43 | GetInputFocus | | XGetInputFocus, XSync, XSynchronize | |
|  44 | QueryKeymap
|  45 | OpenFont
|  46 | CloseFont | | XFreeFont, XUnloadFont | |
|  47 | QueryFont
|  48 | QueryTextExtents
|  49 | ListFonts
|  50 | ListFontsWithInfo
|  51 | SetFontPath
|  52 | GetFontPath | | XGetFontPath | |
|  53 | CreatePixmap | | XCreatePixmap, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  54 | FreePixmap | | XFreePixmap | |
|  55 | CreateGC | | XCreateGC, XCreateBitmapFromData, XCreatePixmapFromData, XOpenDisplay, XReadBitmapFile | |
|  56 | ChangeGC | | XChangeGC, XSetArcMode, XSetBackground, XSetClipMask, XSetClipOrigin, XSetFillRule, XSetFillStyle, XSetFont, XSetForeground, XSetFunction, XSetGraphicsExposures, XSetLineAttributes, XSetPlaneMask, XSetState, XSetStipple, XSetSubwindowMode, XSetTile, XSetTSOrigin |
|  57 | CopyGC | | XCopyGC | |
|  58 | SetDashes
|  59 | SetClipRectangles
|  60 | FreeGC    | | XFreeGC, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  61 | ClearArea | | XClearArea, XClearWindow | |
|  62 | CopyArea  | | XCopyArea                | |
|  63 | CopyPlane | | XCopyPlane               | |
|  64 | PolyPoint
|  65 | PolyLine
|  66 | PolySegment
|  67 | PolyRectangle
|  68 | PolyArc
|  69 | FillPoly | | XFillPolygon | |
|  70 | PolyFillRectangle
|  71 | PolyFillArc
|  72 | PutImage
|  73 | GetImage | | XGetImage | |
|  74 | PolyText8
|  75 | PolyText16
|  76 | ImageText8
|  77 | ImageText16
|  78 | CreateColormap      | | XCreateColormap | |
|  79 | FreeColormap        | | XFreeColormap        | |
|  80 | CopyColormapAndFree | | XCopyColormapAndFree | |
|  81 | InstallColormap
|  82 | UninstallColormap
|  83 | ListInstalledColormaps
|  84 | AllocColor       | | XAllocColor       | |
|  85 | AllocNamedColor  | | XAllocNamedColor  | |
|  86 | AllocColorCells  | | XAllocColorCells  | |
|  87 | AllocColorPlanes | | XAllocColorPlanes | |
|  88 | FreeColors       | | XFreeColors       | |
|  89 | StoreColors
|  90 | StoreNamedColor
|  91 | QueryColors
|  92 | LookupColor
|  93 | CreateCursor      | | XCreatePixmapCursor                   | |
|  94 | CreateGlyphCursor | | XCreateFontCursor, XCreateGlyphCursor | |
|  95 | FreeCursor        | | XFreeCursor                           | |
|  96 | RecolorCursor
|  97 | QueryBestSize
|  98 | QueryExtension
|  99 | ListExtensions
| 100 | ChangeKeyboardMapping | | XChangeKeyboardMapping | |
| 101 | GetKeyboardMapping    | | XGetKeyboardMapping    | |
| 102 | ChangeKeyboardControl | | XAutoRepeatOff, XAutoRepeatOn, XChangeKeyboardControl | |
| 103 | GetKeyboardControl    | | XGetKeyboardControl | |
| 104 | Bell | | XBell
| 105 | ChangePointerControl | | XChangePointerControl | |
| 106 | GetPointerControl    | | XGetPointerControl    | |
| 107 | SetScreenSaver
| 108 | GetScreenSaver
| 109 | ChangeHosts | | XAddHost, XAddHosts, XRemoveHost, XRemoveHosts | |
| 110 | ListHosts
| 111 | SetAccessControl
| 112 | SetCloseDownMode
| 113 | KillClient
| 114 | RotateProperties
| 115 | ForceScreenSaver | | XActivateScreenSaver, XForceScreenSaver, XResetScreenSaver | |
| 116 | SetPointerMapping
| 117 | GetPointerMapping | | XGetPointerMapping | |
| 118 | SetModifierMapping
| 119 | GetModifierMapping | | XGetModifierMapping | |
| 127 | NoOperation