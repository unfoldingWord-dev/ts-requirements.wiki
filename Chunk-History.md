#Undo/Redo

In the review mode of translating a Target Translation there will be an "undo" and "redo" button on each chunk. These buttons will allow a user to navigate forward and backwards in the history of changes they have made in that chunk.

> History mode for a chunk does not check out any commits. It merely retrieves a list of commits made to the file and maintains a cursor that points to the currently viewed commit as the user navigates through history. When needed, the file contents can be read from the commit pointed to by the cursor.

##Constraints
* The "undo" button will only appear when the file history has more than one commit and the user is not viewing the first commit (bottom of tree)
* The "redo" button will only appear when the user is not viewing the HEAD commit (e.g. not at the top of tree).
* When navigating the file history, the translation will be saved to the disk but **not** committed.
* If the user begins editing the chunk while viewing past history (not HEAD) the history cursor should be reset back to HEAD and the history controls updated accordingly. **NOTE:** the chunk should **not** be committed at this time to avoid unnecessary commits. See the following constraint.
* When a user first begins viewing history (they click the undo button and the history cursor moves away from HEAD) their non-committed changes should be committed. (If the file history was cached it will need to be reloaded for easy navigation back to the new HEAD).
* While a user is browsing history the chunk should not be automatically committed by any service such as an auto save/commit service. This will prevent a user from accidentally rolling back changes. At the very least the auto commit timer should be restarted so users will have to leave the history open for awhile.
* When viewing the file history the system should not move away from HEAD by checking out another commit. Instead the system should only read the body of the file from past commits and provide that to the ui for display to the user.