## framework.focus( focus )
Called when the window has gained or lost keyboard focus

### Arguments
| Param | Type      | Details     |
| ----- | --------- | ----------- |
| focus | `boolean` | focus state |

### Usage
```lua
function framework.focus( focus )
	if ( focus ) then
		print( "The window has gained keyboard focus." )
	else
		print( "The window has lost keyboard focus." )
	end
end
```
