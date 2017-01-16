## framework.graphics.newImage( filename )
Loads an image

### Arguments
| Param    | Type     | Details.      |
| -------- | -------- | ------------- |
| filename | `string` | image to load |

### Usage
```lua
function framework.load()
	whale = framework.graphics.newImage( "whale.png" )
end

function framework.draw()
	framework.graphics.draw( whale, 300, 200 )
end
```

### See also
* [`framework.graphics.draw()`](framework.graphics.draw)
