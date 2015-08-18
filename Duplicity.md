**[Duplicity](http://duplicity.nongnu.org/)**

"Duplicity backs directories by producing encrypted tar-format volumes and uploading them to a remote or local file server."

_Iceman says:_  
I'm seriously considering [Duplicity  on] Amazon S3, as it looks pretty cheap for what I need and allows setting up of rotation rules.  Duplicity supports in directly, which is nice.  I'm still reading through the S3 docs, but it looks pretty well thought out and supported, and given that it's Amazon, the service is unlikely to go away unexpectedly (which is a slight worry with cloud services).

_Polaris says:_  
I've used Duplicity/Amazon S3 for about 10 years now, with well over 100Gb of data, doing daily/weekly/monthly backups from a handful of servers. Never had a single problem. Servers with cPanel interface automatically, otherwise I have a handful of scripts which simplify things for me. 
