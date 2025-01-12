# Observations 

1. The reports are independent to a large degree from the files. They solely contain some metadata on the files. 
1. After the file have been used by the engines they are never read again: Because we outscoped reprocessing files and the reports does not expose the content of the files. 
1. There does not seem to be any geospecific parameters we can utilize for any entity. Example: A file uploaded in America could very easy create a report that is seen in Europe. 
1. We would like to avoid uploading the same file multiple times
1. When we have the SHA of the file then we can query the reports to see if we have the file already. 
1. It is an advantage that the engines are executed close to the file shard: If they need to fetch the file from there. 

# Choice: It is not a requirement that files are on hot storage all over the world

As long as we can query `GET /files/{id}` in the whole world so we can ensure not uploading duplicates, then after the engine is done with the files it could be put in cold storage. 

Even if we do not do this, then there is still very little coupling between files and reports. 

# Sharding file storage 

## Is MinIO's Distributed Mode sufficient? 

I could not find any recommendation about "Distributed mode" were sufficient. 

There is a small management overhead in maintaining a manual sharding beside this, so performance testing is likely needed. 

Just don't list objects in the bucket without pagination :D 

## Bucket sharding 

If we pick a subset of the SHA256 of the file then we should ensure a even distribution and we are able to identify the bucket solely using the id/sha of the file. 

If there is cold and hot storage, then it could be an advantage to move full buckets to cold storage: But sharding on the ID would not allow that. If we then shard based on time of upload, then we cannot find the shard solely from the id of the file: But need to rely on metadata on the file. Which is possible, but a risk. 

# Sharding report storage 