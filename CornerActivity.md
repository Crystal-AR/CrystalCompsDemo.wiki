Class for activity that finds corners on an image

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| onCreate(Bundle savedInstanceState) | void | Bind imageView and button, create OnClickListener for camera and load photo buttons, create CrystalAr object. |
| onActivityResult(int requestCode, int resultCode, Intent data) | void | Get photo from either camera or library. Call initiateCornerHandler passing the imageview to have the corners drawn on it |
| initiateCornerHandler(ImageView imageView) | void | Start thread to detect corners. This thread is created from the findCornersRunnable passed back from CrystalAR which takes in our cornerHandler and photo |

# Sub Class: cornerHandler

This class extends Handler and handles messages returned from our corner detection thread, updating the UI accordingly. Takes an ImageView to hold our mutableBitmap.

### Constructors
cornerHandler(ImageView imageView)

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| handleMessage(Message message) | void | Handles message returned from corner detection thread, makes the bitmap mutable, draws bitmap on canvas and draws blue dots on each corner found. The corners are returned in the message.obj |

