# Requirements

The performance of the system is dependent on how much hardware we want to use and how much idling of ressources we are willing to accept.  

# Considerations of each "pod"

1. Estimated resource use pr. pod 
    1. The file server and engines would require much more memory and CPU time than the read data pods. 
1. Spinup time 
    1. Could imagine some of the engines having a relative long spinuptime, becuase they depend on a full blown OS to spin up too. 
1. Scaling triggers 
    1. CPU and Memory usage is likely fine for them all. 
    1. MinIO and mongodb also requires disk. 
1. Cost Considerations
    1. Outscoped here but tuneable. Any limit have a risk of degrading the user experience. 
1. Cooldown Period
    1. If cost is outscaled then we never need to cool down :D  
1. Health Monitoring

All of the above need to be tested. 

# Minio

Claims to be designed for horizontal scaling. 

Add more nodes to the distributed cluster when needed. 

Need persisted volumes and total ownership of those. 

# Mongodb 

1. Horizontal scaling with shards
1. Vertical scaling with replicas 

# Pulsar 

There are many elements to the pulsar setup:
1. Brokers
   1. Horizontal scaling: Add more broker nodes 
   1. Trigger conditions: High CPU and memory, high latency to clients. 
1. Bookkeeper
   1. Horizontal scaling: Add more bookie nodes 
   1. Configure data replication 
   1. Trigger: Disk utilization, replication lag
1. Zookeeper 
   1. Remember to keep these uneven in number
   1. Remember to distribute these across regions to avoid network partitioning. 
   1. Trigger conditions: High CPU and memory, high latency to brokers, often in read only mode. 

