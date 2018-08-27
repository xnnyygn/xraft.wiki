When starts node with file log, some files will be created under data directory.

* node.bin
* log-0
* log-0/entries.bin
* log-0/entries.idx
* log-xxx/service.ss

`node.bin` is the file containing node state, for example, current term and id of node voted for.

`log-0` is called `log generation` in xraft, and entries.xxx consists of log entries.

When service generates snapshot, a new log generation will be created and a file named `service.ss` will be saved under the new log generation.

**For who wants to know more about data files in xraft**

Log generation is a directory with `lastIndex` of snapshot in name. Specially, `log-0` is the first log generation without snapshot.

Log generation will be created when service generate snapshot. Normally, snapshots will same last index is impossible so log generation is unique by its name.

During generating or installing snapshot from leader, a directory named `generating` and `installing` may be found under data directory. This directory will be renamed to a new log generation after generating or installing.

When node starts, the log generation with largest last index will be used as log storage.

Until now, old log generations will not be deleted. Administrator could use cron job to delete old log generations. _Remember to keep at least 3 log generations for recovery._

