### LWF features and their support in LWF renderers.
|Feature              |Description  |HTML5<br>CSS|HTML5<br>Canvas|HTML5<br>WebGL|HTML5<br>Cocos2d-html5|Unity<br>DrawMesh|Unity<br>CombinedMesh|Cocos2d-x|iOS UIKit|
|:--------------------|:------------|:----------:|:-------------:|:------------:|:--------------------:|:---------------:|:-------------------:|:-------:|:-------:|
| Embedded JavaScript |[like createJS ToolKit](https://github.com/gree/lwf/wiki/Blog-%231)|✓ |✓ |✓ |✓  |                 |                     |         |         |
| Embedded Lua        |Lua scripting|            |               |              |                      |✓                 |✓                    |✓        |✓        |
| Vertex Alpha        |Transparency |✓           |✓              |✓             |✓                     |✓                |✓                    |✓        |✓        |
| Vertex Color        |Color change "%" parts in the details,<br>"+" parts are not supported| | |✓ |✓  |✓                |✓                    |✓        |         |
| Vertex Additional Color|Color change| | |✓ |  |✓                |✓                    |✓        |         |
| Additive Blending   |Blend Mode Add| |✓ |✓ |                   |✓                 |✓                     |✓         |         |
| Mask                |Blend Mode Erase/Layer|partly supported<br>(a rectangle only)|✓ |✓ | | |       |✓(It has some issue)         |         |
