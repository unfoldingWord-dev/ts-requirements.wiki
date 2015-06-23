The Navigator maintains the navigational history and is the primary method of navigation within the application.
Navigational events will be triggered which may be handled by UI components in a loosely coupled manner. The result is a framework agnostic of UI implementation.

> [Interface](https://github.com/unfoldingWord-dev/ts-requirements/wiki/Module-Interfaces#tsnavigator)

##Track History
The navigator should maintain the history of navigation commands in the same way that a browser maintains browsing history for the back button.

##UI Interface/Hooks
The navigator must provide a loosely coupled interface that allows ui components to respond to events in the navigator.

##History Navigation
The navigator must provide the ability to navigate backwards and forwards in it's navigational history.

##Commands
The navigator must provide a set of commands for changing the navigation state for at least the following states:
* open project
* open chapter
* open frame
* open resources (to default view)
* open resources to translation notes
* open resources to key terms
* open resources to specific key term

The navigator must also be able to support navigation to different areas of the app such as:
* settings
* sharing
* server library

##Meta data
In addition to maintaining historical navigation state the navigator should also allow a minimal amount of meta data to be bound to a particular record in the navigation history. This will allow certain states to record additional details to more accurately recreate the UI upon returning to the state.

For example: The user may have scrolled halfway down the current frame before navigating away. When they navigate back to the frame the scroll position can be retrieved from the saved state.
