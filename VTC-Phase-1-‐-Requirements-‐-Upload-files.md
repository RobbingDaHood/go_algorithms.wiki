# Requirements 

# Worst case we can exclude: Using the page as a antivirus 

Checking all files on whole systems, uploading everything and querying all reports. 

This would make the page a competitor to the anti virus companies we want to collaborate with. Best case requiring us to pay them for each use and a more likely case they would stop collaborating with us. 

Even the best case is a bit bad, because we could likely make a subscription for this service to pay the fees: But now we need to negotiate with each of the company and consider how often we want to utilize their engine etc. It is a lot of complexity. 

By enforcing a ratelimit pr. IP we both ensures the companies does not feel threatened and ensures a lighter load on our system. 

# Real life case

Top users: https://www.virustotal.com/gui/top-users

## Number one: https://www.virustotal.com/gui/user/jameswt

1. He checks at least 1 URL pr day.
1. The last week he averaged around 5 pr. day. 
1. He uploads around one file every second day
1. Averaging around 500 KB 

## Number two: https://www.virustotal.com/gui/user/SOVDWAER_GmbH

1. Once pr. year
1. Averaging 500 KB 

## Number three: https://www.virustotal.com/gui/user/AbuseVirus

1. Files three times pr month average. 
1. Averaging 40 KB 

# Data on the site 

https://www.virustotal.com/getstarted/

![image](https://github.com/user-attachments/assets/9040e442-0b97-43e8-b85a-37fe56b8bc40)

It is not clear if analyzed pr. day is also uploaded. 

# Other possible cases

## Best case

1. 1% of daily users upload files average size of 10 MB 
    1. Average throughput 10.000 * 10 MB = 1 TB / day

## Medium case: 

1. 10% of daily users upload files average size of 100 MB 
    1. Average throughput 100.000 * 500 MB = 100 TB / day

## Real life case, very easy: Based on the numbers from the home page: 

1. One million uploads pr. day averaging 500 KB 
    1. 100.000.000 * 500 MB = 500 GB / day

## Spikes 

During a day there are likely a difference in load based on:
1. Population density in active time zones
1. Concentration of security aware users in those time zones 
1. Availability of competitors in that time zone 

There could be the random risk of users uploading at the same time. 

I do not see anything inherent in the domain that would encourage a spike in uploads (Like if it were an action or a game). 

## Duplicated files

Duplicated files are not re-uploaded but it is hard to give an estimate of how big a percentage are duplicates. 

Duplicates are mitigates the load on the system, but I will just calculate with no duplicates. 

# Is it okay to loose a file? 

We are going to use multipart upload on files bigger than 100 MB (as is considered best practice): So a failure will at most loose 100 MB. 

The user is able to retry the upload. 

There does not seem to be any time critical or urgent aspect of a upload. 

If we loosen on this requirement then we can save resources and likely increase throughput. 

# How long time should it take to upload a file? 

TBD but is based on rate limits. 