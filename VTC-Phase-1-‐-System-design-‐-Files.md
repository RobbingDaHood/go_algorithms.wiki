# Responsibilities 

1. Multipart uploads of files
    1. Recommended for files bigger than 100 MB
    1. Remember to cleanup in case the multipart does not succeed 
1. Make files available for engines 
1. Move files to cold storage when they are not accessed for a couple of days
1. Mitigate duplicated files are not uploaded 
1. Backup the files 

# Observations

1. Files are immutable
1. When going to cold storage then we can compress 
    1. So hot storage does not need to use time on compressing 
    1. Cold storage compression can be done when there is resources for it 
1. If there mainly are uploaded larger files then network latency becomes less important. 
    1. It still is great with good latency, but it does not seem critical. 
    1. If we have a strict rate limit on uploads then latency becomes even less part of the overall time used. 

# General solution

```mermaid
flowchart TD
    A[Recieve uploaded file] --> B{Calculate SHA256}
    B[Calculate SHA256] --> C{Check for duplicate}
    C -->|IsDuplicate| D[Return SHA256 as the id of the file]
    C -->|IsUnique| E{Parallel}
    E --> F[Upload file to File storage]
    E --> G[Publish File ready for process]
    E --> D
    D --> I{Join}
    F --> I{Join}
    G --> I{Join}
    I --> J[Delete file]
``` 

# Advantage of using SHA256 as a key

It is best practice for files. 

It allows anyone to check if the key is already uploaded and get results instantly. 

# How to mitigate re-uploads

General idea: 
1. If the upload endpoint request have a voluntary "sha256-of-uploaded-file"-header. 
1. And all files that are uploaded are stored as their SHA256 as a file name. 
1. Then it is a simple lookup to judge if it is already present. 
1. Then we can forward to the report. 

But what if the user provided the wrong or no SHA256 (This likely need to be the only way):
1. Then we have to upload the file under a random name, with low risk of collision. 
1. Check the SHA256 of the uploaded file
1. Check if that file already exists 
    1. If it does exist then delete the new file. 
    1. Do not trigger any events
1. If the file does not exists 
    1. Then rename the new file
    1. Upload to file system
    1. Publish a file is ready event
    1. Return the correct SHA256 to the user in the form of a redirect. 

## One file storage system claims to prevent uploading duplicates 

https://ipfs.tech/ and it has a cool name "InterPlanetary File System". 

It uses the files SHA-256 as a unique identifier. 

Drawbacks: 
1. Decentralized distributed file storage: Sounds more complex than it is worth. 
    1. On the other hand it is distributed by default and that could be an advantage. 
1. Something about needing to "pin" a file for it to be persisted. 

In general that seems like very wild card to use: But it could work. 

## Else: Need to store file locally to calculate SHA256 then upload 

I were not able to find a better setup. The ideal would have been to find a file storage system that:
1. Could give me the SHA256 of a uploaded file under a random name
1. Rename that file with nearly zero cost 

But I did not find any (other) system that could do any of the two. 

So the process need to be:
1. Upload from user to a local service 
1. When done, SHA256 the file
1. Then check if file exists 
1. etc. 

Drawback is that we need to move the file two times before it is available. No matter what we likely needed to use CPU time on hashing the file. 

### Service in front of the file storage

1. Need to be efficent
1. Need to support both single file upload and multipart upload 
1. Need to SHA256 the file after the upload is done
1. Need to check if there is a duplicate in MinIO 
1. Need to upload if there is not and then report a file is ready for processing

Considerations:
1. Each multipart upload need to go to the same container. 
1. Hashing is very CPU intensive 

Try to find a language and/or software that easily can handle multipart uploads. Hashing the file can be done from command line when file is uploaded. Uploading the file to MiniIO could require doing it in multipart again. 



## Alternatives

1. MinIO: Seems to be market leader and mature 
1. Ceph/Rook: Also popular but Rook depends on Kubernetes
1. Ceph: Some find it advanced to setup on its own, but now there are no Kubernetes dependency 

I will just go with MiniIO for now. 

# Performance

If the upload is around 500 TB pr. day then that is which is approximately 5.8 Gbps sustained throughput. 

Seems like it would not be the bottleneck: 
1. https://resources.min.io/c/minio-throughput-benchmark-on-hard-disk-drives-16-nodes?x=P9k0ng&lx=exvNTw
1. https://resources.min.io/c/high-performance-splunk-smart-store-using-intel?x=P9k0ng&lx=exvNTw


# Setup notes 

1. Horizontal scaling minio setup: https://min.io/docs/minio/linux/operations/install-deploy-manage/deploy-minio-multi-node-multi-drive.html?ref=docs-redirect
1. https://blog.min.io/install-minio-distributed-mode-aws-ec2/ 
1. https://min.io/docs/minio/linux/operations/concepts/erasure-coding.html#minio-ec-parity
    1. We need higher parity for hot storage than cold storage 
1. When reading files: https://min.io/docs/minio/container/index.html
1. MiniIO support AWS interface: https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html 
    1. Create upload: https://docs.aws.amazon.com/AmazonS3/latest/API/API_CreateMultipartUpload.html#API_CreateMultipartUpload_Examples
        1. `POST /example-object?uploads`
    1. Upload part: https://docs.aws.amazon.com/AmazonS3/latest/API/API_UploadPart.html#API_UploadPart_Examples
        1. `PUT /example-object?partNumber=1&uploadId=VCVsb2FkIElEIGZvciBlbZZpbmcncyBteS1tb3ZpZS5tMnRzIHVwbG9hZR `
    1. Complete upload: https://docs.aws.amazon.com/AmazonS3/latest/API/API_CompleteMultipartUpload.html#API_CompleteMultipartUpload_Examples
        1. `POST /example-object?uploadId=AAAsb2FkIElEIGZvciBlbHZpbmcncyWeeS1tb3ZpZS5tMnRzIRRwbG9hZA`
1. Upload a file in no parts: https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html#API_PutObject_Examples
        1. `PUT /my-image.jpg`
1. Implement life cycles on buckets: https://min.io/docs/minio/linux/administration/object-management/transition-objects-to-minio.html 
    1. This could avoid needing to create manual buckets and consider when they should move + consider finding the id etc. 