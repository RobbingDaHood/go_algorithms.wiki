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

# Technology 

## NGINX

### Performance 

[They claim to be able to handle `54K` Requests pr. second with 10 KB size requests on on CPU](https://blog.nginx.org/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers) 

[This benchmark test clains around `20K` REquests pr. second](https://openbenchmarking.org/test/pts/nginx&eval=07b0c6dd86139cb482282af27635e03db21c92c1#metrics). I did try to find the details of the test, without luck: But still it indicates that NGINX should not become a bottleneck. 

#### Optiomization tips

1. https://codedamn.com/news/backend/performance-tuning-benchmarking-optimization 

### Multipart uploads 

See [Files: multipart-upload](https://github.com/RobbingDaHood/go_algorithms/wiki/VTC-Phase-1-%E2%80%90-System-design-%E2%80%90-Files#multipart-upload)

### Rate limiting 

### 

## HAProxy 

## Kong 

## Traefik
