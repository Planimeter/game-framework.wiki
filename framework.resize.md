## framework.resize( width, height )
Called when the window has been resized

### Arguments
| Param        | Type     | Details              |
| ------------ | -------- | -------------------- |
| width        | `number` | width of the window  |
| height       | `number` | height of the window |

### Usage
```lua
function framework.resize( width, height )
	print( "The window has been resized to " .. width .. "x" .. height .. "." )
end
```
