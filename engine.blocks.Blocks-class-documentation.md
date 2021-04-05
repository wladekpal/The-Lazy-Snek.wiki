# engine.blocks.Block
Block is an abstract class representing any block that can be placed on engine.field.Field type object.

## Properties
* `field` - an `engine.field.Field` type object that block is placed on.
* `is_alive` - logical value that implicates whether block should be displayed or destroyed after next request of displaying itself on screen.
* `displayed_texture` - `pygame.image` type object that block uses to display itself.
* `displayed_side_length` - side length of displayed_texture

Note: `displayed_texture` and `displayed_side_length` are used to cache informations about last time that
block was displayed on screen. `displayed_texture` is a scaled version of a `pygame.image` object returned by class' static `texture()` method. If new display request demands same side length as the last one (which is most often the case), block's texture won't be scaled again, thus `self_draw()` method will execute much faster.

## constructor
Takes no arguments. Sets `field`, `displayed_texture` and `displayed_side_length` as `None`. Sets `is_alive` as `True`.

## `texture()`
Static and abstract method. Implementation should return squared-size `pygame.image` type object that will be displayed as block representation. Loaded image can be partially transparent.

## `interact_with_snake(snake)`
Static method. Implementation should modify `snake` in a way block's mechanics would interract with snake entering field the block is placed on.
* `snake` - `engine.snake.Snake` type object modified by interraction with block.

## `self_draw(frame, position, side_length)`
Draws texture representing block into `frame`, with the top-left corner placed at `position` and scales the texture side to `side_length`.
* `frame` - `pygame.Surface` type object
* `position` - two integer tuple representing position of displayed block's top-left corner on `frame`
* `side_length` - side length of displayed square-shaped texture


