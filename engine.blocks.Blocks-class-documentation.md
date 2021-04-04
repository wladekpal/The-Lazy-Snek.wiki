Block is an abstract class representing any block that can be placed on engine.field.Field type object.

## Properties
* `field` - an `engine.field.Field` type object that block is placed on. Initially `None`.
* `is_alive` - logical value that implicates whether block should be displayed or destroyed after next request of displaying itself on screen.
* `displayed_texture` - `pygame.image` type object that block uses to display itself.
* `displayed_side_length` - side length of displayed_texture

Note: `displayed_texture` and `displayed_side_length` are used to cache informations about last time that
block was displayed on screen. `displayed_texture` is a scaled version of a `pygame.image` object returned by class' static `texture()` method. If new display request demands same side length as the last one (which is most often the case), block's texture won't be scaled agan, thus `self_draw()` method will execute much faster.