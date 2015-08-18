**[Amazon S3](https://aws.amazon.com/s3/)**

_Mimic says:_  
Amazon S3 is one of the things we use. It’s pretty simple to use and works a bit like rsync, so you get incremental backups.

The command line is something like this:

  >  aws s3 sync /home s3://my-s3-bucket --delete

(The --delete option will delete from your s3 bucket anything deleted from /home since the last invocation (otherwise nothing gets deleted from your s3 bucket.))
