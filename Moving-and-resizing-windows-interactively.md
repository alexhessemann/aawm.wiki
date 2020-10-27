In theory, that operation should be easy: When the user drags the window or a resize handle, you receive `MotionNotify` events, and send corresponding `ConfigureWindow` protocol requests.

In practice, however, the `MotionNotify` events might be sent faster than the X server is able to handle the `ConfigureWindow`requests, especially when resizing the window as the client window might need to be completely redrawn.

To avoid the move/resize operation to be lagging behind the user input, different strategies are available:

  * Reject `MotionNotify` events coming too close after the last one. This strategy is used for example by WindowMaker. It has some drawbacks:
    * When the pointer stops moving, the move/resize operation might have ignored the last event(s) and the state of the window not reflect the current position of the pointer.
    * If the operation causes heavy drawing operations, or happen on a busy display, the operation might still be lagging behind the user input.
  * When we receive a `MotionNotify` event, check if more recent such events are available in the queue, and take action only on the last one. This strategy is used for example by {Black, Flux, Open}box. The problem here is that unlike Xlib, XCB doesn't allow to peek in the event queue. An alternative event queue would be required.