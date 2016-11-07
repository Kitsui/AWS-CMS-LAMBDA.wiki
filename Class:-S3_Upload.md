# Class Definition
The S3_Upload Class provides a pre-signed image upload URL for the CMS. This allows for secure, pre-approved image uploading on the CMS.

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
*Botocore Exception* - Refer to Botocore documentation.
***