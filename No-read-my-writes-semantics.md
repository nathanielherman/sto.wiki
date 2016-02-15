## Before:

write-then-read:
* read gets pre-transaction value
* aborts (and will never finish) if you try to read your own insert.

insert-then-any write: abort, will never finish.

delete-then-put: put will return successful at transaction time, but the final result will be a delete (incorrect).

delete-then-delete: both deletes would claim to be successful at transaction time; second remove would probably assert fail at commit time, or if asserts were disabled it'd be fine

put-then-delete: same behavior as rmw (element would be removed)

set-then-set: same behavior as rmw (last set() wins)

## After:
write-then-read doesn't change at all

insert-then-put: should work the same as rmw (second put() overrides the insert). This is because validityCheck() doesn't have an #if READ_MY_WRITES so it always asks about an insert being present.

insert-then-delete: abort (we use custom logic for deletes rather than calling validityCheck()...)

delete-then-put: same as before (final result is a delete)

delete-then-delete: same as before (assert fail or work okay if asserts are disabled)

put-then-delete: still same as rmw

set-then-set: still same as rmw