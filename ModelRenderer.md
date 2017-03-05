Class for handling rendering of models extending RajawaliRenderer

### Constructors
ModelRenderer(Context context)

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| initScene() | void | Creates a directional light. |
| renderModel(Integer modelID, Integer texture, String type) | void |  Clear lights, creates material and adds texture to model. Parses .obj files and sets material of model. Adds model to scene. |
| setPosition(Double x, Double y, Double z) | void | Sets model's position relative to virtual world's coordinates. |
| onRender(final long elapsedTime, final double deltaTime) |void | Rotates object |