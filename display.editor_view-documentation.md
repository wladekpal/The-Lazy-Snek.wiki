# EditorView
Class representing view of level creator. Inherits from ApplicationView
## Properties
* dimensions - two-elemments (width, height) tuple representing dimensions of created level board.
* name - created level name
* author - craeted level author
* editor_container - `engine.editor_container.EditorContainer` class object representing wrapper for created level in level editor
* frames - frames that editor view is divided into as logical parts
## EditorView(screen, level_data).
Creates editor view for new level to create. `level_data` is 4-elements tuple of values (board_width, board_height, level_name, level_author) which are used to initialize level template.