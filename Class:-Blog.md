# Class Definition
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec mollis congue ligula, at fringilla libero placerat a. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Phasellus libero sapien, luctus eu magna ut, laoreet malesuada lacus. Ut mollis nulla a tristique sodales. Praesent ultricies cursus convallis. Phasellus ac facilisis ex.

***
# Method Overview
| **Name** | **Description** |
|:---------|:----------------|
| **[get_blog](#get_blog)** | Gets a data set of information for a specific Blog |
| **[get_all_blogs](#get_all_blogs)** | Gets a data set of information for all Blogs |
| **[put_blog](#put_blog)** | Sets (insert/update) a Blog |
| **[delete_blog](#delete_blog)** | Deletes an existing Blog. |

***
# Method Detail
## get_blog
Retrieves a data set of information for a specific Blog from the Blog table.

**Parameters**  
*blog_id* - The Blog ID of the Blog you want to get information for.    
*blog-table* - The CMS-specific table name for the Blog table.  

**Returns**  
*Message* - Successfully retrieved Blog data.  
*Data* - A data set of information for the specific Blog.   
  
**Throws**  
**InvalidBlogID* - The Blog ID provided does not match any existing Blog.  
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
## get_all_blogs
Retrieves a data set of information regarding the existing Blogs from the Blog table.

**Parameters**  
*blog-table* - The CMS-specific table name for the Blog table.  

**Returns**  
*Message* - Successfully retrieved Blog data
*Data* - A data set of information for existing Blogs.   
  
**Throws**  
*noBlogs* - There are no existing Blogs within the Blog table.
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
## put_blog
Inserts a Blog into the Blog table. This can be either inserting a **new** Blog, or **updating** an existing Blog.

**Parameters**  
*author* - The Authors name of the Blog.  
*title* - The Title of the Blog.  
*content* - The HTML content of the Blog.  
*description* - The SEO description of the Blog.  
*keywords* - The SEO keywords of the Blog.  
*blog-table* - The CMS-specific table name for the Blog table.  
*bucket* - The CMS-specific bucket name for the S3 bucket.  

**Returns**  
*Message* - Successfully put Blog.  
*Data* - A data set of information for the inserted Blog.  
  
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
## delete_blog
Deletes an existing Blog from the Blog table.

**Parameters**  
*blog_id* - The Blog ID of the Blog you want to delete.   
*blog-table* - The CMS-specific table name for the Blog table.  
*bucket* - The CMS-specific bucket name for the S3 bucket.  

**Returns**  
*Message* - Successfully deleted Blog.  
  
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