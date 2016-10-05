# Class Definition
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec mollis congue ligula, at fringilla libero placerat a. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Phasellus libero sapien, luctus eu magna ut, laoreet malesuada lacus. Ut mollis nulla a tristique sodales. Praesent ultricies cursus convallis. Phasellus ac facilisis ex.

***
# Method Overview
| **Name** | **Description** |
|:---------|:----------------|
| **[get_page](#get_page)** | Gets a data set of information for a specific Page |
| **[get_all_pages](#get_all_pages)** | Gets a data set of information for all Pages |
| **[put_page](#put_page)** | Sets (insert/update) a Page |
| **[delete_page](#delete_page)** | Deletes an existing Page. |

***
# Method Detail
## get_page  
Retrieves a data set of information for a specific Page from the Page table.

**Parameters**  
*page_name* - The Page name of the Page you want to get information for.    
*page_table* - The CMS-specific table name for the Page table.  

**Returns**   
*Data* - A data set of information for the specific Page.   
  
**Throws**  
**InvalidPageName** - The Page name provided does not match any existing Page.  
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
## get_all_pages
Retrieves a data set of information regarding the existing Pages from the Page table.

**Parameters**  
*page_table* - The CMS-specific table name for the Page table.  

**Returns**  
*Message* - Successfully retrieved Page data
*Data* - A data set of information for existing Pages.   
  
**Throws**  
*noPages* - There are no existing Pages within the Page table.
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
## put_page
Inserts a Page into the Page table. This can be either inserting a **new** Page, or **updating** an existing Page.

**Parameters**  
*page_name* - The Authors name of the Page.  
*content* - The HTML content of the Page.  
*description* - The SEO description of the Page.  
*keywords* - The SEO keywords of the Page.  
*page_table* - The CMS-specific table name for the Page table.  
*bucket* - The CMS-specific bucket name for the S3 bucket.  

**Returns**  
*Message* - Successfully put Page.  
*Data* - A data set of information for the inserted Page.  
  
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
## delete_page
Deletes an existing Page from the Page table.

**Parameters**  
*page_name* - The Page name of the Page you want to delete.   
*page_table* - The CMS-specific table name for the Page table.  
*bucket* - The CMS-specific bucket name for the S3 bucket.  

**Returns**  
*Message* - Successfully deleted Page.  
  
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