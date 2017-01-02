Welcome to the lgameframework wiki!

# Examples

It’s pretty easy to get started with lgameframework, just check out these code snippets.

## Drawing text

```lua
function framework.draw()
	framework.graphics.print( "Hello World!", 400, 300 )
end
```

## Drawing an image

```lua
function framework.load()
	whale = framework.graphics.newImage( "whale.png" )
end

function framework.draw()
	framework.graphics.draw( whale, 300, 200 )
end
```

## Playing a sound

```lua
function framework.load()
	sound = framework.audio.newSource( "music.ogg" )
	framework.audio.play( sound )
end
```
