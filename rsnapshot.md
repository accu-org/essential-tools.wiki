**[rsnapshot](http://rsnapshot.org/)**

"rsnapshot is a filesystem snapshot utility based on rsync. rsnapshot makes it easy to make periodic snapshots of local machines, and remote machines over ssh."

_Phoenix says:_  
I use rsnapshot to back up my Linux box.  It does proper incremental backups.  I have it set up to keep 7 daily backups, 5 weekly backups and 6 monthly backups.  Rsnapshot uses a combination of rsync and GNU cp's hard links to use the lowest bandwidth and the smallest disk space.  I either run it from cron or on-demand when I shut the machine down (it's a workstation, not a server).  Rsync can copy over the wire and can use compression; GNU cp uses hard links to avoid storing unchanged files.

_Changeling says:_  
I am another heavy rsnapshot user. I use it to backup around a dozen systems, both local more remote. Admittedly I am using a linux machine for the storage, and not a cloud repository. Each machine is configured independently for which directories are backed up, and the step grouping with age. Typically I have seven daily, four weekly, and three monthly iterations. Since rsnapshot is designed to use hard links for unchanged files, it is reasonably compact. There should only be one copy of any unique path/file.

Caveats: to use rsnapshot you really need to run it (and the underlying rsync) on the storage system. The initial backup, and large incremental changes are going to be bandwidth restricted. I work in a university environment and I have gigabit connections.

You need to plan your cron tasks with an eye to the amount of work each process requires to keep the bandwidth under control. Processor load is not that high.

It is not going to work with pure cloud storage. A cloud server, yes. bear in mind that rsnapshot does not encrypt the backup.
