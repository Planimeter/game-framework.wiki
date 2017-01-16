## framework.audio.newSource( filename )
Loads a sound

### Arguments
| Param    | Type     | Details.      |
| -------- | -------- | ------------- |
| filename | `string` | path to sound |

### Usage
```lua
function framework.load()
	sound = framework.audio.newSource( "music.ogg" )
	framework.audio.play( sound )
end
```

### See also
* [`framework.audio.play()`](framework.audio.play)