# Requirements 

# Worst case we can exclude: Using the page as a antivirus 

Checking all files on whole systems, uploading everything and querying all reports. 

This would make the page a competitor to the anti virus companies we want to collaborate with. Best case requiring us to pay them for each use and a more likely case they would stop collaborating with us. 

Even the best case is a bit bad, because we could likely make a subscription for this service to pay the fees: But now we need to negotiate with each of the company and consider how often we want to utilize their engine etc. It is a lot of complexity. 

By enforcing a ratelimit pr. IP we both ensures the companies does not feel threatened and ensures a lighter load on our system. 

# Other possible cases

## Best case

1. 1% of daily users upload files average size of 10 MB 
    1. Average throughput 10.000 * 10 MB = 1 TB / day

## Medium case: 

1. 10% of daily users upload files average size of 100 MB 
    1. Average throughput 100.000 * 500 MB = 100 TB / day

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