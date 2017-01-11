## framework.mousefocus( focus )
Called when the window has gained or lost mouse focus

### Arguments
| Param | Type      | Details     |
| ----- | --------- | ----------- |
| focus | `boolean` | focus state |

### Usage
```lua
function framework.mousefocus( focus )
	if ( focus ) then
		print( "The window has gained mouse focus." )
	else
		print( "The window has lost mouse focus." )
	end
end
```
