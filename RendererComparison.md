### LWF features and their support in LWF renderers.
|Feature              |Description  |HTML5<br>CSS|HTML5<br>Canvas|HTML5<br>WebGL|Unity<br>DrawMesh|Unity<br>CombinedMesh|
|:--------------------|:------------|:-------:|:----------:|:---------:|:------------:|:----------------:|
| Embedded JavaScript |[like createJS ToolKit](https://github.com/gree/lwf/wiki/Blog-%231)|✓        |✓           |✓          |              |                  |
| Vertex Color        |Color change "%" parts in the details,<br>"+" parts are not supported|         |            |✓          |✓             |✓                 |
| Additive Blending   |movie.blendMode = "add";<br>like Flash SWF Version 8|         |✓           |✓          |              |                  |
| Mask                |movie.blendMode = "erase";<br>movie.blendMode = "layer";<br>like Flash SWF Version 8             |partly supported|✓           |✓          |              |                  |
