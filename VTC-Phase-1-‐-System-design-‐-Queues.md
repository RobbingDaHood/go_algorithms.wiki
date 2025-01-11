# Requirements

## FileReadyForProcessQueue: fan-out with single-consumer per service 

The file server will push "new files"-events to the queue. At least one instance of each engine need to process the event. At least one instance of the ReportAPI need to process the event. 

## NewEngineResultQueue: fan-out with single-consumer per service

All the engines can push events on the queue. At least one instance of the ReportAPI need to process the event. 

# Observations

1. There are relative few engines so it is acceptable that the setup of queues around the engines are not dynamic when a new engine is added. 
1. Do we need guaranteed delivery? 
    1. If we do not then the report service likely need to send restart events to the `FileReadyForProcessQueue` after a while, if it did not recieve a result. Then that means that it needs to know the total range of engines etc. 
    1. There could be a performance gain on not needing to guarantee delivery. 

# Alternatives 

If the primary concern is high scalability then "Apache Kafka" and "Apache Pulsar" gets the highest recommendations. 

"FIND SOME DATA"

"Apache pulsar" is the new kid on the block while "Apache Kafka" is established and more mature. 


## Minio: Bucket notifications

1. Kafka: https://min.io/docs/minio/linux/administration/monitoring/publish-events-to-kafka.html
1. Not on Pulsar. 
    1. Supported message systems: https://min.io/docs/minio/linux/administration/monitoring/bucket-notifications.html 

## Support: fan-out with single-consumer per service

### Kafka

https://codingharbour.com/apache-kafka/what-is-a-consumer-group-in-kafka/

1. Define partitions of the topic, define consumer groups (by group ids). 
1. Danger: If less partitions in the topic than consumers in the consumer group, then the leftover consumers are idle.
    1. It seems expensive to change number of partitions: https://stackoverflow.com/questions/33677871/is-it-possible-to-add-partitions-to-an-existing-topic-in-kafka-0-8-2
    1. Mitigation: The inactive consumers could be considered fallback consumers. 
1. Because each partition is dedicated to one consumer, then the events in the partition is read in order. 
1. Kafka stores the partition `__consumer_offsets` 
1. Likely want to set `auto.create.topics.enable` to `false`. 

### Pulsar

1. Have a "shared subscription" for each engine type: https://pulsar.apache.org/docs/4.0.x/concepts-messaging/#shared 
1. Likely want to configure the "broker" with `allowAutoTopicCreation=false` (It defaults to true) 

## Remember: Retry letter and dead letter queues 

## Relax persisting of the queues? 

## Kafka

Several configurations can be tuned 
### Topic level configuration
1. Replication Factor: Could experiment with a lower replication factor. 
1. `log.retention.hours`: We expect the messages to be handled within seconds, so having an hours time is likely fine. 
    1. Especially if we can change it live on a running topic: So in case of errors we could increase the limit. 
1. `unclean.leader.election.enable=true`: This seems a bit to aggressive one a busy queue like ours. 

### Producer level configuration
1. `acks=1`: The leader acknowledges the message once it is written to its local log. This is faster than waiting for all replicas.
    1. Could be interesting to experiment with. Default is `acks=all`
1. `batch.size` and `linger.ms`: 
    1. Could be an advantage on the `FileReadyForProcessQueue` where the File server can batch messages: Because it persists files in parallel.  
    1. Unlikely an advantage for `NewEngineResultQueue`: Because the engine likely analyse files in serial and maybe only analyse one file pr. container. 

### Broker Level Configuration

1. `replica.lag.time.max.ms`, `log.flush.interval.messages` and `log.flush.interval.ms`: Experimentation is needed.  

## Pulsar 

Generally just warns against this as they judge it is seldom cost beneficial. 
```
In non-persistent topics, brokers immediately deliver messages to all connected subscribers without persisting them in [BookKeeper](https://pulsar.apache.org/docs/4.0.x/concepts-architecture-overview/#persistent-storage). If a subscriber is disconnected, the broker will not be able to deliver those in-transit messages, and subscribers will never be able to receive those messages again. Eliminating the persistent storage step makes messaging on non-persistent topics slightly faster than on persistent topics in some cases, but with the caveat that some core benefits of Pulsar are lost.
```
https://pulsar.apache.org/docs/4.0.x/concepts-messaging/#non-persistent-topics 

They do have the same configuration options as above, in general. 