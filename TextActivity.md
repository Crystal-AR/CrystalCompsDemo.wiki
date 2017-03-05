Class for setting up the Text features in the Demo App. 

### Constructors
CornerFinder()

### Properties
| Property | Type | Description |
| :-------------: |:-------------:| :-------------:|
| paint_threshold | int | Threshold for how big the difference in rgb for two pixels need to be in order to paint. |
| corner_threshold | int | Threshold for how far apart two corners need to be in order to be distinct. |

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| onTouchEvent(MotionEvent) | boolean | Tracks the taps on the screen and checks to see if it is within any og the rectangles we have constructed | 
| createURLRect (List<Word>) | void | Draws rectangles around the list of URLs using canvas. |
| createEmailsRect (List<Word>) | void | Draws rectangles around the list of emails using canvas. |
| createPhoneNosRect (List<Word>) | void | Draws rectangles around the list of phone numbers using canvas. |
| replaceWithImg() | void | Creates the words to be replaced and the bitmaps replacing it and call the library function. |
 
