==Work In Progress==
#Frontend JavaScript Interaction

##Links
The dashboard will display data by pulling it from a method specified by a link. Such a link looks like this.

```
<a href="#" data-method="getAllPosts" data-limit="20">Get 20 Newest Posts</a>
```
This will fetch the resource that can be reached at `<api url>/getAllPosts` and pass the JSON `{limit:20}`. You can define anything to be passed to the link by adding a `data-{desired-JSON-key}="{value-to-pass}"` to the link's attributes.

When the Dashboard fetches this, it expects to get back JSON in one of the following formats:

##What To Return
You should return a structured JSON document in one of the following formats:

###Table
To make a table return JSON like this:
```
{
  "status": "success",
  "page_title":"All Posts",
  "type": "table",
  "page_number": 1,
  "page_count": 5,
  "next_page_json": {
    "method": "getAllBlogs",
    "first_id": 6
  },
  "previous_page_json": {
    "method": "getAllBlogs",
    "first_id": 0
  },
  "cols": [
    "ID",
    "Title",
    "Content",
    "Posted Date",
    "Author"
  ],
  "rows": [
    {
      "ID": 1,
      "Title": "Title for post 1",
      "Content": "Content of post 1",
      "Posted Date": "2016-05-06",
      "Author": "Chocola <3"
    },
    {
      "ID": 2,
      "Title": "Title for post 2",
      "Content": "Content of post 2",
      "Posted Date": "2016-05-06",
      "Author": "Chocola <3"
    },
    {
      "ID": 3,
      "Title": "Title for post 3",
      "Content": "Content of post 3",
      "Posted Date": "2016-05-06",
      "Author": "Chocola <3"
    },
    {
      "ID": 4,
      "Title": "Title for post 4",
      "Content": "Content of post 4",
      "Posted Date": "2016-05-06",
      "Author": "Chocola <3"
    },
    {
      "ID": 5,
      "Title": "Title for post 5",
      "Content": "Content of post 5",
      "Posted Date": "2016-05-06",
      "Author": "Chocola <3"
    }
  ]
}
```
This will make a table with five columns named: ID, Title, Content, Posted Date & Author and five rows. 

The response indicates that this is the first page in a series of five.

The response tells the frontend to make the title of the page "All Posts". 

/* WIP */
A "Next Page" link will be generated for the user, and when it is clicked, the array given by "nextpagejson" will be posted to the API to get the next page of links. A "Previous Page" link will be provided to the user, and when it is clicked, the "previouspagejson" array will be posted to the api to generate the next page. Either of these can be omitted to hide the relevant links.
/* /WIP */
###Thumbnails

###Free HTML

##Adding To Top Menu
When the admin panel is first loaded, it POSTs a request for the "topmenu" method and fetches the links to be displayed in the top menu from there. You can edit these items by editing topMenu.py.

##Handling Errors
If the response is not successful, you can return json akin to this:
```
{
  "status": "error",
  "errormessage": "Cosmic rays prevented this thing from doing the other thing."
}
```
The text given by `errormessage` will be shown to the user and they will be given the option to try posting the JSON again (?). There are a few errors which will generate a specific response.
```
{
  "status": "error",
  "action": "login",
  "errormessage": "You are not logged in."
}
```
The above will trigger the frontend to attempt to log in the user.