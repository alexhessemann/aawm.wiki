# X requests

|  #  | X request    | XCB call                          | Xlib call(s)                       | Remarks |
|-----|--------------|-----------------------------------|------------------------------------|---------|
|  /  | (Connection) |                                   |                                    |         |
|  1  | CreateWindow | xcb_create_window[_aux][_checked] | XCreateSimpleWindow, XCreateWindow |         |
|  2  | ChangeWindowAttributes | xcb_change_window_attributes[_aux][_checked] | XChangeWindowAttributes, XDefineCursor, XSelectInput, XSetWindowBackground, XSetWindowBackgroundPixmap, XSetWindowBorder, XSetWindowBorderPixmap, XSetWindowColormap, XUndefineCursor | |
|  3  | GetWindowAttributes | xcb_get_window_attributes[_unchecked] | XGetWindowAttributes                              | |
|  4  | DestroyWindow       | xcb_destroy_window[_checked]          | XDestroyWindow                                    | |
|  5  | DestroySubwindows   | xcb_destroy_subwindows[_checked]      | XDestroySubwindows                                | |
|  6  | ChangeSaveSet       | xcb_change_save_set[_checked]         | XAddToSaveSet, XChangeSaveSet, XRemoveFromSaveSet | |
|  7  | ReparentWindow      | xcb_reparent_window[_checked]         | XReparentWindow                                   | |
|  8  | MapWindow           | xcb_map_window[_checked]              | XMapRaised, XMapWindow                            | |
|  9  | MapSubwindows       | xcb_map_subwindows[_checked]          | XMapSubwindows                                    | |
|  10 | UnmapWindow         | xcb_unmap_window[_checked]            | XUnmapWindow, XWithdrawWindow                     | |
|  11 | UnmapSubwindows     | xcb_unmap_subwindows[_checked]        | XUnmapSubWindows                                  | |
|  12 | ConfigureWindow | xcb_configure_window[_aux][_checked] | XConfigureWindow, XLowerWindow, XMapRaised, XMoveResizeWindow, XMoveWindow, XRaiseWindow, XReconfigureWMWindow, XResizeWindow, XRestackWindows, XSetWindowBorderWidth | |
|  13 | CirculateWindow | xcb_circulate_window[_checked] | XCirculateSubwindowsDown, XCirculateSubwindowsUp, XCirculateSubwindows | |
|  14 | GetGeometry | xcb_get_geometry[_unchecked] | XGetGeometry, XGetWindowAttributes | |
|  15 | QueryTree   | xcb_query_tree[_unchecked]   | XQueryTree                         | |
|  16 | InternAtom | xcb_intern_atom[_unchecked] | XGetWMColormapWindows, XGetWMProtocols, XIconifyWindow, XInternAtom, XSetWMColormapWindows, XSetWMProtocols | |
|  17 | GetAtomName | xcb_get_atom_name[_unchecked] | XGetAtomName | |
|  18 | ChangeProperty | xcb_change_property[_checked] | XChangeProperty, XSetClassHint, XSetCommand, XSetIconName, XSetIconSizes, XSetNormalHints, XSetRGBColormaps, XSetSizeHints, XSetStandardProperties, XSetTextProperty, XSetTransientForHint, XSetWMClientMachine, XSetWMColormapWindows, XSetWMHints, XSetWMIconName, XSetWMName, XSetWMNormalHints, XSetWMProperties, XSetWMProtocols, XSetWMSizeHints, XSetZoomHints, XStoreBuffer, XStoreBytes, XStoreName | |
|  19 | DeleteProperty | xcb_delete_property[_checked] | XDeleteProperty | |
|  20 | GetProperty | xcb_get_property[_unchecked] | XFetchBytes, XFetchName, XGetClassHint, XGetIconName, XGetIconSizes, XGetNormalHints, XGetRGBColormaps, XGetSizeHints, XGetTextProperty, XGetTransientForHint, XGetWMClientMachine, XGetWMColormapWindows, XGetWMHints, XGetWMIconName, XGetWMName, XGetWMNormalHints, XGetWMProtocols, XGetWMSizeHints, XGetWindowProperty, XGetZoomHints | |
|  21 | ListProperties          | xcb_list_properties[_unchecked]     | XListProperties    | |
|  22 | SetSelectionOwner       | xcb_set_selection_owner[_checked]   | XSetSelectionOwner | |
|  23 | GetSelectionOwner       | xcb_get_selection_owner[_unchecked] | XGetSelectionOwner | |
|  24 | ConvertSelection        | xcb_convert_selection[_checked]     | XConvertSelection  | |
|  25 | SendEvent               | xcb_send_event[_checked] | XIconifyWindow, XReconfigureWMWindow, XSendEvent, XWithdrawWindow | |
|  26 | GrabPointer             | xcb_grab_pointer[_unchecked]             | XGrabPointer                           | |
|  27 | UngrabPointer           | xcb_ungrab_pointeer[_checked]            | XUngrabPointer                         | |
|  28 | GrabButton              | xcb_grab_button[_checked]                | XGrabButton                            | |
|  29 | UngrabButton            | xcb_ungrab_button[_checked]              | XUngrabButton                          | |
|  30 | ChangeActivePointerGrab | xcb_change_active_pointer_grab[_checked] | XChangeActivePointerGrab               | |
|  31 | GrabKeyboard            | xcb_grab_keyboard[_unchecked]            | XGrabKeyboard                          | |
|  32 | UngrabKeyboard          | xcb_ungrab_keyboard[_checked]            | XUngrabKeyboard                        | |
|  33 | GrabKey                 | xcb_grab_key[_checked]                   | XGrabKey                               | |
|  34 | UngrabKey               | xcb_ungrab_key[_checked]                 | XUngrabKey                             | | 
|  35 | AllowEvents             | xcb_allow_events[_checked]               | XAllowEvents                           | |
|  36 | GrabServer              | xcb_grab_server[_checked]                | XGrabServer                            | |
|  37 | UngrabServer            | xcb_ungrab_server[_checked]              | XUngrabServer                          | |
|  38 | QueryPointer            | xcb_query_pointer[_unchecked]            | XQueryPointer                          | |
|  39 | GetMotionEvents         | xcb_get_motion_events[_unchecked]        | XGetMotionEvents                       | |
|  40 | TranslateCoordinates    | xcb_translate_coordinates[_unchecked]    | XTranslateCoordinates                  | |
|  41 | WarpPointer             | xcb_warp_pointer[_checked]               | XWarpPointer                           | |
|  42 | SetInputFocus           | xcb_set_input_focus[_checked]            | XSetInputFocus                         | |
|  43 | GetInputFocus           | xcb_get_input_focus[_unchecked]          | XGetInputFocus, XSync, XSynchronize    | |
|  44 | QueryKeymap             | xcb_query_keymap[_unchecked]             | XQueryKeymap                           | |
|  45 | OpenFont                | xcb_open_font[_checked]                  | XLoadFont, XLoadQueryFont              | |
|  46 | CloseFont               | xcb_close_font[_checked]                 | XFreeFont, XUnloadFont                 | |
|  47 | QueryFont               | xcb_query_font[_unchecked]               | XLoadQueryFont, XQueryFont             | |
|  48 | QueryTextExtents        | xcb_query_text_extents[_unchecked]       | XQueryTextExtents, XQueryTextExtents16 | |
|  49 | ListFonts               | xcb_list_fonts[_unchecked]               | XListFonts                             | |
|  50 | ListFontsWithInfo       | xcb_list_fonts_with_info[_unchecked]     | XListFontsWithInfo                     | |
|  51 | SetFontPath             | xcb_set_font_path[_checked]              | XSetFontPath                           | |
|  52 | GetFontPath             | xcb_get_font_path[_unchecked]            | XGetFontPath                           | |
|  53 | CreatePixmap | xcb_create_pixmap[_checked] | XCreatePixmap, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  54 | FreePixmap   | xcb_free_pixmap[_checked]   | XFreePixmap | |
|  55 | CreateGC     | xcb_create_gc[_aux][_checked] | XCreateGC, XCreateBitmapFromData, XCreatePixmapFromData, XOpenDisplay, XReadBitmapFile | |
|  56 | ChangeGC | xcb_change_gc[_aux][_checked] | XChangeGC, XSetArcMode, XSetBackground, XSetClipMask, XSetClipOrigin, XSetFillRule, XSetFillStyle, XSetFont, XSetForeground, XSetFunction, XSetGraphicsExposures, XSetLineAttributes, XSetPlaneMask, XSetState, XSetStipple, XSetSubwindowMode, XSetTile, XSetTSOrigin | |
|  57 | CopyGC            | xcb_copy_gc[_checked]             | XCopyGC                         | |
|  58 | SetDashes         | xcb_set_dashes[_checked]          | XSetDashes                      | |
|  59 | SetClipRectangles | xcb_set_clip_rectangles[_checked] | XSetClipRectangles              | |
|  60 | FreeGC | xcb_free_gc[_checked] | XFreeGC, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  61 | ClearArea         | xcb_clear_area[_checked]          | XClearArea, XClearWindow        | |
|  62 | CopyArea          | xcb_copy_area[_checked]           | XCopyArea                       | |
|  63 | CopyPlane         | xcb_copy_plane[_checked]          | XCopyPlane                      | |
|  64 | PolyPoint         | xcb_poly_point[_checked]          | XDrawPoint, XDrawPoints         | |
|  65 | PolyLine          | xcb_poly_line[_checked]           | XDrawLines                      | |
|  66 | PolySegment       | xcb_poly_segment[_checked]        | XDrawLine, XDrawSegments        | |
|  67 | PolyRectangle     | xcb_poly_rectangle[_checked]      | XDrawRectangle, XDrawRectangles | |
|  68 | PolyArc           | xcb_poly_arc[_checked]            | XDrawArc, XDrawArcs             | |
|  69 | FillPoly          | xcb_fill_poly[_checked]           | XFillPolygon                    | |
|  70 | PolyFillRectangle | xcb_poly_fill_rectangle[_checked] | XFillRectangle, XFillRectangles | |
|  71 | PolyFillArc       | xcb_poly_fill_arc[_checked]       | XFillArc, XFillArcs             | |
|  72 | PutImage | xcb_put_image[_checked] | XPutImage, XCreateBitmapFromData, XCreatePixmapFromData, XReadBitmapFile | |
|  73 | GetImage               | xcb_get_image[_unchecked]                | XGetImage                             | |
|  74 | PolyText8              | xcb_poly_text_8[_checked]                | XDrawString, XDrawText                | |
|  75 | PolyText16             | xcb_poly_text_16[_checked]               | XDrawString16, XDrawText16            | |
|  76 | ImageText8             | xcb_image_text_8[_checked]               | XDrawImageString                      | |
|  77 | ImageText16            | xcb_image_text_16[_checked]              | XDrawImageString16                    | |
|  78 | CreateColormap         | xcb_create_colormap[_checked]            | XCreateColormap                       | |
|  79 | FreeColormap           | xcb_free_colormap[_checked]              | XFreeColormap                         | |
|  80 | CopyColormapAndFree    | xcb_copy_colormap_and_free[_checked]     | XCopyColormapAndFree                  | |
|  81 | InstallColormap        | xcb_install_colormap[_checked]           | XInstallColormap                      | |
|  82 | UninstallColormap      | xcb_uninstall_colormap[_checked]         | XUninstallColormap                    | |
|  83 | ListInstalledColormaps | xcb_list_installed_colormaps[_unchecked] | XListInstalledColormaps               | |
|  84 | AllocColor             | xcb_alloc_color[_unchecked]              | XAllocColor                           | |
|  85 | AllocNamedColor        | xcb_alloc_named_color[_unchecked]        | XAllocNamedColor                      | |
|  86 | AllocColorCells        | xcb_alloc_color_cells[_unchecked]        | XAllocColorCells                      | |
|  87 | AllocColorPlanes       | xcb_alloc_color_planes[_unchecked]       | XAllocColorPlanes                     | |
|  88 | FreeColors             | xcb_free_colors[_checked]                | XFreeColors                           | |
|  89 | StoreColors            | xcb_store_colors[_checked]               | XStoreColor, XStoreColors             | |
|  90 | StoreNamedColor        | xcb_store_named_color[_checked]          | XStoreNamedColor                      | |
|  91 | QueryColors            | xcb_query_colors[_unchecked]             | XQueryColor, XQueryColors             | |
|  92 | LookupColor            | xcb_lookup_color[_unchecked]             | XLookupColor, XParseColor             | |
|  93 | CreateCursor           | xcb_create_cursor[_checked]              | XCreatePixmapCursor                   | |
|  94 | CreateGlyphCursor      | xcb_create_glyph_cursor[_checked]        | XCreateFontCursor, XCreateGlyphCursor | |
|  95 | FreeCursor             | xcb_free_cursor[_checked]                | XFreeCursor                           | |
|  96 | RecolorCursor          | xcb_recolor_cursor[_checked]             | XRecolorCursor                        | |
|  97 | QueryBestSize | xcb_query_best_size[_unchecked] | XQueryBestCursor, XQueryBestSize, XQueryBestStipple, XQueryBestTile | |
|  98 | QueryExtension        | xcb_query_extension[_unchecked]      | XInitExtension, XQueryExtension | |
|  99 | ListExtensions        | xcb_list_extensions[_unchecked]      | XListExtensions                 | |
| 100 | ChangeKeyboardMapping | xcb_change_keyboard_mapping[checked] | XChangeKeyboardMapping          | |
| 101 | GetKeyboardMapping    | xcb_get_keyboard_mapping[_unchecked] | XGetKeyboardMapping             | |
| 102 | ChangeKeyboardControl | xcb_change_keyboard_control[_aux][_checked] | XAutoRepeatOff, XAutoRepeatOn, XChangeKeyboardControl | |
| 103 | GetKeyboardControl   | xcb_get_keyboard_control[_unchecked] | XGetKeyboardControl                                        | |
| 104 | Bell                 | xcb_bell[_checked]                   | XBell                                                      | |
| 105 | ChangePointerControl | xcb_change_pointer_control[_checked] | XChangePointerControl                                      | |
| 106 | GetPointerControl    | xcb_get_pointer_control[_unchecked]  | XGetPointerControl                                         | |
| 107 | SetScreenSaver       | xcb_set_screen_saver[_checked]       | XGetScreenSaver, XSetScreenSaver                           | |
| 108 | GetScreenSaver       | xcb_get_screen_saver[_unchecked]     |                                                            | |
| 109 | ChangeHosts          | xcb_change_hosts[_checked]           | XAddHost, XAddHosts, XRemoveHost, XRemoveHosts             | |
| 110 | ListHosts            | xcb_list_hosts[_unchecked]           | XListHosts                                                 | |
| 111 | SetAccessControl     | xcb_set_access_control[_checked] | XDisableAccessControl, XEnableAccessControl, XSetAccessControl | |
| 112 | SetCloseDownMode     | xcb_set_close_down_mode[_checked]    | XSetCloseDownMode                                          | |
| 113 | KillClient           | xcb_kill_client[_checked]            | XKillClient                                                | |
| 114 | RotateProperties     | xcb_rotate_properties[_checked]      | XRotateBuffers, XRotateWindowProperties                    | |
| 115 | ForceScreenSaver     | xcb_force_screen_saver[_checked]     | XActivateScreenSaver, XForceScreenSaver, XResetScreenSaver | |
| 116 | SetPointerMapping    | xcb_set_pointer_mapping[_unchecked]  | XSetPointerMapping                                         | |
| 117 | GetPointerMapping    | xcb_get_pointer_mapping[_unchecked]  | XGetPointerMapping                                         | |
| 118 | SetModifierMapping   | xcb_set_modifier_mapping[_unchecked] | XSetModifierMapping                                        | |
| 119 | GetModifierMapping   | xcb_get_modifier_mapping[_unchecked] | XGetModifierMapping                                        | |
| 127 | NoOperation          | xcb_no_operation[_checked]           | XNoOp                                                      | |

# References
* [X Window System Protocol](https://www.x.org/releases/X11R7.5/doc/x11proto/proto.pdf)
* [Xlib - C Language X Interface](https://www.x.org/releases/X11R7.6/doc/libX11/specs/libX11/libX11.pdf)
* [xcb/xproto.h](https://xcb.freedesktop.org/manual/xproto_8h_source.html)