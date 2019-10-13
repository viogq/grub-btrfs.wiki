the **problem** with booting into snapshots **is this:**

as long as your fs has not crashed, it is all fine: you can delete snapshots to get back disk space.

but once your fs crashed, and you needed to resnapshot into a R-W snapshot off of which you then booted, trouble times are here:

now you cannot delete those old snapshots anymore, and however many files you delete, you never gain free space, since the old snapshots still reference the now deleted files.

only way out is to RSYNC your current subvol onto another disk then delete the whole BTRFS partition to gain the freed space, then RSYNC back onto the original disk everything. very time consuming ! at least no need to change the UUID since you delete to copy on the intermediate disk eventually.

you still uncrashed/recovered your machine by booting into a recent snapshot, but it comes at a price! Of course, none of those countless chaotic wikis like Arch and Manjaro ever mention this, but rather set you up for failure intentionally.