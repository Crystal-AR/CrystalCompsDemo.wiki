Class to add corners on a Bitmap of a table. 

### Constructors
TableView(Context context)  
TableView(Context context, AttributeSet attrs)  
TableView(Context context, AttributeSet attrs, int defStyle)

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| init() | void | Sets up the background color and paint color to draw the dots. |
| onDraw(Canvas) | void | Allows you to draw on Canvas. | 
|drawCorners(IntPair[], int, int) | void | Paints the IntPair coordinates on the Canvas. | 
