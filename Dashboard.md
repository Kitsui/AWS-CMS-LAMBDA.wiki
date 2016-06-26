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

###Thumbnails

###Free HTML

##Adding To Top Menu
When the admin panel is first loaded, it reaches out to /topMenu and fetches the links to be displayed in the top menu from there. You can edit these items by editing topMenu.py.