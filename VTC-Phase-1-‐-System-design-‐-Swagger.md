# Keys 

Use `SHA256` for unique id of the file and use the same for the report id. 

`GET /files/{SHA256}/reports/{id_of_report}` 

The id is just a running integer. 

# Single part upload and gets

```swagger
openapi: 3.0.0
info:
  title: API gateway of Virus Total Clone
  version: 1.0.0
paths:
  /files:
    put:
      summary: Upload a file
      description: Upload a file as a single file. If it is more than 100 MB then it is recommended to use the multipart upload: See `POST /files/{file_id}/upload/parts`. 
      operationId: uploadFile
      requestBody:
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                file:
                  type: string
                  format: binary
              required:
                - file
      responses:
        '200':
          description: File uploaded successfully.
          content:
            application/json:
              schema:
                type: object
                properties:
                  fileId:
                    type: string
                    description: The ID of the uploaded file.
        '400':
          description: Bad request, invalid file upload or missing data.

  /files/{file_id}/reports/{report_id}:
    get:
      summary: Fetch report for a specific file
      description: Fetch the report automatically generated when a file is uploaded, based on file and report IDs.
      operationId: getFileReport
      parameters:
        - name: file_id
          in: path
          required: true
          description: The ID of the uploaded file.
          schema:
            type: string
        - name: report_id
          in: path
          required: true
          description: The ID of the generated report.
          schema:
            type: string
      responses:
        '200':
          description: Report retrieved successfully.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reportId:
                    type: string
                    description: The ID of the report.
                  reportContent:
                    type: string
                    description: The content or URL to the generated report.
        '404':
          description: Report or file not found.
```

# Multipart upload

We will implement the three part setup of the MinIO (AWS S3) multipart upload api:
1. Initialize: https://docs.aws.amazon.com/AmazonS3/latest/API/API_CreateMultipartUpload.html#API_CreateMultipartUpload_Examples 
1. Upload part: https://docs.aws.amazon.com/AmazonS3/latest/API/API_UploadPart.html#API_UploadPart_Examples
1. Complete: https://docs.aws.amazon.com/AmazonS3/latest/API/API_CompleteMultipartUpload.html#API_CompleteMultipartUpload_Examples

We will be critical about only defining the subset that we need for our purpose. 
