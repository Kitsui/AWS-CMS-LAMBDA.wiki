Visitor Site settings

The visitor site pages interpret two JSON files on load to construct the page. The two Files come in the format bellow...

Site_Settings.json

site-settings : {
    website-url: String,
    menu-items : {


}


{
	page : {
		title : String,
		Content : String,
		UUID : String,
		meta-data : {
			description : String,
            keyWords : String
		},
		Script-src : String 
	}

}



site settings

site-settings : {
	site_name: String
	site_url: String
    nav-items : {
		title : {
			nav-item-title : String,
			nav-item-url : String // s3...bucket_name/object.json
		}
		...
	},
	meta-data : { 
		description: String
		keywords: String
	
	},
	header : { // image
		alt : String, 
		url : String
	}
	footer : {   asd  asda\s=dsa-\dasdj90jqw
		title : {
			nav-item-title : String,
			nav-item-url : String
		}
		...	
	}

}




(ID)_Page.json