



#### Client-side multipart upload

All browsers support this, at least through javascript libraries. So we can use this feature both from the browser and the exposed api. 

Benefit is faster upload, but be aware that it would create more concurrency connections. 

It does give the benefit of resuming uploads because only the missed chunks need to be resumed. 

