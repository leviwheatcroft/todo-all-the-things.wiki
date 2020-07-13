# core problem

It's difficult to detect which tasks have changed, you can only reliably detect which tasks have been removed, and which have been added, since the remote was last seen. So editing a task removes the previous version and adds the new version.

# the "user can do it" strategy

This is the best fit with todo-all-the-things minimalist approach. When a conflict occurs, you alert the user and show the conflicted tasks. At that time the user can either discard local changes, discard remote changes, or save both.

Notably:

 - conflicted tasks are not identified in the list or in state
 - when a conflict occurs, a dialog is shown, but once a choice is selected and applied todo-all-the-things can not later identify which tasks were involved.

## walkthrough

### RemoteStorage.tasksPatch

remote storage drivers call `tasksPatch` when changes have occurred in the remote which need to be applied locally. This is the best time to detect a conflict.

> dumb remotes with periodic sync of a text file can't detect updated lines, they will report an updated / changed line as the "removal" of the old version, and the "addition" of the new version

You can check for a collision be checking whether "removals" reported by the remote storage driver still exist locally, a task to be removed does not still exist locally, then it has been edited both remotely and locally - a collision.

If the local copy of a remote removal can not be found in the current state, you can re-wind state to find the old local version, then you can use the id of the old local version to find the updated local version.

At this point you've identified all the local & remote versions of conflicted tasks

`tasksPatch` then publishes `tasksConflict` action, with the conflicted tasks in the payload. However, no reducer responds to this action, only the `DialogConflict`

### DialogConflict

Show conflicts


# the "line numbers matter" strategy

It may be possible to rely on line numbers to detect changes, but this may be unreliable when completed tasks are purged as that operation will change line numbers.

Setting aside purge operations, you could use line numbers to detect changes rather than simply additions and removals.

In many cases it would be possible to detect that a purge had occurred by checking whether lines which have changed previously existed elsewhere, but not in all cases. For example:

If the last version of the remote was:
1. a
2. b
3. x c

And the new version of the remote is:
1. a
2. b
3. d

Although, I'm not sure how much of a problem this really is. Suppose you're relying on line numbers to detect "changes" (rather than additions and removals), then the "worst case" is that if task 3. "x c" was edited on one client, while another client purged *and* added task 3. "d", then the first client would show a warning that 3. "x c" was conflicted with 3. "d", when in fact it's not really a conflict.

You can detect that a purge has occurred because the raw value of line 2 in the new version previously existed on line 3.