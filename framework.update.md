## framework.update( dt )
Called each frame to update the game

If the `framework.timer` module is not loaded, this callback is called with a
`dt` of `0`.

### Arguments
| Param | Type     | Details                  |
| ----- | -------- | ------------------------ |
| dt    | `number` | time since the last call |

### Usage
```lua
function framework.update( dt )
end
```
