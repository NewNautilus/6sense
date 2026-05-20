[6sense](https://apify.com/canadesk/6sense?fpr=data)

🏆 Easily find detailed information for any technology!

## Input

- Keyword (array)

A list of search terms for software. For example: ["salesforce", "hubspot"].
- Delay (integer)

Waiting time between requests. Make sure to use a proxy as well.

## Output

This example is truncated. Raw data is returned from 6sense.

Example for [https://www.6sense.com/tech/sales-force-automation/salesforce-crm-market-share](https://www.6sense.com/tech/sales-force-automation/salesforce-crm-market-share).

```
{
	"keyword": "salesforce crm",
	"data": {
		"summary": {
			"name": "Salesforce",
			"description": "Salesforce is a cloud-based customer relationship management (CRM) platform that helps businesses manage sales, customer service, marketing, and more",
			"category": "Sales",
			"subcategory": "CRM Platforms",
			"customers": 119879,
			"rank": 1,
			"image": "https://d2r9phh2n9g4lt.cloudfront.net/website/product-images/Salesforce.jpg"
		},
		"content": {
			"tech_meta_seo_url": "salesforce-crm-market-share",
			"sub_cat_meta_seo_url": "sales-force-automation",
			"subcategory": "Sales Force Automation",
			"name": "Salesforce CRM",
			"name_completion": "Salesforce CRM",
			"category": "Sales",
			"subcategory_completion": "Sales Force Automation",
			"tech_cleaned_url": "salesforcecrm",
			"cat_meta_seo_url": "sales",
			"description": "Salesforce.com, Inc. is an American cloud computing company headquartered in San Francisco, California. Though its revenue comes from a customer relationship management (CRM) product, Salesforce also sells commercial applications of social networking through acquisition and internal development.",
			"tech_profile_image_url": "https://d2r9phh2n9g4lt.cloudfront.net/website/product-images/Salesforce_CRM.jpg",
			"type": "technology",
			"domains": 116192,
			"tech_rank": 1,
			"compPrevData": {
				"data": [
					{
						"company_id": "5c3b0141d55ae49f1b7796ec",
						"company_name": "Netflix",
						"company_size": "10,000+",
						"city": "Los Gatos",
						"state": "California",
						"country": "United States",
						"facebook_url": "facebook.com/netflix",
						"twitter_url": "twitter.com/netflix",
						"linkedin_url": "linkedin.com/company/netflix",
						"crunchbase_url": "https://www.crunchbase.com/organization/netflix",
						"homepage_url": "netflix.com"
					},
					{
						"company_id": "5c3b0601d55ae49f1b7e8584",
						"company_name": "Shiseido",
						"company_size": "10,000+",
						"city": "Tokyo",
						"state": "Tokyo",
						"country": "Japan",
						"facebook_url": "https://www.facebook.com/ShiseidoGinzaTokyo/?brand_redir=150784877603",
						"twitter_url": "twitter.com/shiseidousa",
						"linkedin_url": "linkedin.com/company/shiseido",
						"crunchbase_url": "https://www.crunchbase.com/organization/shiseido",
						"homepage_url": "shiseido.com"
					},
					...
				],
				"total": 116187
			},
			"countryHeatMap": [
				{
					"key": "United States",
					"doc_count": 64089,
					"code": "US",
					"percentage": "65.84"
				},
				{
					"key": "United Kingdom",
					"doc_count": 8409,
					"code": "GB",
					"percentage": "8.64"
				},
				...
			],
			"companySize": {
				"data": [
					{
						"key": "20 - 49",
						"doc_count": 27709
					},
					{
						"key": "100 - 249",
						"doc_count": 24272
					},
					...
				]
			},
			"productCategories": [
				{
					"key": "Marketing",
					"doc_count": 1642
				},
				{
					"key": "Education",
					"doc_count": 1592
				},
				...
			],
			"subcat_countryHeatMap": {
				"data": [
					{
						"key": "United States",
						"doc_count": 204272,
						"code": "US"
					},
					{
						"key": "United Kingdom",
						"doc_count": 27968,
						"code": "GB"
					},
					...
				],
				"total": 199
			},
			"subcat_companySize": {
				"data": [
					{
						"key": "20 - 49",
						"doc_count": 92000
					},
					{
						"key": "0 - 9",
						"doc_count": 77954
					},
					...
				],
				"total": 264165
			},
			"subcat_productCategories": {
				"data": [
					{
						"key": "Marketing",
						"doc_count": 6299
					},
					{
						"key": "Digital Marketing",
						"doc_count": 5096
					},
					...
				],
				"total": 475788
			},
			"adds_this_month": 1559,
			"deleted_this_month": 742,
			"name_label": "Salesforce CRM",
			"subcategory_label": "Sales Force Automation",
			"category_label": "Sales",
			"categoryObj": [
				{
					"_index": "website_technology_2025_02_20",
					"_type": "_doc",
					"_id": "5bb4165c1e3d6672781bdbf9",
					"_score": null,
					"_source": {
						"cat_meta_seo_url": "sales",
						"adds_this_month": 488,
						"tech_cleaned_url": "activecampaign",
						"domains": 56261,
						"sub_cat_meta_seo_url": "sales-force-automation",
						"type": "technology",
						"subcat_countryHeatMap": {
							"total": 199,
							"data": [
								{
									"doc_count": 204272,
									"code": "US",
									"key": "United States"
								},
								{
									"doc_count": 27968,
									"code": "GB",
									"key": "United Kingdom"
								},
								...
							]
						},
						"tech_profile_image_url": "https://d2r9phh2n9g4lt.cloudfront.net/website/product-images/ActiveCampaign.jpg",
						"tech_meta_seo_url": "activecampaign-market-share",
						"subcat_companySize": {
							"total": 264165,
							"data": [
								{
									"doc_count": 92000,
									"key": "20 - 49"
								},
								{
									"doc_count": 77954,
									"key": "0 - 9"
								},
								...
							]
						},
						"name": "ActiveCampaign",
						"subcat_productCategories": {
							"total": 475788,
							"data": [
								{
									"doc_count": 6299,
									"key": "Marketing"
								},
								{
									"doc_count": 5096,
									"key": "Digital Marketing"
								},
								...
							]
						},
						"deleted_this_month": 249,
						"subcategory": "Sales Force Automation",
						"category": "Sales",
						"tech_rank": 2
					},
					"sort": [
						56261
					]
				},
				...
			],
			"competitorCount": 149,
			"domain_total": 380144,
			"relatedsubCategoryList": [
				{
					"_index": "website_technology_2025_02_20",
					"_type": "_doc",
					"_id": "5e9ee30bdd6d9a01bbbd0281",
					"_score": 8.185261,
					"_source": {
						"sub_cat_meta_seo_url": "crm-platforms",
						"subcategory": "CRM Platforms"
					}
				},
				...
			],
			"top_alternative_first": "ActiveCampaign",
			"top_alternative_second": "Pardot",
			"metaData": {
				"title": "Salesforce CRM - Market Share, Competitor Insights in Sales Force Automation",
				"metaTitle": "Salesforce CRM - Market Share, Competitor Insights in Sales Force Automation",
				"metaDescription": "Check Salesforce CRM software market share in 2025, top Salesforce CRM technology alternatives & competitors in Sales Force Automation & customer insights.",
				"metaKeywords": "Salesforce CRM - Market Share, Top Competitors & Customers Insights",
				"url": "https://www.6sense.com/tech/sales-force-automation/salesforce-crm-market-share",
				"og_img": "https://d33057b1ujmo0c.cloudfront.net/sales_website/icons_v2/demandmatrix_header_image.webp"
			}
		},
		"faq": [
			{
				"question": "Who are the top Salesforce CRM competitors?",
				"answer": "Salesforce CRM’s Top competitors in the sales-force-automation category are ActiveCampaign, Pardot, Leadfeeder. You can view a full list of Salesforce CRM competitors <a href=/tech/sales-force-automation/salesforce-crm-market-share#section_6> here</a>. 6sense uses advanced data mining and AI algorithms to track customers and <a href=/tech/sales-force-automation/salesforce-crm-market-share#section_3> competitors </a> of Salesforce CRM and 40,000 other technologies on the internet. You can also compare Salesforce CRM and its feature with top competitors here : <a href=/tech/sales-force-automation/salesforcecrm-vs-activecampaign> Salesforce CRM vs ActiveCampaign</a> <a href=/tech/sales-force-automation/salesforcecrm-vs-pardot> Salesforce CRM vs Pardot</a> <a href=/tech/sales-force-automation/salesforcecrm-vs-leadfeeder> Salesforce CRM vs Leadfeeder</a>."
			},
			{
				"question": "What is Salesforce CRM customer distribution based on company size?",
				"answer": "The majority of Salesforce CRM’s customers for the sales-force-automation category fall in the company size of 20 - 49 employees (27,709 companies). You can view a distribution chart of Salesforce CRM customers by company size <a href=/tech/sales-force-automation/salesforce-crm-market-share#section_6> here</a>."
			},
			...
		]
	}
}
```

## Support

Open a new issue for bugs, please share your Run URL and Input 🎈