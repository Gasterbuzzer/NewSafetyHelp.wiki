# Your first Custom Campaign

This following section will cover all the basics on how to create a custom campaign for **NewSafetyHelp**.\
Please be aware, that this will require some [basic entry creation](Your-first-Entry) knowledge. \
I will be skipping the syntax and [installation](Installation) in this custom campaign part. \
So, if you haven't made your first entry yet, be sure to check it out first. 

## Creating the custom campaign

We will first see how the custom campaign is defined and then how to add entries, calls, emails and videos to it. \
Similar to how we created a simple entry, we also have to create a `.json` file in a folder. This will contain the options and settings for your custom campaign.

A simple custom campaign should look like this (Don't forget the braces `{}`, commas `,`, the quotation marks `""` and the colon `:`):

```JSON
{
	"custom_campaign_name": "Custom Campaign Name",

	"monster_description": "A monster description",
	"monster_portrait_image_name": "image_of_a_monster.png",

        "access_level": 0
}
```