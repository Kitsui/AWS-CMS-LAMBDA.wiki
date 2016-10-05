# Class Definition
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec mollis congue ligula, at fringilla libero placerat a. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Phasellus libero sapien, luctus eu magna ut, laoreet malesuada lacus. Ut mollis nulla a tristique sodales. Praesent ultricies cursus convallis. Phasellus ac facilisis ex.

***
# Method Overview
| **Name** | **Description** |
|:---------|:----------------|
| **[login](#login)** | Logs a User into a new session. |
| **[logout](#logout)** | Logs a User out of their current session. |
| **[get_all_users](#get_all_users)** | Gets a list of data for all Users. |
| **[get_user](#get_user)** | Gets data about a specific User. |
| **[put_user](#put_user)** | Inserts a new User into the CMS. |
| **[delete_user](#delete_user)** | Deletes an existing User from the CMS. |
| **[get_all_roles](#get_all_roles)** | Gets a list of data for all Roles. |
| **[get_role](#get_role)** | Gets data about a specific Role. |
| **[put_role](#put_role)** | Inserts a new Role into the CMS. |
| **[delete_role](#delete_role)** | Deletes an existing Role from the CMS. |

***
# Method Detail
## login
Logs an existing User into a session by creating and storing an active Token for the User. Returns Token in the form of a Set-Cookie header, which is then logged into the Users machine.

**Parameters**  
*email* - The email address for the existing User.    
*password* - The password for the existing User.  
*token* - **Needs removing**  
*user-table* - The CMS-specific table name for the User table.  
*token-table* - The CMS-specific table name for the Token table.  

**Returns**  
*Message* - Successfully logged in  
*Cookie* - Returns **Set-Cookie** header containing the active Token for the User. Cookie has a **24 hour lifetime** before expiring.
  
**Throws**  
*invalidEmail* - The email address provided does not exist.  
*userHasNoRole* - The User does not have a Role assigned to themselves.  
*userHasNoPassword* - The User does not have a password.  
*invalidPassword* - The password provided does not match the password stored.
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
## logout
Logs an existing User out of their current session by deleting their active Token in the Token table.

**Parameters**  
*token* - The Token string associated with a User. 
*token-table* - The CMS-specific table name for the Token table.  

**Returns**  
*message* - Successfully logged out
  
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
## get_all_users
Retrieves a data set of information regarding the existing Users from the User table.

**Parameters**  
*user-table* - The CMS-specific table name for the User table.  

**Returns**  
*Message* - Successfully retrieved User data
*Data* - A data set of information for existing Users.   
  
**Throws**  
*noUsers* - There are no existing Users within the User table.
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
## get_user
Retrieves a data set of information for a specific User from the User table.

**Parameters**  
*email* - The email address of the User you want to get information for.    
*user-table* - The CMS-specific table name for the User table.  

**Returns**  
*Message* - Successfully retrieved User data.  
*Data* - A data set of information for the specific User.   
  
**Throws**  
*InvalidEmail* - The email address provided does not match any existing User.  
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
## put_user
Inserts a newly registered User into the User table. The password provided goes through a **pbkdf2_sha256** hashing process of **10,000** rounds.

**Parameters**  
*email* - The email address of the User.  
*username* - The username of the User.  
*password* - The password of the User.  
*role-table* - The CMS-specific table name for the Role table.  
*user-table* - The CMS-specific table name for the User table.  

**Returns**  
*Message* - Successfully put new User.  
*Data* - A data set of information for the newly inserted User.  
  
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
## delete_user
Deletes an existing User from the User table.

**Parameters**  
*email* - The email address of the User to delete.  
*user-table* - The CMS-specific table name for the User table. 

**Returns**  
*Message* - Successfully deleted User.  
  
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
## get_all_roles
Retrieves a data set of information regarding the existing Roles from the Role table.

**Parameters**  
*role-table* - The CMS-specific table name for the Role table. 

**Returns**
*Message* - Successfully retrieved Role data
*Data* - A data set of information for existing Roles.   
  
**Throws**  
*noRoles* - There are no existing Roles within the Role table.  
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
## get_role
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec mollis congue ligula, at fringilla libero placerat a. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Phasellus libero sapien, luctus eu magna ut, laoreet malesuada lacus. Ut mollis nulla a tristique sodales. Praesent ultricies cursus convallis. Phasellus ac facilisis ex.

**Parameters**  
*param1* - blah blah blah  
*param2* - blah blah blah  
*param3* - blah blah blah  

**Returns**  
*return1* - blah blah blah  
*return2* - blah blah blah  
*return3* - blah blah blah  
  
**Throws**  
*throw1* - blah blah blah  
*throw2* - blah blah blah  
*throw3* - blah blah blah  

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
## put_role
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec mollis congue ligula, at fringilla libero placerat a. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Phasellus libero sapien, luctus eu magna ut, laoreet malesuada lacus. Ut mollis nulla a tristique sodales. Praesent ultricies cursus convallis. Phasellus ac facilisis ex.

**Parameters**  
*param1* - blah blah blah  
*param2* - blah blah blah  
*param3* - blah blah blah  

**Returns**  
*return1* - blah blah blah  
*return2* - blah blah blah  
*return3* - blah blah blah  
  
**Throws**  
*throw1* - blah blah blah  
*throw2* - blah blah blah  
*throw3* - blah blah blah  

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
## delete_role
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec mollis congue ligula, at fringilla libero placerat a. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Phasellus libero sapien, luctus eu magna ut, laoreet malesuada lacus. Ut mollis nulla a tristique sodales. Praesent ultricies cursus convallis. Phasellus ac facilisis ex.

**Parameters**  
*param1* - blah blah blah  
*param2* - blah blah blah  
*param3* - blah blah blah  

**Returns**  
*return1* - blah blah blah  
*return2* - blah blah blah  
*return3* - blah blah blah  
  
**Throws**  
*throw1* - blah blah blah  
*throw2* - blah blah blah  
*throw3* - blah blah blah  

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