## framework.audio.play( source )
Plays a sound

### Arguments
| Param  | Type    | Details.      |
| ------ | ------- | ------------- |
| source | `sound` | sound to play |

### Usage
```lua
function framework.load()
	sound = framework.audio.newSource( "music.ogg" )
	framework.audio.play( sound )
end
```

### See also
* [`framework.audio.newSource()`](framework.audio.newSource)
