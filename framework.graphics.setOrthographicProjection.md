## framework.graphics.setOrthographicProjection( width, height )
Creates an orthographic projection matrix

This function inherently manipulates the `"projection"` stack, and does not require calls to `framework.graphics.push()` or `framework.graphics.pop()`.

### Arguments
| Param  | Type     | Details                          |
| ------ | -------- | -------------------------------- |
| width  | `number` | right vertical clipping plane    |
| height | `number` | bottom horizontal clipping plane |

### See also
* [`framework.graphics.setPerspectiveProjection()`](framework.graphics.setPerspectiveProjection)
