## framework.graphics.setPerspectiveProjection( fov, aspect, near, far )
Creates a perspective projection matrix

This function inherently manipulates the `"projection"` stack, and does not
require calls to `framework.graphics.push()` or `framework.graphics.pop()`.

### Arguments
| Param  | Type     | Details             |
| ------ | -------- | ------------------- |
| fov    | `number` | field of view       |
| aspect | `number` | aspect ratio        |
| near   | `number` | near clipping plane |
| far    | `number` | far clipping plane  |

### See also
* [`framework.graphics.setOrthographicProjection()`](framework.graphics.setOrthographicProjection)
