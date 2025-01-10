# Responsibilities 

1. Multipart uploads of files
1. Make files available for engines 
1. Move files to cold storage after a days time 
1. Ensure duplicated files are not uploaded 
1. Backup the files 

# Observations

1. Files are immutable

# Solution




# Setup notes 

1. https://min.io/docs/minio/linux/operations/install-deploy-manage/deploy-minio-multi-node-multi-drive.html?ref=docs-redirect
1. https://blog.min.io/install-minio-distributed-mode-aws-ec2/ 
1. https://min.io/docs/minio/linux/operations/concepts/erasure-coding.html#minio-ec-parity
    1. We need higher parity for hot storage than cold storage 


Highlights:
1. MinIO recommends planning storage capacity sufficient to store at least 2 years of data before reaching 70% usage. 
1. 