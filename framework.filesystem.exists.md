## framework.filesystem.exists( filename )
Determine if a file exists in the search path

### Arguments
| Param    | Type     | Details  |
| -------- | -------- | -------- |
| filename | `string` | filename |

### Usage
```lua
if ( framework.filesystem.exists( "conf.lua" ) ) then
	-- ...
end
```

### See also
* [`framework.filesystem.isDirectory()`](framework.filesystem.isDirectory)
* [`framework.filesystem.isFile()`](framework.filesystem.isFile)
