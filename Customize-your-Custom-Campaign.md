# Customize your Custom Campaign

This section covers a few more topics that may help you customize your custom campaign.
These are not required but may be helpful for you.

## More custom campaign customization

To fit your theme better, you may want to change more than just the campaign parts. \
Please note, although these options exist, I highly recommend using **modifiers** instead. \
Modifiers support 99% of these options and offer even more! Check the bottom section for modifiers.\
But if you prefer the old method or want an explanation for some options, you can learn them here. \
So, let us see how to customize your custom campaign directly.

First, let's see how to modify the campaign days and the desktop date.

Here is an example to show different types of days when loading into the main game.
These will show up on their corresponding day based on the order.
The first item in the list corresponds to the first day, the second item to the second day, etc.

```JSON
"custom_campaign_days_names": ["First Day", "Second Day", "Third Day", "Fourth Day", "Last Day"]
```

It is best to have one element for each day to avoid any non-fitting days.

Now, you might also be interested in how to change the day on the desktop. To do so, provide the following:

```JSON
"start_year": 1987
"start_month": 11
"start_day": 15
```

With these 3 options, you can set the start date to any preferred day.
Please note, due to how the game is coded, that the first day is 1 day after the start day.
So if you wish for your game to start on the 15th, provide your start day as the 14th instead.

Some may have noticed that the date format is from the United States.
So if you prefer the European date format instead, you can use the following option:

```JSON
"use_europe_date_format": true
```

After using these options, you may get a result similar to:

<img width="348" height="79" alt="image" src="https://github.com/user-attachments/assets/1a53cbfe-040a-45a2-ac05-f936e2fbe52c"/>

You can also provide options to change the desktop loading screen. \

```JSON
"custom_campaign_loading_desktop_text1": ["First Text loading", "First Text loading.", "First Text loading..", "First Text loading..."],
"custom_campaign_loading_desktop_text2": ["Second Text loading", "Second Text loading\nSecond Text loading 2"]
```

![Desktop](https://github.com/user-attachments/assets/93191dc6-2179-44b3-92d0-7a81563fc972)

The loading screen will loop through the first list.
In this example, I added three dots to simulate it loading.
The second option contains the second part of the loading screen, showing the computer startup and login.
In this case, I only provided a dummy text. \
Note: **Any text** in the game you can provide uses [Rich Text Markup](https://docs.unity3d.com/Packages/com.unity.ugui@3.0/manual/StyledText.html),
so if you wish to customize it even further, use it at your heart's content!

A simpler option is the username on the desktop screen:

```JSON
"desktop_username_text": "Different_Username"
```

<img width="270" height="93" alt="image" src="https://github.com/user-attachments/assets/f25e2970-6243-4334-86e8-151a9605022a"/>

As the name suggests, it just changes the username to a different one. Fancy.

Now for a "more" fun part. How to modify the desktop background.
The background is split into two parts: first, the logo shown on top, and the actual background.
I will first show how to change the background first.

The background in the main game is changed every day and even has a custom one for finishing the game.
You can provide the different backgrounds for each day with:

```JSON
"custom_campaign_desktop_backgrounds": ["firstDayBackground.png", "secondDayBackground.png", "lastThirdDayBackground.png"],
"custom_campaign_desktop_game_finished_background": "IWONTHEGAMEimage.jpg",

"disable_green_color_on_desktop": true
```

Similar to how we provided options on how to change the different day names.
Each image in the list corresponds to its corresponding day.
If you wish to have a background for multiple days, just provide the same image. \
The second option, as the name suggests, is the background shown after beating your campaign.

Now for the third option. It is used to disable the green color filter over your image.
If you wish to show your image in its pure color, use this option.
But if you wish to keep the green CRT style of coloring, you can leave it on by not providing it.

Let us talk about the logo now. By default, it shows the Home Safety Hotline logo in the middle of your screen.
If you don't care about the logo or do not want it, you can simply disable it with:

```JSON
"disable_desktop_logo": true
```

If, however, you do wish to use it and even modify it, you can use the following options:

```JSON
"custom_desktop_logo_name": "weird_cat.png"
"custom_desktop_logo_transparency": 0.2627
```

The first option `custom_desktop_logo_name` provides the image for the logo.
The second option `custom_desktop_logo_transparency` is used to define how transparent the logo is supposed to be.
By default, it is set to `0.2627`.
So if you wish it less transparent, provide a higher number, and if you want it more transparent, provide a lower number.

If you set your background and logo to your heart's content, you should see a result similar to this (or not similar):

<div align="center"> 
<img width=75% height=75% alt="image" src="https://github.com/user-attachments/assets/7bb8470d-1836-4de8-b735-4cb35fb71589"/>
</div> 

Now, as you can see in the image, you can also change the main game's logo and text to a different one with:

```JSON
"rename_main_game_desktop_icon": "John Safety Hotline"
"main_game_desktop_icon_path": "pizza_cat.png"
```

And that covers all the custom campaign options.
Next up is how to add custom callers to your custom campaign so that you can finally test and see it work.


## Add custom emails into the campaign

Emails in the game appear on certain days or are unlocked by reaching a certain score in the campaign.

Adding custom emails is done the same way as adding a new custom caller.
You create a new file and add these required lines first:

```JSON
{
  "email_subject": "Title of the email here",
  "email_sender": "Sender of the email",
  "email_body": "Text that inside the email using any rich text markup features.",

  "email_custom_campaign_name": "Name of the campaign the email belongs to"
}
```

The first three lines define the email's subject, sender, and body.
These terms should be familiar if you have written an email before.
To attach the email to the custom campaign,
one must only add the line `email_custom_campaign_name` which adds the email to the custom campaign. \
Right now the mail is unlocked by default with no unlock condition.
To change that, you can provide the following lines:

```JSON
"email_unlock_day": 2,

"email_unlock_threshold": 90
```

With the option `email_unlock_day` you can specify on which day the email gets unlocked.
And if you combine it with the option `email_unlock_threshold`,
you can specify at what score from the previous day the email gets unlocked.
So if you had a score of 80%, and you set the threshold to 90, you will not unlock the email, and it won't show up.
This is similar to how the coupons are made in the main campaign.

Now, as you know, you can have a single image at the end of the email show up.
You can provide an image for the custom email with:

```JSON
"email_image": "image_at_the_end_of_the_email.png"
```

If you provided everything correctly, you should see an email like the following appear:

<img width=75% height=75% alt="image" src="https://github.com/user-attachments/assets/be11dfcf-e6ef-49fe-bef0-2142b22edbbd"/>

For those advanced, you can change emails in the main campaign (disabled by default) as well with the following line:

```JSON
"email_in_main_campaign": false
```

And that covers this small section. The next and last section will show you how to add videos on the desktop.

## Add custom videos into the campaign

Similar to creating a custom email, we must create a new file to define a video for the custom campaign.
You need to provide the following lines:

```JSON
"video_desktop_name": "Name of the video file on the desktop",
"video_file_name": "video_name.mp4",
"custom_campaign_attached": "Name of the campaign",
```

The first line defines the name of the file as it should appear on the desktop. \
You can make it appear as if it were an actual file or name it as you wish. \
The second line `video_file_name` defines the video file name.
You might have already done the same for the custom campaign end cutscenes.
The third line should be understood already, but it defines which campaign to be attached to.

Similar to emails, you may only want your video to appear on a specific day. You can do so with the following line:

```JSON
"video_unlock_day": 1
```

After creating a video, it should appear on the desktop like so:

<img width="219" height="199" alt="image" src="https://github.com/user-attachments/assets/ef244c3a-c0a2-41e4-86fe-87d33031bd0d"/>

And that should cover how to add a custom video to the custom campaign.

## Add custom music to your campaign

Adding custom music is done the same way as the previous sections:

```JSON
{
	"custom_campaign_attached": "Custom Campaign Name",
	"music_audio_clip_name": "MusicClip1.wav",
	
	"unlock_day": 0
}
```

The first 2 lines should be easy to understand. The first line provides the custom campaign to be attached to,
and the second line provides the audio clip to be heard.

The third line is a bit more complicated but similarly known. It sets when the music is allowed to play.
By default, any music is allowed to play from the first day.
If you increase the unlock days to any higher day, it will only play starting from that day, not any time before.

## Add custom ringtones to your campaign

Adding ringtones is also quite simple. For a simple ringtone, you can use the following basic structure:

```JSON
{
	"custom_campaign_attached": "RingtoneCampaign",

	"ringtone_audio_clip_name": "testRingtone.mp3",

	"unlock_day": 0
}
```
The first line defines the custom campaign this ringtone belongs to.
The second line provides the audio clip to be played, and the last line defines when this ringtone is unlocked.
Please note, if the unlock day is `0` then it will appear on every day.
If it is set to any other number than 0, it will play only on the provided day. You can change that behavior with:

```JSON
	"only_play_on_unlock_day": false
```

If set to false, it will make sure the ringtone plays beginning from that day onward and not just that single day.

If you wish to have a random ringtone for each day, you can also set the ringtone to be appended instead:

```JSON
	"is_append_ringtone": true
```

This will add the ringtone into a list, where one ringtone is picked randomly at the beginning of the day.
If you also wish to have the default ringtone be able to appear,
you can set the following option in your custom campaign JSON:

```JSON
	"do_not_account_default_ringtone": false
```

If you also wish to replace the "Network Down" ringtone,
you can simply use the following option to replace the warped ringtone:

```JSON
	"is_glitched_version": true
```

## Add custom themes to your campaign

One cool feature that you might want is custom themes!

Custom themes are very similar to in-game themes.
You can select them in the in-game settings, or you can make them the default theme for your campaign.

Here is a simple theme for your custom campaign. These are, as are all the other features,
contained in a separate JSON file:

```JSON
{
   "theme_custom_campaign_attached": "Quiet On Hallows Eve",
   "theme_name": "Default Custom Campaign Theme",
	
   "title_bar_color": [0.5, 1, 1],
   "menu_color": [0.325, 0.62, 0.263],
   "main_window_color": [0.596, 0.263, 0.62, 0.5],

   "entry_font_color": [0.62, 0.263, 0.263]
}
```

The first two lines should be easy to understand.
These define in which campaign to show your theme and the name of the theme.

The three lines after the first two define the color and are the main part of the theme.
Each element in the list (for example, `[0.325, 0.62, 0.263]`) represents one color.
We use the format RGBA (Red, Green, Blue, Alpha) (These can either be in 0-1 format (1 = 100% and 0 = 0%).
Or they can be in 0-255 format (255 = 100% and 0 = 0%)).
You can find many color pickers online to describe the color you want.
The alpha value defines the transparency of the color. You don't need to provide the alpha value,
but you can if you wish to use it.
The last color (`entry_font_color`) defines the color of the font for entries.
This can be helpful so that you can read it better.

To better understand each color, here is a small image describing each:

<img width="1870" height="1298" alt="WindowColors" src="https://github.com/user-attachments/assets/5ba6f815-9eac-477f-b7bb-8cd7d6f2b700"/>

Let us continue with a few more options that you might find interesting.
One of these is "conditional themes". These themes override a certain theme, but only on certain days.
For example, it might be appealing to use for turning every menu option red on the last day.
You can do so by adding these lines:

```JSON
"attached_to_theme": "Default Custom Campaign Theme",
"unlock_day": [0, 1]
```

The first option is to state that it should only override the theme called "Default Custom Campaign Theme".
This is to allow the user more freedom when choosing a theme and it not being forced upon the user.
Though you may not want the user to change the theme,
for that you can add the option inside your custom campaign option (not in the theme file):

```JSON
"disable_theme_dropdown": true
```

You can also set which theme is the default theme of your campaign with:

```JSON
"defaultTheme": "Default Custom Campaign Theme"
```

Now, if you are interested, you can also add your themes to the main campaign.
Please note, this will make it only appear in the main campaign!

```JSON
"theme_in_main_campaign": true
```

That is all for custom themes. Let us move to modifiers.

## Accuracy Caller

An accuracy caller is a caller that is only allowed to call if they pass certain accuracies.
To make a caller an accuracy caller, you can use the following option:

```JSON
"is_accuracy_caller": true
```

After you have done so, you can now also provide your criteria. 
Please note, you can pick between having one or multiple criteria. For a single criterion, here is a simple check:

```JSON
"accuracy_required": 0.3,
"use_total_accuracy": false,
"accuracy_check_type": "geq"
```

The first line defines what accuracy we check against. In this case, `0.3` refers to 30%. \
The second line defines if we wish to use the accuracy of the current day 
or if we wish to consider the total accuracy of the entire campaign.
The third and most important line defines what type of check we wish to perform. \
The following types of checks exist:

- `eq` : (Equal) The current accuracy must be equal to the provided (required) accuracy.
- `neq` : (Not equal) The current accuracy must not be equal to the provided accuracy.
- `geq` : (Greater than or equal) The current accuracy must be greater than or equal to the provided accuracy.
- `leq` : (Less than or equal) The current accuracy must be less than or equal to the provided accuracy.
- `none` : (None) A placeholder check. This check ignores the required accuracy. Used for testing.

It is also possible to have multiple checks. For this, you can simply provide them in a list manner:

```JSON
"accuracy_required": [0.3, 0.1, 0.9, 0.8],
"use_total_accuracy": true,
"accuracy_check_type": ["geq", "neq", "eq", "eq"]
```

In the above case, we have 4 different checks. The first check will check for greater than or equal to 30%. \
The second check will also check if the current accuracy is not equal to 10%. And so on.

Each check must be true for the caller to appear. If any of them fail, the caller will call.

As you might have noticed, the total accuracy only provided a single `true`. \
If you only provide a single `true` for `"use_total_accuracy"`,
it means that every single check in the list will use the total accuracy. \
If you wish for each single check to have a different accuracy check,
you can also provide them in a list manner, like so:

```JSON
"accuracy_required": [0.3, 0.1, 0.9, 0.8],
"use_total_accuracy": [true, false, true],
"accuracy_check_type": ["geq", "neq", "eq", "eq"]
```

Please note, the total accuracy is optional. You don't have to provide the total accuracy for all 4. \
In the above case, we only provide 3. The 4th check will use the default value (`false`).

That covers accuracy callers.

## Add custom modifiers to your campaign

Modifiers allow you to modify certain aspects of the game. They can be applied globally or on certain days only.
Please be aware that if you have a modifier that is active on one day, it will override any global modifiers.
The simplest modifier you can make is:

```JSON
{
	"modifier_custom_campaign_attached": "Campaign Name without any typos"
}
```

Similar to the campaign options, you can provide most of these options in modifiers.
Here are a few options. For all available options,
please check the [documentation](https://github.com/Gasterbuzzer/NewSafetyHelp/wiki/Documentation).

```JSON
{
        "desktop_username_text": "Bob",
        "desktop_logo_image_name": "test.png",
        "desktop_background_color": [0, 0.5, 0.5],
        "entry_browser_state": false
}
```

The first line should already be known. It defines the username that is shown on the desktop.
The second line defines the logo seen on the desktop over the background picture.
The third option (NEW!) allows you to change the color of the background.
The last line simply enables/disables the entry browser for that day.

Now, similar to the themes, you can set your modifiers to only appear on certain days. This can be done via:

```JSON
"unlock_day": [4, 5, 6]
```

Each day in the list means that the modifier will only work on that day. You can have multiple modifiers for each day.
Just know that "general" modifiers
(modifiers that don't have an unlock day provided) are overwritten by "conditional" modifiers
(Modifiers that only appear on certain days).
Overlapping modifiers are handled by the first that comes, so avoid any conflicts if possible.

Also be aware, I have not listed all options here, but if you go over to the list (next page),
you will see that there are many options that you may be interested in.

## Advanced Settings

This small section is meant for more complicated features that may not be needed.
So you can skip this section and not miss anything major.

If you haven't seen it yet, you can set the game to skip some loading screens and videos. 
You can do so by enabling them in the in-game options. 
Simply open your options, scroll down, and enable the first three checkboxes.
You can also find the "in-game reload" button at the very bottom.  \
This allows you to reload the JSONs from inside the game without needing to restart everything. \
You can also enable some of the DEBUG logs if you require. \
The debug logs allow seeing what the mod is doing internally to handle some of the more complicated scenarios. \
Here below you can find the same instructions but as an image:

![Image to Find Setting Options](images/FindSettings.png)

If you are running on an older version or something broke, you can set these settings manually.
I, however, recommend using the in-game settings to enable these features.

If you navigate from your games folder to _UserData_, you should be able to see a file named _MelonPreferences.cfg_:

<img width="687" height="131" alt="image" src="https://github.com/user-attachments/assets/188654db-e070-421e-97a8-b0d28a74a307"/>

Inside this file, you should be able to find the line:

```CFG
[MainModSettings]
SkipComputerScene = false
```

Here simply change the `false` to `true` and now you won't have to watch the initial scene every time.

## Section End

That wraps up this section. \
If you have any other questions, feel free to message me. \
If you want every option displayed in a cleaner matter, you can check the
[documentation](Documentation) for a list of all used and available features. \
In any case, if you want a feature that isn't added yet, don't be afraid to ask! This isn't all there will be. \
Anyway, have fun creating your campaigns!