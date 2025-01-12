


## I need a sticky session in case of multipart uploads 

The other operations does not need it. 

### Cookies 

Require client involvement, but is more flexible. 

### ip_hash 

Requires no client involvement, but can be less flexible. 

I lean towards this solution. 

### NGINX can do both. 

## Else it is just standard best practice 

When it comes to all the reads, then that should quite evenly distributed so a round robin is likely simple and fine. 

When it comes to uploading files, then we should clearly favor Latency based routing and then load. There can be some long running operations for those uploads. 

### Checklist
1. Healthchecks
1. Timeouts
1. Rate limits
1. Circuit breakers