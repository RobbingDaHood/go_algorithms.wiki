# Purpose 

1. Decoupling backend from clients. 
1. Centralized Access Control
1. Simplified Client Communication
1. Service Discovery, Load Balancing and feature toggling (A/B testing)
1. Improved Performance

# Challenges 

1. Uploading 1GB files are long lasting sessions: Prevent thread and memory starvation on apigateway
1. Handle million of users pr. day. (Around 120 pr. second) 
    1. Beside the file upload then all other current request/responses are planned to be HTTP REST based. Typical size is around 10 KB, dominated by the unicode bodies. 

# Technology agnostic solutions 

Solutions described in without a concrete technology in mind. 

## Rate limiting 

Purpose: Ensure the backend is not overloaded with client requests and that the resources are distributed somewhat equal between all clients. 

Keep in mind that the file upload maybe will use multipart uploads. Resulting in one client having multiple parallel long lasting connections. 

1. Pr. user: In "Phase 1" there are no users at all, but in future phases we could support separate limits for non-users, users and premium users. 
1. Pr. ipadress: Is likely fine. Only concern is that there could be organisations that would use the site a lot: They will likely have multiple users focused on same IPs wanting to upload files. That could be fixed by the introduction of users in a later phase. 
1. Pr. Endpoint: There will be much more data through the upload file endpoint than any of the others. There will be more requests on the reports. 
1. Bursts: There could be some users that urgently need a file to be checked ASAP. Later when we introduce users they could get priority: But beside that there seems little motivation to scale up for exceptional peak load. If global capacity is reached then users likely can try again a bit later. 
1. Fair distribution: Is quite important because we want as many users to use the system as possible. The ones that experience a limit did get something uploaded AND as many users should experience being able to upload something. 

Suggestion: 
1. `GET /report/{id}`: 
    1. 200 Request pr. second total 
    1. 10-20 Requests pr. second pr. IP 
    1. Fixed window is likely fine and simple to implement. 
1. `POST /file`: 
    1. 10 MB/min pr. second pr. IP
    1. One GB would take around 1½ hour to upload. We could increase this limit if needed. 
1. Global 
    1. X MB/min pr. second total (80% of max bandwidth OR file upload backend capacity whichever is smallest) 

## Caching 
 
1. `GET /report/{id}`:
    1. Cache http status code 200 responses respecting `Cache-Control: max-age=3600` and `Expires: Wed, 11 Jan 2025 12:00:00 GMT`
        1. The report will change a lot during the first minutes of creation, because it keeps getting engine results. After all engine results are received then it would be immutable. 
        1. This seems to be the default setting of NGINX. 
    1. Cache 404 for 1 minute
    1. `add_header X-Cache-Status` just as a nice to have for the clients.
    1. Max size: Hard to come with a good estimate but lets start with a couple of GBs or whatever we can spare. 
1. `POST /file`: 
    1. Ensure as little caching is happening as possible: Especially we do not want disk writes of file caches. No need to use resources on that kind of security for the users. They can upload again if it fails, because they likely still have access to the file. 

## Circuit breaker

1. `GET /report/{id}`:
1. `POST /file`: 

Experience with live production setup is needed, but some sensible defaults for both could be: 
1. Failure rate threshold: 50%
1. Minimum number of requests: 240 (2 times expected average pr. second)
1. Sliding window size: 10 seconds

Not much can be done than sending a good error message back in this case. 

## Timeouts

1. `GET /report/{id}`:
    1. We expect to respond in milliseconds. 
    1. So 10 sec. could be fine. 
1. `POST /file`: 
    1. Depends on the size in the multipart upload, the bandwith and the performance of the storage. 
    1. Lets start by setting the timeout to 150% of what the expected time is.

## Retries

1. `GET /report/{id}`:
    1. 5 retires within the timeout limit * 6.
1. `POST /file`: 
    1. If we minimize the cache here then I think we also gave up the possibility of a retry. Should be easy to test. If not, then 5 retires within the timeout limit * 6.

# Technology 

## NGINX

### Performance 

[They claim to be able to handle `54K` Requests pr. second with 10 KB size requests on on CPU](https://blog.nginx.org/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers) 

[This benchmark test clains around `20K` REquests pr. second](https://openbenchmarking.org/test/pts/nginx&eval=07b0c6dd86139cb482282af27635e03db21c92c1#metrics). I did try to find the details of the test, without luck: But still it indicates that NGINX should not become a bottleneck. 

#### Optiomization tips

1. https://codedamn.com/news/backend/performance-tuning-benchmarking-optimization 
1. https://blog.nginx.org/blog/performance-tuning-tips-tricks
1. https://stackoverflow.com/questions/7395876/nginx-serving-static-large-file

### Large file uploads 

I were not able to find any online benchmark tests on huge file uploads. So have to perform benchmark tests before going to production. 

### Rate limiting 

[Basic setup](https://blog.nginx.org/blog/rate-limiting-nginx)

### Caching 

[Basic setup](https://docs.nginx.com/nginx/admin-guide/content-cache/content-caching/)

## HAProxy 

## Kong 

## Traefik
