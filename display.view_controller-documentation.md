# class ApplicationView
Abstract class representing all application views handled by ViewController() class.

## ApplicationView(screen)
All views handled by ApplicationView will be displayed on `screen`.

## handle_pygame_event(event)
Abstract method. Implementation should handle any pygame event in a way expected from displayed view.

## refresh()
abstract method. Implementation should update visual content of displayed view.

# class ViewController
Class for handling all application views displayed by application.

## ViewController(screen, initial_view)
All views handled by ViewController will be displayed on `screen` with `initial_view` to be displayed after running application.

## handle_events()
Processes and properly handles all pygame events queued.

#$ refresh()
Refreshes currently displayed view.