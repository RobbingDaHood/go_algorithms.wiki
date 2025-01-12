# Keys 

Use `SHA256` for unique id of the file and use the same for the report id. 

`GET /files/{SHA256}/reports/{id_of_report}` 

The id is just a running integer. 

# Swagger

Copy paste the swagger to here: https://forge.etsi.org/swagger/editor/ for a better experience

```swagger
openapi: 3.0.3
info:
  title: API gateway of Virus Total Clone
  version: 1.0.0
paths:
  /files:
    put:
      summary: Upload a file
      description: "Can be used both for: Uploading a single part file, initialize the multipart process and uploading a part of a multipart file. Upload a file as a single file. If it is more than 100 MB then it is recommended to use the multipart upload: See `POST /files/{file_id}/upload/parts`. If the file already exists the id of the existing file will be returned and the uploaded file will be ignored in favour of the already uploaded file."
      operationId: uploadFile
      parameters:
        - name: uploads
          in: query
          required: false
          description: "Initiates a multipart upload and returns an upload ID."
          schema:
            type: boolean
        - name: uploadId
          in: query
          required: false
          description: "The id of the multipart upload process. Used when uploading a part."
          schema:
            type: string
        - name: partId
          in: query
          required: false
          description: "The part being uploaded. Used when uploading a part."
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
                oneOf:
                  - type: object
                    description: "In single part uploads OR uploading a single multipart parts then this is the file to upload."
                    properties:
                      file:
                        type: string
                        format: binary
                    required:
                      - file
                  - type: object
                    additionalProperties: false
                    description: "When initialising the multipart upload process then the request body is empty."
      responses:
        '200':
          description: "File uploaded successfully."
          headers:
            Location:
              description: The URL of the newly created resource. Is not provided when uploading a part of a multipart upload. 
              required: false
              schema:
                type: string
                example: "/files/12345"
          content:
            application/json:
              schema:
                oneOf:
                  - $ref: '#/components/schemas/FileMetadata'
                  - type: object
                    properties:
                        uploadId:
                          type: string
                          description: "The ID of the uploaded file. Returned when initialising the multipart upload."
                  - type: object
                    additionalProperties: false
                    description: "When uploading one part of a multipart upload then the body is empty"
        '400':
          description: "Bad request, invalid file upload or missing data." 
          content:
            application/json:
              schema:
                type: object
                properties:
                  ErrorMessage:
                    type: string
                  ErrorCode:
                    type: string
                    description: "Unique code for the error."
    post:
      summary: Completes the multipart upload
      description: "Completes the multipart upload"
      operationId: finalizeMultipartUpload
      parameters:
        - name: uploadId
          in: query
          required: true
          description: "The id of the multipart upload process. Used when uploading a part."
          schema:
            type: string
      responses:
        '200':
          description: "File uploaded successfully."
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/FileMetadata'
        '400':
          description: "Bad request, invalid file upload or missing data." 
          content:
            application/json:
              schema:
                type: object
                properties:
                  ErrorMessage:
                    type: string
                  ErrorCode:
                    type: string
                    description: "Unique code for the error."


  /files/{file_id}:
    get:
      summary: Fetch all reports for a specific file
      description: "Fetch all the data we have on the file."
      operationId: getFile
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

  /files/{file_id}/reports/{report_id}:
    get:
      summary: Fetch report for a specific file
      description: "Fetch the report automatically generated when a file is uploaded."
      operationId: getReport
      parameters:
        - name: file_id
          in: path
          required: true
          description: "The ID of the uploaded file."
          schema:
            type: string
        - name: report_id
          in: path
          required: true
          description: "The ID of the generated report."
          schema:
            type: string
      responses:
        '200':
          description: Report retrieved successfully.
          headers:
            Cache-Control:
              description: Controls caching of the response. The report is expected to be immutable after the last engine result is stored, from that point it can be cached indefinetly. 
              required: true
              schema:
                type: string
                example: "no-store"
            Expires:
              description: See Cache-Control header description. 
              required: true
              schema:
                type: string
                format: date-time
                example: "2025-01-01T00:00:00Z"
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Report'
        '404':
          description: Report or report or file not found.
          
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
        results:
          type: array
          description: An array of results.
          items:
            $ref: '#/components/schemas/EngineResult'
      required:
        - id
        - result

    Report:
      type: object
      description: The report contains a field for each engine. Prefixed "engine_" and followed by the id of the engine. 
      properties:
        id:
          type: string
          description: Id of the report
        created_time:
          type: string
          description: The name of the engine that generated the report.
        engine_1:
            $ref: '#/components/schemas/Engine'
        engine_2:
            $ref: '#/components/schemas/Engine'
        engine_X:
            $ref: '#/components/schemas/Engine'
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
          type: integer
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

