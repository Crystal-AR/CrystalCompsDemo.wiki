Class for activity that finds corners on an image

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| onCreate(Bundle savedInstanceState) | void | Bind imageView and button, create OnClickListener for camera and load photo buttons, create CrystalAr object. |
| onActivityResult(int requestCode, int resultCode, Intent data) | void | Get photo from either camera or library. Call initiateCornerHandler passing the imageview to have the corners drawn on it |
| initiateCornerHandler(ImageView imageView) | void | Start thread to detect corners. This thread is created from the findCornersRunnable passed back from CrystalAR which takes in our cornerHandler and photo |
