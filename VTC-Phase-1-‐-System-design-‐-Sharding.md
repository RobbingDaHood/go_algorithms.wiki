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

1. There are no indication that age will change load on different reports. 
1. It does not seem like we will have any range queries on the files/reports. (At least not in phase 1)

So here we can pick a subset of the SHA256/ID of the file. 

Can use something like: 
```
sh.shardCollection("myDatabase.newCollection", { hashSubsetKey: 1 });
``` 

If we put the subset of the hash in a separate key on the documents, then we can live change the subset and documents will be distributed in the new shards. 

## Good starting point 

I did not find any best practice on size of shards in bytes. ChatGPT stated that 100 GB to several TB were a good rule of thumb, but I could not find or get it to give me a resource confirming this. I can still leave it as a unknown and have a formular for how long the subset of the SHA256 should be. 

1. If we define the length as the length in hexidecimal representation of the SHA, then is the length is X then I will get: 16^X shards. 
1. If we expect 500 TB pr. day on average
1. If we want shards for a years time 
1. If each shard at maximum should get to 1 TB
1. Then we would use a subset of length:  `500 * 365 / 16^X = 1 => log(500 * 365) / log(16) = 4.369` 
    1. Sanity check: 
        1. `500 * 365 / 16^4 = 2.784` 
        1. `500 * 365 / 16^5 = 0.174` 
1. So likely 5 is likely a bit safer than 4. 

## If we expand the length
Then the old cluster would grow stale, because their sharding keys are not relevant anymore. If this becomes an issue then we could slowly migrate from them to the new shards. There will be 16 times more shards to pick from. 

## Maybe user binary instead of hexidecimal

Maybe we should just use the bit representation of the hash, because increasing the shard number with a factor of 16 could be to big a jump. With binary it would be just a factor of two. 

## Related to this is replica sets 

After initial setup there will be quite few writes compared to reads. So there will be a benefit in a Primary/Secondary node setup. 

Have uneven number of nodes in the replica cluster, to ensure that it is always possible to get a majority vote. 

Else go through the long list of best practice for a replica set. 