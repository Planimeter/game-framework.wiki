## framework.move( x, y )
Called when the window is moved

### Arguments
| Param        | Type     | Details      |
| ------------ | -------- | ------------ |
| x            | `number` | x coordinate |
| y            | `number` | y coordinate |
## framework.visible( visible )
Called when the window is shown or hidden

### Arguments
| Param        | Type      | Details       |
| ------------ | --------- | ------------- |
| visible      | `boolean` | visible state |

### Usage
```lua
function framework.move( x, y )
	print( "The window was moved to (" .. x .. ", " .. y .. ")." )
end
```
