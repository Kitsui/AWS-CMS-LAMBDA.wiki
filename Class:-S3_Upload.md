# Class Definition
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec mollis congue ligula, at fringilla libero placerat a. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Phasellus libero sapien, luctus eu magna ut, laoreet malesuada lacus. Ut mollis nulla a tristique sodales. Praesent ultricies cursus convallis. Phasellus ac facilisis ex.

***
# Method Overview
| **Name** | **Description** |
|:---------|:----------------|
| **[get_presigned_post_image](#get_presigned_post_image)** | Gets a presigned image URL for uploading an image to S3. |

***
# Method Detail
## get_presigned_post_image
Requests and returns a pre-signed image uploading URL for uploading a single image to the CMS S3 Bucket.

**Parameters**  
*filename* - The name of the image you will be uploading to S3.  
*acl* - The permissions for the file once it is stored in s3.  
*bucket* - The CMS-specific bucket name for the S3 bucket.

**Returns**  
*Pre-signed URL* - The pre-signed URL for the image to be uploaded.
  
**Throws**  
*Botocore Exception* - To be completed

**Input JSON Sample**  
```json
[
]
```

**Output JSON Sample**  
```json
[
]
```
***