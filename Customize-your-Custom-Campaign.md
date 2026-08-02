# Customize Your Custom Campaign

This section covers a few more topics that may help you customize your custom campaign.
These are not required but may be helpful for you.

---

## More custom campaign customization

To fit your theme better, you may want to change more than just the campaign parts. \
Please note, although these options exist, I highly recommend using **modifiers** instead. \
So after you have understood the basics of making changes to your custom campaign, I would highly recommend checking out
the modifiers section at the bottom of this page.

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

After using these options, you may get a result similar to the following:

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
so if you wish to customize it even further, use it to your heart's content!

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
You can provide the different backgrounds for each day with the following:

```JSON
"custom_campaign_desktop_backgrounds": ["1stDayBackground.png", "2ndDayBackground.png", "last3rdDayBackground.png"],
"custom_campaign_desktop_game_finished_background": "IWONTHEGAMEimage.jpg",

"disable_green_color_on_desktop": true
```

Similar to how we provided options on how to change the different day names.
Each image in the list corresponds to its corresponding day.
If you wish to have a background for multiple days, just provide the same image. \
The second option, as the name proposes, is the background shown after beating your campaign.

Now for the third option. It is used to disable the green color filter over your image.
If you wish to show your image in its pure color, use this option.
But if you wish to keep the green CRT style of coloring, you can leave it on by not providing it.

Let us talk about the logo now. By default, it shows the Home Safety Hotline logo in the middle of your screen.
If you don't care about the logo or do not want it, you can simply disable it with the following:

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

Now, as you can see in the image,
you can also change the main game's logo and text to a different one with the following:

```JSON
"rename_main_game_desktop_icon": "John Safety Hotline"
"main_game_desktop_icon_path": "pizza_cat.png"
```

### Change Wait Time

You can also change the wait time between the callers with the following option:

```JSON
"waiting_time": 60
```

Which will set the wait time between the callers to 1 minute (`60` seconds).

You can also provide a range to wait for:

```JSON
"waiting_time": [5, 30]
```

Here we see that we have a wait time between `5` and `30` seconds. (Which is coincidentally how the base game does it).

Now, if you wish to choose between set values and not in between, simply provide them in this manner:

```JSON
"waiting_time": [5, 10, 15, 20, 25, 30]
```

So, if you provide three or more values, it will instead pick one of the elements in the list. \
So it could either be 5 seconds or 10 seconds or even 30 seconds, but no in-between values.

And that should cover most of the important bits and pieces of customizing your campaign.

Please note that not everything has been listed here. \
For the complete list, check out the [documentation](Documentation). \
Next up is how to add custom emails to your custom campaign.

---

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

You can also provide a video instead of an image via the following:

```JSON
"email_animated_image": "video_of_dancing_cat.mp4"
```

If you provided everything correctly, you should see an email like the following appear:

<img width=75% height=75% alt="image" src="https://github.com/user-attachments/assets/be11dfcf-e6ef-49fe-bef0-2142b22edbbd"/>

Before we take a look into the complicated things of emails. Here are a few options you might be interested in:

The first one simply states that the email only unlocks after the player has beaten the game:

```JSON
"unlock_when_game_finished": true
```

You are also able to set the image at the end to be clickable and open a link in the browser via the following:

```JSON
"email_click_url": "www.google.de"
```

Please be aware that this shouldn't be used to open up unwanted or even malicious pages. \
There are checks in place that attempt to prevent this, but please use this responsibly.

### Advanced Emails

Now that you have created an email. You may be wondering on how to check for more than just a simple threshold. \
For this, simply head down to the
[Advanced Accuracy Checks and Caller Requirements](Customize-your-Custom-Campaign#advanced-accuracy-checks-and-caller-requirements)
section. \
There you will see how to check for accuracy on specific days and even check if a caller was correctly answered or not
for an email to unlock.

If you already understood the advanced accuracy checks, 
here is an example of an email that only unlocks if the player got a score 
of 100% (`1.0`) on day `5` and answered the fifth caller (`4`) correctly and got the tenth (`9`) caller wrong:

```JSON
{
  "email_subject": "Title of the email here",
  "email_sender": "Sender of the email",
  "email_body": "Text that inside the email using any rich text markup features.",

  "email_custom_campaign_name": "Name of the campaign the email belongs to",
  
  "email_required_accuracy": 1.0,
  "email_accuracy_days": 5,
  "email_accuracy_check_type": "geq",
  
  "email_caller_requirement_ids": [4, 9],
  "email_caller_requirement_should_be_correct": [true, false]
}
```

Now, for those advanced, you can change emails in the main campaign (disabled by default) with the following line:

```JSON
"email_in_main_campaign": false
```

And that covers the email section. The next and last section will show you how to add videos on the desktop.

---

## Add custom videos into the campaign

Similar to creating a custom email, we must create a new file to define a video for the custom campaign.
You need to provide the following lines:

```JSON
{
  "video_desktop_name": "Name of the video file on the desktop",
  "video_file_name": "video_name.mp4",
  "custom_campaign_attached": "Name of the campaign"
}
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

You can also set the custom video to unlock after one has beaten the game by adding this line:

```JSON
"video_unlock_when_game_finished": true
```

Now, similar to custom emails, you may also want to check for advanced accuracies or for specific callers.

I won't be covering it again, but you can read up on it in the 
[Advanced Accuracy Checks and Caller Requirements](Customize-your-Custom-Campaign#advanced-accuracy-checks-and-caller-requirements)
section, which shows how to implement it for custom emails.

If you already understood it, here is an example of a custom video and its requirements:

```JSON
{
  "video_desktop_name": "Name of the video file on the desktop",
  "video_file_name": "video_name.mp4",
  "custom_campaign_attached": "Name of the campaign",

  "video_unlock_day": 1,
  
  "video_required_accuracy": [0.5, 1.0],
  "video_accuracy_days": [3, 4],
  "video_accuracy_check_type": ["leq", "eq"],
  
  "video_caller_requirement_ids": 5,
  "video_caller_requirement_should_be_correct": true
}
```

And that should cover how to add a custom video to the custom campaign.

---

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

If you don't wish that to happen, you can set the music to only play on unlock day:

```JSON
"only_play_on_unlock_day": true
```

---

## Add intermission music to your campaign

Similar to custom music, you can add intermission music. 
Intermission music is music that plays between the callers, meaning while we are waiting for the next caller to call.

For this, simply create a new file with:

```JSON
{
  "custom_campaign_attached": "Custom Campaign Name",
  "music_audio_clip_name": "MusicClip1.wav",
  
  "unlock_day": 0,

  "is_intermission_music": true
}
```

The first three lines are the same as in custom music, 
the new (fourth line) defines the music to be an intermission music.

You can also define a start and end range for the intermission music. 

You can either set a static start/end point by providing a single value:

```JSON
"start_range": 10,
"end_range": 90
```

If you provide at most two values, it will instead choose between the two values:

```JSON
"start_range": [10, 20],
"end_range": [70, 90]
```

If you provide three or more values, it will instead pick one of the points inside the list:

```JSON
"start_range": [5, 20, 40, 50],
"end_range": [20, 70, 90]
```

That covers how to create intermission music.

---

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

You can also set the ringtone to have a certain chance to appear instead of having the same chance as all other ringtones.
(Please note that this requires `"is_append_ringtone"` to be `true`.)

Here you can see how to set the ringtone to have a 50% chance to be picked.

```JSON
"ringtone_chance": 0.5
```

Please note, it's recommended to have all ringtones to add up to `1.0` (100%). \
If we exceed the 100%, it will shift the chances. \
If we, for example, have one ringtone with a chance of `1.0` and another with `0.5`, 
it will actually mean that the first ringtone has a chance of 66.6% and the second ringtone has a chance of 33.3%. \
This is because `0.5/1.5` is `0.33` (Since the total probability is 150%).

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

---

## Add custom text files to your campaign

Similar to video files, you can add text files on the desktop:

```JSON
{
  "custom_campaign_attached": "SecretCampaign",

  "text_file_desktop_name": "secrets_v2",
  
  "text_file_contents": "This is text inside the text file. You can see it, if you open the text file in-game.",

  "text_file_unlock_day": 0
}
```

The first line defines the custom campaign this text file belongs to.
The second line is the desktop label name. 
And the third line contains the contents of the text file.

The last line `"text_file_unlock_day"` simply defines from which day onward this text file will appear on the desktop.

You can also set the text file to unlock after the game has been beaten:

```JSON
"text_file_unlock_when_game_finished": true
```

Now, similar to emails and video files, you can have more control over the unlock behavior of
your text file via the advanced accuracy checks.
If you haven't yet, you can read up on how to check for more advanced accuracies in the following section:

[Advanced Accuracy Checks and Caller Requirements](Customize-your-Custom-Campaign#advanced-accuracy-checks-and-caller-requirements)

Assuming you understand it, here is a small example of a text file with advanced checks:

```JSON
{
  "custom_campaign_attached": "SecretCampaign",

  "text_file_desktop_name": "secrets_v2",
  
  "text_file_contents": "This is text inside the text file. You can see it, if you open the text file in-game.",

  "text_file_unlock_day": 0,
  
  "text_file_required_accuracy": [0.1, 0.1],
  "text_file_accuracy_days": [5, 6],
  "text_file_accuracy_check_type": ["leq", "geq"],
  
  "text_file_caller_requirement_ids": [5, 6],
  "text_file_caller_requirement_should_be_correct": [false, false]
}
```

That covers everything on custom text files.

---

## Add a custom cutscene to your campaign

Now, by default, the game can only have one cutscene, or in other words, one ending.

So, if you wish to have multiple ending cutscenes, you simply define multiple cutscenes.

Here is an example of a simple custom cutscene:

```JSON
{
  "cutscene_custom_campaign_name": "SecretCampaign",

  "custom_cutscene_video_file": "video_name.mp4"
}
```

Custom cutscenes work by having different priorities and requirements.

First, let us see how to set the priority of each cutscene:

```JSON
"custom_cutscene_priority": 3
```

The higher the value, the higher the priority. If a cutscene has a higher priority, it will be checked first.
Later cutscenes with lower priority may overwrite the ones with higher-priority,
as they are checked after the higher priority ones.

Now, for the important part. Since custom cutscenes are dependent on certain criteria, one sort of requires providing those.
Similar to the custom emails, custom text files, and custom desktop videos, one provides these criteria via the
[Advanced Accuracy Checks and Caller Requirements](Customize-your-Custom-Campaign#advanced-accuracy-checks-and-caller-requirements)
.

The above section shows an example for custom emails,
but these do work similarly with custom cutscenes, just different keys.

Here is an extensive example of a custom cutscene:

```JSON
{
  "cutscene_custom_campaign_name": "SecretCampaign",

  "custom_cutscene_video_file": "video_name.mp4",
  
  "custom_cutscene_required_accuracy": [0.5, 1.0],
  "custom_cutscene_accuracy_days": [8, 9],
  "custom_cutscene_accuracy_check_type": ["geq, geq"],
  
  "custom_cutscene_caller_requirement_ids": 57,
  "custom_cutscene_caller_requirement_should_be_correct": true
}
```

The above example says, in other words: 
Only show this ending if the user got at least a score of 50% (`0.5`) on day `8` and a score of 100% (`1.0`) on day `9`. \
And also make sure that this ending only shows if the player got the 58th (ID: `57`) caller correctly.

Please be aware, if you define a custom campaign this way, it will override the main campaign cutscene value. \
Custom cutscenes are meant to replace the normal cutscene system. \
So if you want two different endings, either A: Set the main campaign cutscene and then create a custom cutscene. \
Or B: Create two custom cutscenes and don't define any in the main campaign.

---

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
This is to allow the user more freedom when choosing a theme and not have it be forced upon the user.
Though you may not want the user to change the theme,
for that you can add the option inside your custom campaign option (not in the theme file):

```JSON
"disable_theme_dropdown": true
```

You can also set which theme is the default theme of your campaign with:

```JSON
"default_theme": "Default Custom Campaign Theme"
```

Now, if you are interested, you can also add your themes to the main campaign.
Please note, this will make it only appear in the main campaign!

```JSON
"theme_in_main_campaign": true
```

That is all for custom themes.

---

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

Each check must be true for the caller to appear. If any of them fail, then the caller will be skipped.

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

Please note, that the total accuracy is optional. You don't have to provide the total accuracy for all 4. \
In the above case, we only provide 3. The 4th check will use the default value (`false`).

Now, if you use the accuracy of the day instead of the total accuracy,
you may notice, that the accuracy only counts for callers up to that caller.

If you don't want that and want the accuracy to count the total day and not just up to the current caller, 
simply add this line:

```JSON
"accuracy_caller_count_total_day_instead": true
```

This will ensure that the accuracy will count all the callers in the day, even if they have not been called yet.

That covers all about accuracy callers.

---

## Timed Caller

A timed caller is a special type of caller that is timed. \
The player only has a given amount of time to answer the timed caller or else the call will be forcefully ended. \
If not answered in time, it means that the player got the caller wrong.

To create a timed caller, simply have a caller with an entry and add these two lines:

```JSON
"is_timed_caller": true,
"timed_caller_duration": 60,
```

The first line is required for a caller to be a timed caller. \
The second line defines how much time a player has to answer the caller before the call ends.

Please note, that by default the timed caller will use a label / digit display to display the remaining time. \
If you wish to instead have an analog clock, simply provide this line in any 
[modifier](Customize-your-Custom-Campaign#add-custom-modifiers-to-your-campaign):

```JSON
"use_clock_instead_of_timer": true
```

---

## Custom 3D Computer Screen

The base game and the DLC both use a nice 3D computer screen. \
To replicate the same behavior in custom campaigns, one can also define custom ones for your custom campaign.

For this to work, we first need to disable them from being skipped in the custom campaign file via:

```JSON
"skip_3D_computer_screen": false
```

Next, we create a new JSON file containing the 3D computer screen. 

Here is a small example, though note there are many more options for that. 
Please check the [documentation](Documentation#custom-3d-computer-screen) to see them all.

```JSON
{
  "computer_3D_screen_custom_campaign_attached": "Name of your campaign",

  "title_logo": "Title Logo.png",
  "title_text": ["Don't press any key!", "", "Don't press any key!"],
  
  "computer_3D_screen_main_light_color": [255, 0, 0],
  "disable_computer_3D_screen_main_light": false,

  "disable_computer_screen_object": true,

  "computer_3D_screen_music_clip_name": "testing.mp3",
  "computer_3D_screen_music_volume": 0.07,

  "computer_3D_screen_skip_click_wait_time": true
}
```

The first option should be familiar. It sets which campaign it is for.

The second and third lines define the title logo and the small text below it. 
For the title text, please note that it will cycle through the different text.

The next line is more interesting, as it defines what color the main light is supposed to have (here, very red).
You may also decide to disable it if you do not want it by setting the next line to `true`.

The line after that, we disable the computer screen from appearing in the scene,
the same can be done for the other objects in the scene.

After that, we set the music to a custom music file and set the volume to 10%. 
Please note, the music can be quite loud, so avoid big values.

And the last line is a bit special. 
By default, the game waits for 1.2s before allowing the user to click and skip the screen.
You may not want this behavior, so you have the option to skip the wait time.

---

## Link App

A link app is a special type of desktop program. \
It opens a link in the default browser when opening the program.

For this, simply create a new JSON file containing this basic structure:

```JSON
{
  "link_app_custom_campaign_name": "Name of your campaign",

  "link_app_desktop_name": "Random Desktop Name",
  
  "link_app_click_url": "https://www.google.de",
  
  "link_app_desktop_icon": "link_app_image.png",
  
  "link_app_unlock_day": 5
}
```

The first line defines for which campaign the link app should be in.

The second line defines the name that it should appear on the desktop.

The third line defines the link it should open when pressed. \
Please note that NewSafetyHelp will try to block any unsafe links, so if your link doesn't work, it was probably
flagged.

The fourth line is for defining the image the link app will use on the desktop.

Now, you can also set the link app to unlock only under very certain conditions. 
The simplest is to set an unlock day (`"link_app_unlock_day": 5`). \
You may however want to go into more detailed unlock conditions.

For this, you may use the following options:

```JSON
"link_app_unlock_when_game_finished": true,

"link_app_required_accuracy": [0.1, 0.1],
"link_app_accuracy_days": [5, 6],
"link_app_accuracy_check_type": ["leq", "geq"],

"link_app_caller_requirement_ids": [5, 6],
"link_app_caller_requirement_should_be_correct": [false, false]
```

The first option `"link_app_unlock_when_game_finished"` sets the link app to require the player to have beaten the
custom campaign for it to unlock.

The next few lines are a bit more complicated. For this, I recommend first checking out
the [Advanced Accuracy Checks and Caller Requirements](Customize-your-Custom-Campaign#advanced-accuracy-checks-and-caller-requirements)
which covers these options in detail.

For now, however, I will quickly explain what this example is doing.

The line `"link_app_required_accuracy": [0.1, 0.1],` defines that for the first two defined days `[5, 6]`
the player must have had a score less than 10% for the fifth day and greater or equal for the sixth day.

The `"link_app_caller_requirement_ids"` line defines the required caller conditions.

For this link app to unlock, it requires the player to have gotten the fifth and sixth callers wrong (`[false, false]`).

---

## Advanced Accuracy Checks and Caller Requirements

More often than we sometimes like, we may wish to check more than just a generic accuracy. \
Or we may wish for something to unlock only if we get a certain caller correct.

For this, we can use accuracy checks and caller requirements. \
As of writing, it is possible to do so for: Custom Emails, Custom Video Files, Custom Text Files, Custom Cutscenes, 
and Accuracy Callers.

In this section, we will cover how these work and how to use them. \
Please be aware that this differs for each different type. \
So a custom email may use `"email_required_accuracy"`, while a custom text file may use `"text_file_required_accuracy"`.

So let us see how to add more complicated requirements for emails as an example. \
_Please note, you can pick between having one or multiple criteria._

For a single criterion, here is a simple check:

```JSON
"email_required_accuracy": 0.3,
"email_accuracy_days": 4,
"email_accuracy_check_type": "geq"
```

The first line defines what accuracy we check against. In this case, `0.3` refers to 30%. \
The second line `"email_accuracy_days"` asks for which day we want to check against.
In other words, we wish for 30% on day 4.
The third and most important line defines what type of check we wish to perform. \
Since we may wish to have greater or lesser than the required accuracy. \
The following types of checks exist:

- `eq` : (Equal) The accuracy of the provided day must be equal to the provided (required) accuracy.
- `neq` : (Not equal) The accuracy of the provided day must not be equal to the provided accuracy.
- `geq` : (Greater than or equal) The accuracy of the provided day must be greater than or equal to the provided accuracy.
- `leq` : (Less than or equal) The accuracy of the provided day must be less than or equal to the provided accuracy.
- `none` : (None) A placeholder check. This check ignores the required accuracy. Used for testing. (Always true)

It is also possible to have multiple checks. For this, you can simply provide them in a list manner:

```JSON
"email_required_accuracy": [0.3, 0.1, 0.9, 0.8],
"email_accuracy_days": [4, 7, 8, 9],
"email_accuracy_check_type": ["geq", "neq", "eq", "eq"]
```

In the above case, we have 4 different checks.
The first check will check for greater than or equal to 30% (`0.3`) for day `4`. \
The second check will also check if the accuracy of day `7` is not equal to 10%. \
The third check will check if the accuracy on day `8` is equal to `0.9` (i.e., 90%). \
And so on.

Each check must be true for the email to appear. If any of them fail, the email will not appear and stay hidden. \
That covers the required accuracies. Let us now check how to check for specific callers:

```JSON
"email_caller_requirement_ids": 5,
"email_caller_requirement_should_be_correct": true
```

You will only need these two lines. \
The first line asks for which caller we should check. \
In our example, it will check if the sixth (0-5) caller in the custom campaign was answered correctly.
If we actually wish for the fifth caller to have been answered incorrectly, we simply flip the `true` to `false`:

```JSON
"email_caller_requirement_ids": 5,
"email_caller_requirement_should_be_correct": false
```

Similar to the accuracy checks, we can actually check for multiple callers at the same time:

```JSON
"email_caller_requirement_ids": [3, 4, 1],
"email_caller_requirement_should_be_correct": [true, false, true]
```

Here again, it's 1:1 mapping.
Meaning that the first value in the list (`3`), meaning the fourth (0-3) caller of the campaign, must have been answered correctly (`true`).
The second value (`4`), meaning the fifth (0-4) caller of the campaign, must have been answered incorrectly (`false`).
And the last value, the third value (`1`) (0-1), simply asks if the second caller was answered correctly.

And that should be it. \
If you wish to learn how to implement it more than just emails,
please check out the corresponding section or check the [documentation](Documentation) for a clean list of all features.

---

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
please check the documentation section: [Custom Modifier](Documentation#custom-modifier-values).

```JSON
{
  "desktop_username_text": "Bob",
  "desktop_logo_image_name": "test.png",
  "desktop_background_color": [0, 0.5, 0.5],
  "show_entry_browser_icon_on_desktop": false
}
```

The first line should already be known. It defines the username that is shown on the desktop.
The second line defines the logo seen on the desktop over the background picture.
The third option allows you to change the color of the background.
The last line simply enables/disables the entry browser for that day.

Now, similar to the themes, you can set your modifiers to only appear on certain days. This can be done via:

```JSON
"unlock_day": [4, 5, 6]
```

Each day in the list means that the modifier will only work on that day. You can have multiple modifiers for each day.
Just know that "general" modifiers
(modifiers that don't have an unlock day provided) are overwritten by "conditional" modifiers
(Modifiers that only appear on certain days).
Overlapping modifiers are handled by the last one to be applied, so avoid any conflicts if possible.

You can also set a modifier to only work after the player has beaten the custom campaign via the following:

```JSON
"only_if_game_beaten": true
```

Also be aware, I have not listed all options here, but if you go over to the list ([next page](Documentation#custom-modifier-values)),
you will see that there are many options that you may be interested in.

For now, here are a few examples of interesting modifier usages:

### Change the Artbook

```JSON
{
  "modifier_custom_campaign_attached": "Funny Custom Campaign",
  
  "only_if_game_beaten": true,
  
  "show_artbook_icon_on_desktop": true,
  
  "artbook_page_titles": ["Introduction", "How the idea came to be.", "First Monster Sketches"],
  "artbook_page_descriptions": ["Hello, this is first page.", "The idea came quickly\nYes, it did.", "<- Image of the sketch"],
  
  "artbook_page_first_images": ["Hello.png", "thinking.png", "monster_sketch.png"],
  "artbook_page_second_images": ["", "", "painted_sketch.png"]
}
```

The first line (after the custom campaign attachment) 
simply states that this should only happen after the custom campaign has been beaten.
The second line `"show_artbook_icon_on_desktop"` simply states that the artbook should show after the campaign was beaten.

Now the next 4 lines are the interesting ones.

The line `"artbook_page_titles"` defines the different titles for each page in the artbook.
The line after that `"artbook_page_descriptions"` is the text that is seen on the right side of a page.

Then after that, we have the images. Every page in the artbook can have 1-2 images. 
You only require the first image but don't need to provide any second image.

Here, we provide 3 images for all 3 pages:

```JSON
"artbook_page_first_images": ["Hello.png", "thinking.png", "monster_sketch.png"]
```

But for the second images, we only provide an image for the third page (see the first two pages have empty quotation marks):

```JSON
"artbook_page_second_images": ["", "", "painted_sketch.png"]
```    

And that shows an example of how to modify the artbook. \
Of course, you can do even more. \
You could change the icon of the artbook or rename it. \
Thus, have a different artbook on every day of the campaign.
If you wish to learn more, check out the [modifier documentation](Documentation#custom-modifier-values) 
which contains a list of every available modifier feature.

### Adding animated backgrounds

With the added power of modifiers, you can now make the static desktop background be animated!

For this, here is an easy example for an animated background:

```JSON
{
  "modifier_custom_campaign_attached": "Funny Custom Campaign Name",
  
  "unlock_day": 5,
  
  "animated_desktop_backgrounds": "it_burns.mp4"
}
```

This example will set the animated background of day 5 to play the provided video file.

Please be aware, if your video isn't large enough, it may show the static background behind it. \
If you wish to avoid this and instead have a static color, simply add the following line:

```JSON
"remove_background_with_animated_background": true
```

Which you can also color differently via this funny line:

```JSON
"desktop_background_color": [255, 0, 125]
```

Similar to normal desktop backgrounds, you can also provide multiple backgrounds for multiple days:

```JSON
{
  "modifier_custom_campaign_attached": "Funny Custom Campaign Name",
  
  "unlock_day": [1, 2, 3, 4, 5],
  
  "animated_desktop_backgrounds": ["it_burns.mp4", "no_burns.mp4", "it_burns.mp4", "no_burns.mp4", "it_burns.mp4"]
}
```

As always, you have a lot more freedom than this small section. \
If you wish to see more options, please check out the
[modifier documentation](Documentation#custom-modifier-values) on the next page and see all that you can do!

---

## Advanced Settings

This small section is meant for more complicated features that may not be needed.
So you can skip this section and not miss anything major.

### Skip Loading Screens and Reload from Inside the Game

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

Here, simply change the `false` to `true` and now you won't have to watch the initial scene every time.

### Hiding Video Files

While developing your campaign, you might have noticed,
that anyone can see videos and even the end cutscenes by just opening them.

This can spoil the ending or may even spoil some secret ending you made. \
To avoid this issue, NewSafetyHelp offers hiding the video files by simply renaming them to a different video type.

If you, for example, have your video with the name: `very_secret_ending.mp4`. \
You can instead rename it to `very_secret_ending.secret`. (See `mp4` -> `secret`) \
This will prevent most users from being able to open the video and see it.

You can, of course, rename it to whatever you like, like `bottled_water.bottle`. 
The mod will attempt to automatically figure out the video type.

Please note that this is only supported for video types: AVI, MOV, MP4, MPEG, and ASF.

If yours isn't listed here, you won't be able to hide the video by renaming the file extension.

---

## Section End

That wraps up this section. \
If you have any other questions, feel free to message me. \
If you want every option displayed in a cleaner manner, you can check the
[documentation](Documentation) for a list of all used and available features. \
In any case, if you want a feature that isn't added yet, don't be afraid to ask! This isn't all there will be. \
Anyway, have fun creating your campaigns!