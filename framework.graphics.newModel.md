## framework.graphics.newModel( filename )
Loads a model

### Arguments
| Param    | Type     | Details       |
| -------- | -------- | ------------- |
| filename | `string` | model to load |

### Usage
```lua
function framework.load()
	whale = framework.graphics.newModel( "whale.obj" )
end

function framework.draw()
	framework.graphics.draw( whale, 300, 200 )
end
```

### See also
* [`framework.graphics.draw()`](framework.graphics.draw)
