Class for setting up the Text features in the Demo App. 

### Constructors
CornerFinder()

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| onCreate(Bundle) | void | Creates the main interface and sets up the buttons and checkboxes. |
| onActivityResult(int, int, Intent) | void | Creates and sets permission to initiate clicking a photo or loading a photo. |
| onCheckboxClicked(View) | void | Calls the appropriate functions once a checkbox is checked. | 
| onTouchEvent(MotionEvent) | boolean | Tracks the taps on the screen and checks to see if it is within any of the rectangles we have constructed. | 
| createURLRect (List<Word>) | void | Draws rectangles around the list of URLs using canvas. |
| createEmailsRect (List<Word>) | void | Draws rectangles around the list of emails using canvas. |
| createPhoneNosRect (List<Word>) | void | Draws rectangles around the list of phone numbers using canvas. |
| replaceWithImg() | void | Creates the words to be replaced and the bitmaps replacing it and call the library function. |
 
