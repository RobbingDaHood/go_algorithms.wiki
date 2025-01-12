# Keys 

Use `SHA256` for unique id of the file and use the same for the report id. 

`GET /files/{SHA256}/reports/{id_of_report}` 

The id is just a running integer. 

# Single part upload and gets

Copy paste the swagger to here: https://forge.etsi.org/swagger/editor/ for a better experience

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

  /{bucketName}/{objectKey}?uploads:
    post:
      summary: Initiate Multipart Upload
      description: Initiates a multipart upload and returns an upload ID.
      parameters:
        - name: bucketName
          in: path
          required: true
          description: Name of the bucket.
          schema:
            type: string
        - name: objectKey
          in: path
          required: true
          description: Object key for the file being uploaded.
          schema:
            type: string
      responses:
        200:
          description: Multipart upload initiated successfully.
          content:
            application/xml:
              schema:
                type: object
                properties:
                  UploadId:
                    type: string
                    description: Unique identifier for the multipart upload.
                  Bucket:
                    type: string
                    description: Name of the bucket.
                  Key:
                    type: string
                    description: Object key for the upload.
  /{bucketName}/{objectKey}:
    put:
      summary: Upload Part
      description: Uploads a part of a file for the specified multipart upload.
      parameters:
        - name: bucketName
          in: path
          required: true
          description: Name of the bucket.
          schema:
            type: string
        - name: objectKey
          in: path
          required: true
          description: Object key for the file being uploaded.
          schema:
            type: string
        - name: partNumber
          in: query
          required: true
          description: Part number for this upload (1-based index).
          schema:
            type: integer
        - name: uploadId
          in: query
          required: true
          description: Upload ID of the multipart upload.
          schema:
            type: string
      requestBody:
        description: The binary content of the file part being uploaded.
        required: true
        content:
          application/octet-stream:
            schema:
              type: string
              format: binary
      responses:
        200:
          description: Part uploaded successfully.
          headers:
            ETag:
              description: The ETag for the uploaded part.
              schema:
                type: string
  /{bucketName}/{objectKey}?uploadId={uploadId}:
    post:
      summary: Complete Multipart Upload
      description: Completes a multipart upload by assembling uploaded parts.
      parameters:
        - name: bucketName
          in: path
          required: true
          description: Name of the bucket.
          schema:
            type: string
        - name: objectKey
          in: path
          required: true
          description: Object key for the file being uploaded.
          schema:
            type: string
        - name: uploadId
          in: query
          required: true
          description: Upload ID of the multipart upload.
          schema:
            type: string
      requestBody:
        description: List of parts to be combined for the final file.
        required: true
        content:
          application/xml:
            schema:
              type: object
              properties:
                Part:
                  type: array
                  items:
                    type: object
                    properties:
                      PartNumber:
                        type: integer
                        description: Part number of the uploaded part.
                      ETag:
                        type: string
                        description: ETag of the uploaded part.
      responses:
        200:
          description: Multipart upload completed successfully.
          content:
            application/xml:
              schema:
                type: object
                properties:
                  Location:
                    type: string
                    description: The URI of the newly created object.
                  Bucket:
                    type: string
                    description: Name of the bucket.
                  Key:
                    type: string
                    description: Object key for the uploaded file.
                  ETag:
                    type: string
                    description: ETag of the complete object.

components:
  schemas:
    ErrorResponse:
      type: object
      properties:
        Code:
          type: string
          description: Error code.
        Message:
          type: string
          description: Error message.
        Resource:
          type: string
          description: The resource associated with the error.
        RequestId:
          type: string
          description: ID of the request.
```

# Multipart upload

We will implement the three part setup of the MinIO (AWS S3) multipart upload api:
1. Initialize: https://docs.aws.amazon.com/AmazonS3/latest/API/API_CreateMultipartUpload.html#API_CreateMultipartUpload_Examples 
1. Upload part: https://docs.aws.amazon.com/AmazonS3/latest/API/API_UploadPart.html#API_UploadPart_Examples
1. Complete: https://docs.aws.amazon.com/AmazonS3/latest/API/API_CompleteMultipartUpload.html#API_CompleteMultipartUpload_Examples

We will be critical about only defining the subset that we need for our purpose. 




``` 
openapi: 3.0.3
info:
  title: API gateway of Virus Total Clone
  version: 1.0.0
paths:
  /files:
    put:
      summary: Upload a file
      description: "Upload a file as a single file. If it is more than 100 MB then it is recommended to use the multipart upload: See `POST /files/{file_id}/upload/parts`."
      operationId: uploadFile
      parameters:
        - name: uploads
          in: query
          required: false
          description: "Initiates a multipart upload and returns an upload ID."
          schema:
            type: boolean
      requestBody:
        content:
          multipart/form-data:
            schema:
                oneOf:
                  - type: object
                    description: "In single part uploads then this is the file to upload"
                    properties:
                      file:
                        type: string
                        format: binary
                    required:
                      - file
                  - type: object
                    additionalProperties: false
                    description: "In multipart upload then the initial call request body is empty"
      responses:
        '200':
          description: "File uploaded successfully."
          content:
            application/json:
              schema:
                oneOf:
                  - type: object
                    properties:
                        fileId:
                          type: string
                          description: "The ID of the uploaded file."
                  - type: object
                    properties:
                        uploadId:
                          type: string
                          description: "The ID of the uploaded file."
        '400':
          description: "Bad request, invalid file upload or missing data." 
          content:
            application/json:
              schema:
                type: object
                properties:
                  ErrorMessage:
                    type: string
                    format: binary
                    description: "Describing why the request is bad"
                  ErrorCode:
                    type: string
                    format: binary
                    description: "Unique code for the error."

  /files/{file_id}:
    get:
      summary: Fetch report for a specific file
      description: "Fetch the report automatically generated when a file is uploaded."
      operationId: getFileReport
      parameters:
        - name: file_id
          in: path
          required: true
          description: "The ID of the uploaded file."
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
                  id:
                    type: string
                    description: The ID of the file.
                  reports:
                    type: array
                    description: An array of results.
                    items:
                      $ref: '#/components/schemas/Report'
                  metadata:
                    $ref: '#/components/schemas/FileMetadata'
        '404':
          description: Report or file not found.
          
          
components:
  schemas:
    EngineResult:
      type: object
      description: The result of an engine run. 
      properties:
        created_time:
          type: string
          description: The name of the engine that generated the report.
        result:
          type: string
          description: The status of the file.
          enum:
            - INVALID_FILE
            - UNDETECTED
            - MALICIOUS
            - TIMED_OUT
      required:
        - created_time
        - result
        
    Engine:
      type: object
      description: The name of the engine that generated the report.
      properties:
        id:
          type: string
          description: The result generated by the engine.
        result:
          type: array
          description: An array of results.
          items:
            $ref: '#/components/schemas/EngineResult'
      required:
        - id
        - result
        
    ResultMap:
      type: object
      description: The report contains a field for each engine. Prefixed "engine_" and followed by the id of the engine. 
      properties:
        engine_1:
            $ref: '#/components/schemas/Engine'
        engine_2:
            $ref: '#/components/schemas/Engine'
        engine_X:
            $ref: '#/components/schemas/Engine'

    Report:
      type: object
      properties:
        id:
          type: string
          description: Id of the report
        created_time:
          type: string
          description: The name of the engine that generated the report.
        results:
            $ref: '#/components/schemas/ResultMap'
      required:
        - id
        - created_time
        - results
        
    FileMetadata:
      type: object
      description: Metadata on the file
      properties:
        uploaded_time:
          type: string
          description: The name of the engine that generated the report.
        SHA256:
          type: string
          description: The SHA256 of the file
        size:
          type: string
          description: The file size
        name:
          type: string
          description: Name of the file
      required:
        - uploaded_time
        - SHA256
        - size
        - name
```  