## framework.visible( visible )
Called when the window has been shown or hidden

### Arguments
| Param        | Type      | Details       |
| ------------ | --------- | ------------- |
| visible      | `boolean` | visible state |

### Usage
```lua
function framework.visible( visible )
	if ( visible ) then
		print( "The window has been shown." )
	else
		print( "The window has been hidden." )
	end
end
```
