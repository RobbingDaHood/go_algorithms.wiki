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

I compared "Apache Kafka" and "Apache Pulsar" because they are open source and is considered the best options for highly salable systems. 

I am leaning towards "Apache Pulsar" because it has at least one feature that we could find useful (that Kafka does not support as well) and in general seems to be more feature rich. "Apache Kafka" has a rich eco system: But as far as I am aware there is no extention that we need in this use case. 

They both have great performance. 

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

![image](https://github.com/user-attachments/assets/46612824-0051-45e4-aa17-c521d05b8000)


### Pulsar

1. Have a "shared subscription" for each engine type: https://pulsar.apache.org/docs/4.0.x/concepts-messaging/#shared 
1. Likely want to configure the "broker" with `allowAutoTopicCreation=false` (It defaults to true) 

![image](https://github.com/user-attachments/assets/a8922fe7-2bb2-49d7-a1c9-aad394292c0c)

## Remember: Retry letter and dead letter queues 

## Relax persisting of the queues? 

### Kafka

Several configurations can be tuned 
### Topic level configuration
1. Replication Factor: Could experiment with a lower replication factor. 
1. `log.retention.hours`: We expect the messages to be handled within seconds, so having an hours time is likely fine. 
    1. Especially if we can change it live on a running topic: So in case of errors we could increase the limit. 
1. `unclean.leader.election.enable=true`: This seems a bit to aggressive one a busy queue like ours. 

#### Producer level configuration
1. `acks=1`: The leader acknowledges the message once it is written to its local log. This is faster than waiting for all replicas.
    1. Could be interesting to experiment with. Default is `acks=all`
1. `batch.size` and `linger.ms`: 
    1. Could be an advantage on the `FileReadyForProcessQueue` where the File server can batch messages: Because it persists files in parallel.  
    1. Unlikely an advantage for `NewEngineResultQueue`: Because the engine likely analyse files in serial and maybe only analyse one file pr. container. 

#### Broker Level Configuration

1. `replica.lag.time.max.ms`, `log.flush.interval.messages` and `log.flush.interval.ms`: Experimentation is needed.  

### Pulsar 

Generally just warns against this as they judge it is seldom cost beneficial. 
```
In non-persistent topics, brokers immediately deliver messages to all connected subscribers without persisting them in [BookKeeper](https://pulsar.apache.org/docs/4.0.x/concepts-architecture-overview/#persistent-storage). If a subscriber is disconnected, the broker will not be able to deliver those in-transit messages, and subscribers will never be able to receive those messages again. Eliminating the persistent storage step makes messaging on non-persistent topics slightly faster than on persistent topics in some cases, but with the caveat that some core benefits of Pulsar are lost.
```
https://pulsar.apache.org/docs/4.0.x/concepts-messaging/#non-persistent-topics 

They do have the same configuration options as above, in general. 

## Performance 

1. https://streamnative.io/blog/apache-pulsar-vs-apache-kafka-2022-benchmark 
    1. Negative: Default configs 
    1. Kafka 3.0.0, 3 years old (newest version is 3.9.0 )
    1. Pulsar 2.9.1, 2 years old (Newest version is 4.0: [Interesting enough there is no version 2.9.1](https://github.com/apache/pulsar/releases?page=5)) 
    1. Negative: Comparing old versions and with a years advantage to pulsar. 
    1. It did declare pulsar as the winner. 
    1. Configurations seemed comparable. 
    1. It did declare pulsar as the winner. 
1. https://www.confluent.io/blog/kafka-fastest-messaging-system/
    1. Advanced non default configuration: It is a bit harder to analyse, but seems more fair. 
    1. Negative: Is 4 years old (But at least they compared the newest version of the time of release, both being version 2.6)
    1. Kafka is the winner with both better throughput and latency. 

None of the options have bad performance. 

## Community 

1. https://github.com/apache/kafka/graphs/contributors
1. https://github.com/apache/pulsar/graphs/contributors

Based on this it seems to slow down a bit for Pulsar. 