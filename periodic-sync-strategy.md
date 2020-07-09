# core problem

It's difficult to detect which tasks have changed, you can only reliably detect which tasks have been removed, and which have been added, since the remote was last seen. So editing a task removes the previous version and adds the new version.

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