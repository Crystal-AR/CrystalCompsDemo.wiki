This class extends Handler and handles messages returned from our corner detection thread, updating the UI accordingly. Takes an ImageView to hold our mutableBitmap.

### Constructors
cornerHandler(ImageView imageView)

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| handleMessage(Message message) | void | handles message returned from corner detection thread, makes the bitmap mutable, draws bitmap on canvas and draws blue dots on each corner found. The corners are returned in the message.obj |
