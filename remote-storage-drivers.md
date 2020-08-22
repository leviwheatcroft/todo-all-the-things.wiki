/**
 * driver complex operations
 *
 * ## lists deleted locally
 * - set list[listId].deleted in state
 * - driver: mergeFromRemote as normal
 * - driver: writeToRemote must remove deleted lists
 * - driver: call listsRemoveDeleted
 *
 * ## lists deleted remotely
 * - driver: mergeFromRemote detects deleted list
 * - driver: call listsRemoveFromState
 */