# Responsibility 

1. Partition the data so it is evenly distributed
1. 

# Observations 

1. The reports are independent to a large degree from the files. They solely contain some metadata on the files. 
1. After the file have been used by the engines they are never read again: Because we outscoped reprocessing files and the reports does not expose the content of the files. 
1. There does not seem to be any geospecific parameters we can utilize for any entity. Example: A file uploaded in America could very easy create a report that is seen in Europe. 
1. We would like to avoid uploading the same file multiple times
    1. Could be avoided by a query on the reports first? Lesser evil? 

# Conclutions

1. Reports and files sharding does not need to match each other. 
1. It is an advantage that the engines are executed close to the file shard? 
1. Files get outdated very quickly: So sharding based on time of creation could be an advantage and then just let the full shard go to cold storage. 
1. 