# Extension support on Debian 10 'Buster' (X.org v1.20.4)

## Xnest & Xephyr & X
  * [BIG-REQUESTS](https://www.x.org/releases/X11R7.7/doc/bigreqsproto/bigreq.html)
  * [DAMAGE](https://www.x.org/releases/X11R7.7/doc/damageproto/damageproto.txt)
  * [DOUBLE-BUFFER (1.0)](https://www.x.org/releases/X11R7.7/doc/xextproto/dbe.html)
  * [Generic Event Extension](https://www.x.org/releases/X11R7.7/doc/xextproto/geproto.html)
  * [MIT-SCREEN-SAVER](https://www.x.org/releases/X11R7.7/doc/scrnsaverproto/saver.html)
  * [Present](https://cgit.freedesktop.org/xorg/proto/presentproto/tree/presentproto.txt)
  * [RECORD (1.13)](https://www.x.org/releases/X11R7.7/doc/recordproto/record.html)
  * [SECURITY](https://www.x.org/releases/X11R7.7/doc/xextproto/security.html)
  * [SHAPE (1.1)](https://www.x.org/releases/X11R7.7/doc/xextproto/shape.html)
  * [SYNC (3.1)](https://www.x.org/releases/X11R7.7/doc/xextproto/sync.html)
  * [X-Resource](https://www.x.org/releases/X11R7.7/doc/resourceproto/resproto.txt)
  * [XC-MISC](https://www.x.org/releases/X11R7.7/doc/xcmiscproto/xc-misc.html)
  * [XFIXES](https://www.x.org/releases/X11R7.7/doc/fixesproto/fixesproto.txt)
  * [XInputExtension (2.3)](https://cgit.freedesktop.org/xorg/proto/inputproto/tree/specs/XI2proto.txt)
  * [XKEYBOARD (1.0)](https://www.x.org/releases/X11R7.7/doc/kbproto/xkbproto.html)
  * [XTEST (2.2)](https://www.x.org/releases/X11R7.7/doc/xextproto/xtest.html)
  * [XVideo](https://www.x.org/releases/X11R7.7/doc/videoproto/xv-protocol-v2.txt)

## Xephyr & X
  * [Composite (0.4)](https://www.x.org/releases/X11R7.7/doc/compositeproto/compositeproto.txt)
  * [GLX](https://www.khronos.org/registry/OpenGL/specs/gl/glx1.4.pdf)
  * MIT-SHM (1.2) ([1.0](https://www.x.org/releases/X11R7.7/doc/xextproto/shm.html))
  * [RANDR](https://www.x.org/releases/X11R7.7/doc/randrproto/randrproto.txt)
  * [RENDER (0.11)](https://www.x.org/releases/X11R7.7/doc/renderproto/renderproto.txt)
  * XINERAMA (1.1)

## X
  * [DPMS](https://www.x.org/releases/X11R7.7/doc/xextproto/dpms.html)
  * [DRI2](https://www.x.org/releases/X11R7.7/doc/dri2proto/dri2proto.txt)
  * [DRI3](https://cgit.freedesktop.org/xorg/proto/dri3proto/tree/dri3proto.txt)
  * XFree86-DGA (2.0) 
  * XFree86-VidModeExtension (2.2)
  * [XVideo-MotionCompensation](https://gitlab.freedesktop.org/xorg/lib/libxvmc/-/blob/master/XvMC_API.txt)

## Not supported
  * [Extended Visual Information Extension](https://www.x.org/releases/X11R7.7/doc/xextproto/evi.html)
  * Distributed Multihead X

## Options

| Option | backing-store | save-unders
|--------|---------------|------------
| Xnest  | NO            | NO
| Xephyr | WHEN MAPPED   | NO
| X      | WHEN MAPPED   | NO