List of all available JSON Keys \
If you do not know how to use a specific option, check out its corresponding guide.

---

# Custom Entry Values

### Main Values

- "entry_name" (Example: `"TEST_NAME"`): Name of the entry / monster.

- "entry_description" (Example: `"DESCRIPTION"`): Description of the entry / monster, allows special formatting.

- "entry_portrait_image_name" (Example: `"image.png"`): Name of the image inside the same folder.

- "portrait_video_name" (Example: `"cat_video.mp4"`): Animated video of the entry. This will replace the entry portrait.

- "entry_audio_clip_name" (Example: `"sound.wav"`): Name of the audio clip file inside the same folder.

- "access_level" (Examples (INT): `0-5`): Which access level is needed when playing the main campaign (0 → No
  permissions needed).

- "include_campaign" (Examples: `true, false`) (Default: `false`): If to include it in the main campaign.

- "attached_custom_campaign_name" (Example: `"Name of custom campaign"`): If to be included in a custom campaign. Only
  requires a name to be provided. Will only show up in the custom campaign provided.

### Phobias

- "spider_phobia" (Optional) (Examples: `true, false`) (Default: `false`):
  If to hide the image of the entry if spider phobia is enabled.

- "darkness_phobia" (Optional) (Examples: `true, false`) (Default: `false`):
  If to hide the image of the entry if darkness phobia is enabled.

- "dog_phobia" (Optional) (Examples: `true, false`) (Default: `false`):
  If to hide the image of the entry if dog phobia is enabled.

- "holes_phobia" (Optional) (Examples: `true, false`) (Default: `false`):
  If to hide the image of the entry if holes phobia is enabled.

- "insect_phobia" (Optional) (Examples: `true, false`) (Default: `false`):
  If to hide the image of the entry if insect phobia is enabled.

- "watching_phobia" (Optional) (Examples: `true, false`) (Default: `false`):
  If to hide the image of the entry if watching phobia is enabled.

- "tight_space_phobia" (Optional) (Examples: `true, false`) (Default: `false`):
  If to hide the image of the entry if tight spaces phobia is enabled.

### DLC: Seasonal Worker

- "only_dlc" (Examples: `true, false`) (Default: `false`): If to only show in the DLC.

- "include_dlc" (Examples: `true, false`) (Default: `false`): If to **also** include in the DLC.

### Arcade (Training) Mode Values (Values of the caller for the Entry)

- "arcade_calls" (List) (Example: `["Hello, I have this problem…", "Hi, I think I have this problem…"]`):
  Texts that appear when called in Arcade (Training) Mode. Will choose a random one from the list.

- "caller_audio_clip_name" (Example: `"sound.wav"`): Audio played when called for this entry.

### Caller Main Campaign Values (Values of the caller for the entry) (Requires "include_campaign" to be true)

This is for main campaign callers! For custom campaigns, see how to add custom callers.

- "caller_audio_clip_name" (Example: `"sound.wav"`): Audio played when called for this entry.

- "caller_name" (Example: `"John Safety"`): Name of the caller.

- "caller_transcript" (Example: `"Hello, I need help."`): Transcript of the caller in text form.

- "caller_image_name" (Example: `"image.png"`): Name of the image for the caller inside the same folder.

- "caller_chance" (Example: `0.3`) (Default `0.1`):
  Chance that this entry replaces the caller. Must be between `0.0` and `1.0`. (Or equal). Requires to be included in
  the main campaign for it to work.

- "allow_calling_again_over_restarts" (Default: `true`) (Example: `true, false`):
  If the call is allowed to happen again upon restarting the game. The default is `true`. If set to `false`, it would
  prevent you from getting that call again (Setting this to `true` or not providing the option will reset the previous
  save for it).

### Consequence Main Campaign Values (Values of the caller for the entry after the player got it wrong) (Requires "include_campaign" to be true)

This is for main campaign consequence callers! For custom campaigns, see the section on how to add custom callers.

- "consequence_caller_audio_clip_name" (Example: `"sound.mp3"`):
  Audio played when called for this entry after the player got it wrong.

- "consequence_caller_name" (Example: `"John Safety"`): Name of the consequence caller.

- "consequence_caller_transcript" (Example: `"Hello, I need help."`): Consequence caller transcript in text form.

- "consequence_caller_image_name" (Example: `"image.png"`):
  Name of the image for the consequence caller inside the same folder.

### Advanced Values

- "replace_entry" (Examples: `true, false`) (Default: `false`):
  Replace an entry / monster instead of adding it. (Also works in custom campaigns)

- "delete_entry" (Examples: `true, false`) (Default: `false`): Deletes an entry from a custom campaign. (Requires
  "replace_entry" to be set to `true`)

- "monster_id" (Optional / Deprecated) (INT (Examples: `0-99999`)): ID for the monster. It is best to leave it empty and
  let the mod handle it for you. If the ID already exists, it will instead replace it. **I do not recommend** using this
  to replace it unless you are replacing an entry in a complicated matter. Use the replace option in the advanced
  section instead!

- "portrait_video_should_loop" (Examples: `true, false`) (Default: `true`): If the animated entry for the portrait
  should be animated.

- "entry_compress_audio" (Default: `true`): If NewSafetyHelp should compress your audio to save on memory.

---

# Custom Campaign Values

### Main Values

- "custom_campaign_name" (Example: `"Custom Campaign Name"`): The internal name of the custom campaign. Must be unique.

- "custom_campaign_days" (Example: `5`): Amount of days the custom campaign runs for. Do not provide fewer days than you
  actually use.

- "custom_campaign_desktop_name" (Example: `"Custom Campaign\nDesktop Name"`):
  Name of custom campaign on the desktop. This option is purely cosmetic!

- "custom_campaign_icon_image_name" (Example: `"smug_cat.png"`): Image used for the icon on the desktop.

- "custom_campaign_remove_main_entries" (Example: `true`) (Default: `false`):
  Removes all default entries / monsters from the custom campaign.

- "use_dlc_entries" (Example: (Example: `true`) (Default: `false`): Adds DLC entries to the campaign.

### Caller

- "waiting_time" (Example: `20` or `[5, 10]` or `[20, 30, 50]`) (Default: `[5, 30]`): Waiting time to choose for when
  the next caller appears. If you provide a single value like 20s, it will always be 20s. If you have two values in a
  list, it will pick between the 2 values. Then, if you provide 3 or more, it will select one of the values in the list.

### Thresholds for Warning and Game Over

- "custom_campaign_gameover_threshold" (Default Value: `60`):
  Threshold for when to trigger the game over screen at the end of the day. (Except the first day)

- "custom_campaign_warning_threshold" (Default Value: `60`): Threshold for when to trigger a warning call. REMINDER: it
  happens after a certain caller.

- "custom_campaign_threshold_amount" (Example: `[3, 2, 3, 4, 5, 7]`):  
  This refers to the amount of entry / monster callers that need to have called before the warning call happens. This
  does not include dynamic (non-entry) callers.

### Game Over and End Cutscenes

- "custom_campaign_end_cutscene_video_name" (Example: `"cat_upset.mp4"`):
  Cutscene video to show at the end of the campaign. Meaning that they finished the campaign successfully.

- "custom_campaign_gameover_cutscene_video_name" (Example: `"cat_upset.mp4"`):
  Cutscene video to show when the player loses in the campaign. Meaning, when the player didn't have enough correct
  callers at the end of the day. This does not trigger on the first day.

### Day Customization

- "custom_campaign_days_names" (Example: `["Monday", "Second Day", ..., "Last Day]`):
  A list of names for the different days. These get shown at the beginning of each day.

- "start_year" (Example: `1997`): The year that will be displayed on the desktop date.

- "start_month": (Example: `12`): The month that will be displayed on the desktop date.

- "start_day" (Example: `15`): The day that will be displayed on the desktop date.

- "use_europe_date_format" (Example: `true`) (Default: `false`):
  If to show the desktop date in the European date format.

### Loading Settings

- "custom_campaign_loading_desktop_text1"
  (Example: `["First Text loading", "First Text loading.", "First Text loading..", "First Text loading..."]`):
  Text shown when loading into the desktop. The game loops through each text in the list. So by adding a dot at the end,
  you can animate loading text.

- "custom_campaign_loading_desktop_text2"
  (Example: `["Second Text loading", "Second Text loading\nSecond Text loading 2"]`):
  This section of the loading screen just goes through each line and displays that (It does not loop).

### Desktop Settings

- "desktop_username_text" (Example: `"USER Bob"`): Username to show on the desktop.

- "custom_campaign_desktop_backgrounds" (Example: `["firstDayBackground.png", "secondDayBackground.png"]`):
  Background to show for each different day. The first image in the list is for the first day, the second image for the
  second day, and so on.

- "custom_campaign_desktop_game_finished_background" (Example: `"cat.jpg"`):
  When the player beats the game, they get to see a custom background. You can provide that banner with this option.

- "disable_green_color_on_desktop" (Default: `false`): Disables the green tint on the background if set to true.

- "disable_desktop_logo" (Default: `false`): Disables the logo on top of the background on desktop.

- "custom_desktop_logo_name" (Example: `"cat.jpg"`):
  If you wish to change the logo with an image, you can use this option.

- "custom_desktop_logo_transparency" (Default: `0.2627`): Allows you to set the transparency of the logo. Higher values
  mean less transparency, and lower values mean more transparency.

- "rename_main_game_desktop_icon" (Example: `"John Safety Hotline"`): Renames the main game program to a different name.

- "main_game_desktop_icon_path" (Example: `"cat.jpg"`):
  Allows you to change the image of the main program on the desktop.

### Removing existing main campaign emails and videos

- "remove_default_emails" (Default: `true`): Removes all the main campaign emails from appearing in the custom campaign.

- "disable_main_campaign_videos" (Default: `true`):
  Removes all main campaign videos from appearing in the custom campaign.

- "custom_campaign_empty_main_entries_permission" (Default: `false`):
  Makes all main campaign entries be unlocked by default.

- "custom_campaign_show_new_tag_for_main_entries" (Default `false`):
  If to show the 'NEW' tag on entries from the main game when making the entries unlocked by default.

### Music and Ringtone in custom campaigns

- "remove_default_music" (Default `false`): If to remove the default music. This can be helpful in adding your own music
  but removing the original music.

- "always_randomize_music" (Default `true`): If to always use random music in custom campaigns. If disabled, it will use
  the main game's logic for choosing the music for a specific day.

- "do_not_account_default_ringtone" (Default `true`):
  If we have ringtones set to append (explanation in the ringtone section), it will per default not choose the default
  ringtone. But if set to false, it will also append the default ringtone.

### Helper Options for Testing in Custom Campaign

- "entry_browser_always_active" (Default: `false`): Enables the entry browser on the desktop to always be accessible.

- "scorecard_always_active" (Default: `false`): Enables the scorecard to be always usable on the desktop.

- "artbook_always_active" (Default: `false`): Enables the art book to be always accessible.

- "arcade_always_active" (Default: `false`): Enables the arcade to be always accessible.

- "always_show_skip_call_wait_time" (Default: `false`): Always enables the button that skips the call wait time.

- "skip_callers_correctly" (Example: `true`) (Default: `false`): Makes all callers always be correct, even if the answer
  provided was wrong.

- "game_over_immunity" (Default: `false`): If the mod prevents the player from loosing.

- "reset_game_beaten_on_week_reset" (Default: `false`): If the game should reset the "game beaten" save value when
  resetting the week.

### Themes and Modifiers in Custom Campaign

- "disable_theme_dropdown" (Default: `false`): If to prohibit the user from changing the theme option.

- "default_theme" (Example: `Name of the theme to be applied`):
  The default theme to apply automatically for the custom campaign. If this fails, try resetting the custom campaign or
  select it yourself manually in the settings menu.

- "remove_default_themes" (Default: `false`): If all the default themes should be removed. Please note that you require
  having at least one custom theme for this not to cause chaos.

### Custom 3D Desktop Screen

- "skip_3D_computer_screen" (Default: `true`): If the custom campaign should skip the 3D computer screen. Required if
  you provide a custom 3D computer screen.

- "custom_campaign_fade_to_black" (Default: `false`): When you open the custom campaign if it should fade to black
  before switching.

---

# Custom Caller in Custom Campaign

### Main Values

- "custom_caller_name" (Example: `"Bob"`): Name of the custom caller.

- "custom_caller_transcript" (Example: `"This is the safety of all home hotlines."`): Transcript of the caller.

- "custom_caller_image_name" (Example: "`dog.png"`): Image of the caller.

- "custom_caller_animated_portrait_name" (Example: `"cat_video.mp4"`): Custom video that shows up in the callers
  portrait instead of the image.

- "custom_caller_audio_clip_name" (Example: `"music.mp3"`): Audio of the caller.

- "custom_campaign_attached" (Example: `"Name of custom campaign"`):
  Name of the custom campaign it should be attached to.

- "order_in_campaign" (Example: `0` or `32`): This defines the order the caller should appear in the campaign. (Please
  be aware that it starts at 0).

### More options

- "custom_caller_monster_name" (Example: `"Pizza Cat"`): If this caller has an entry attached to it. Meaning it will ask
  for an answer.

- "custom_caller_downed_network" (Default: `false`):
  Disables the viewing of entries while the caller is active (downed network).

- "custom_caller_increases_tier" (Default: `false`): If to increase the tier when called. Only works in custom campaign.

- "custom_caller_last_caller_day" (Default: `false`): If this caller was the last one for the day. Only works in custom
  campaign.

- "custom_caller_consequence_caller_id" (Example: `23`): If this caller is a consequence caller (If the original caller
  was given the wrong answer, then this current caller is the consequence caller). You only need to provide the ID of
  the original caller. It will only trigger if the original caller was given the wrong answer. Otherwise, this caller
  will be skipped.

### Warning and Game Over

- "is_warning_caller" (Default: `false`): If this caller is a warning caller (Replaces the default warning caller).

- "warning_caller_day" (Example: `5`): If provided, it will only use this warning caller for the provided day. If not
  provided, it will happen on each day (except it gets overridden by warning callers with a day provided).

- "is_gameover_caller" (Default: `false`): If this caller should replace the default game over caller.

- "gameover_caller_day" (Example: `1`): Similar to how warning caller day is provided. If the game over should happen on
  a specific day (except the first day), this caller will appear for the provided day. If you do not provide this
  option, then this caller will appear for each day, except if it already has a game over for that day.

### Accuracy Caller

- "is_accuracy_caller" (Default: `false`): If this caller is an accuracy caller.

- "accuracy_required" (Example: `0.2` or `[0.2, 0.5, 0.1]`):
  The accuracy or multiple accuracies required for this caller to be shown.

- "use_total_accuracy" (Example: `false` or `[true, false, true]`):
  If to check with the total accuracy (true) or if to check with the day's accuracy (false). If multiple checks exist,
  you can also check for a different accuracy. Only use a list if each check requires a different accuracy type. If not,
  you can provide a single one, and it will apply for all.

- "accuracy_check_type" (Example: `"eq"` or `["geq", "leq"]`): Defines what type of check should be performed. \
  There are the following options: `eq` or `equal`, which means that it must be exactly equal to the required
  accuracy. \
  `geq` or `greaterorequal`, which checks if the current accuracy is greater than or equal to the required accuracy. \
  `leq` or `lessorequal`, which checks if the current accuracy is less than or equal to the required accuracy. \
  `neq` or `notequal`, which checks if the current accuracy is not equal to the required accuracy. \
  And there is `none`, which means that no check is required and that it will always work. \
  Use this as a placeholder when you are not sure yet.

- "accuracy_caller_count_total_day_instead" (Default: `false`): If the accuracy caller uses the total amount of callers
  in the day instead of the caller up to this caller.

### Timed Caller

- "is_timed_caller" (Default: `false`): If this caller is a timed caller. (Caller with a maximum time to answer)

- "timed_caller_duration" (Example: `120`): How much time one has to answer the timed caller. The example shows 120
  seconds.

### Advanced

- "include_in_main_campaign" (Default: `false`): If it is part of the main campaign. Cannot be in a custom campaign if
  set to `true`.

- "custom_caller_monster_id" (Example: `34`): ID of the monster to be attached to. Avoid using it if possible. Should
  only be used in the main campaign unless you can guarantee that it will bind correctly.

- "custom_caller_compress_audio" (Default: `true`): If NewSafetyHelp should compress your audio file to save on memory.

---

# Custom Email Values

### Main Values

- "email_subject" (Example: `"VERY IMPORTANT EMAIL SUBJECT"`): Subject of the email. (Title of the email)

- "email_custom_campaign_name" (Example: `"Custom Campaign Name"`): Name of the custom campaign to belong to.

- "email_sender" (Example: `"Car Dealership"`): Name of the sender of the email.

- "email_body" (Example: `"We have been trying to reach you for your cars extended waranty..."`):
  Main text contained in the email.

### Image or Video

- "email_image" (Example: `"parrot.png"`): Image to show at the tail of the email.

- "email_animated_image" (Example: `"dog_video.mp4"`): Video to show at the tail of the email. Replaces the image.

### Email Requirements:

- "email_unlock_day" (Example: `2`): Day this email appears in the inbox.

- "unlock_when_game_finished" (Default: `false`): If the email should unlock when the player has beaten the game. Should
  not be combined with unlock day.

- "email_unlock_threshold" (Example: `90`):
  If you wish to make the email unlock only if they unlocked at least a certain score on the previous day. 90 means 90%
  correct. (Please note that this is a simple requirement. For more complicated requirements, use the option below.)

- "email_required_accuracy" (Example: `0.2` or `[0.2, 0.5, 0.1]`):
  The accuracy or multiple accuracies required for this email to be unlocked.

- "email_accuracy_days" (Example: `1` or `[5, 2, 6]`): For which days the accuracy should be checked for. If, for
  example, the required accuracy is set to `[0.2, 0.5, 0.1]` with the days `[5, 2, 6]`, then it means that on day 5 the
  accuracy needs to be 0.2 (20%), for day 2 it's 0.5 (50%), and for day 6 it's 0.1 (10%). Now if that can be combined
  with the check types to check if greater or smaller or not equal.

- "email_accuracy_check_type" (Example: `"eq"` or `["geq", "leq"]`): Defines what type of check should be performed. \
  There are the following options: `eq` or `equal`, which means that it must be exactly equal to the required
  accuracy. \
  `geq` or `greaterorequal`, which checks if the current accuracy is greater than or equal to the required accuracy. \
  `leq` or `lessorequal`, which checks if the current accuracy is less than or equal to the required accuracy. \
  `neq` or `notequal`, which checks if the current accuracy is not equal to the required accuracy. \
  And there is `none`, which means that no check is required and that it will always work. \
  Use this as a placeholder when you are not sure yet.

- "email_caller_requirement_ids" (Example: `56` or `[51, 27, 32]`): This is a special type of check. It checks if one
  got the caller right or wrong and displays it depending on the result. For example: `[51, 27, 32]`, if you provide
  (via the key below this one) `[true, false, true]` as well, you get the requirement that the 51st caller must have
  been answered correctly and that the 27th caller was answered incorrectly and that the player got the 32nd caller
  correct.

- "email_caller_requirement_should_be_correct" (Example: `true` or `[true, false, true]`): If it is required for the
  caller to be correct or incorrectly answered for this to unlock. See above for an example.

### Advanced

- "email_in_main_campaign" (Default: `false`): If to include this email in the main campaign instead.

- "email_priority" (Example: `2` or `-7`) (Default: `0`): How this email should be ordered in relation to other emails
  with the same unlock day. The higher the value, the higher it appears in the list. The lower the value, the lower it
  appears in the email list.

- "email_click_url" (Example: `"www.google.com"`): When the player clicks on the email or video, this option will open
  the given URL in the browser. Please be aware that there are safety constraints in place to prevent misuse. Please do
  not use this for any unwanted interactions, as I may remove this if it becomes misused.

---

# Custom Video Values

### Main Values

- "video_desktop_name" (Example: `"dangerous_video"`): Name of the video on the desktop. This is not the actual video
  file! (Cosmetic only)

- "video_file_name" (Example: `"video_file.mp4"`): The video file name. This is what gets played.

- "custom_campaign_attached" (Example: `"Name of the custom campaign"`): Name of the custom campaign to be included in.

### Video Requirement

- "video_unlock_day" (Example: `1`): When this video gets unlocked.

- "video_unlock_when_game_finished" (Default: `false`): If the video should unlock after the game has been beaten.
  Should not be combined with unlock day.

- "video_required_accuracy" (Example: `0.2` or `[0.2, 0.5, 0.1]`):
  The accuracy or multiple accuracies required for this video to be unlocked.

- "video_accuracy_days" (Example: `1` or `[5, 2, 6]`): For which days the accuracy should be checked for. If, for
  example, the accuracy is set to `[0.2, 0.5, 0.1]` with the days `[5, 2, 6]`, then it means that on day 5 the accuracy
  needs to be 0.2 (20%), for day 2 it's 0.5 (50%), and for day 6 it's 0.1 (10%). Now if that can be combined with the
  check types to check if greater or smaller or not equal.

- "video_accuracy_check_type" (Example: `"eq"` or `["geq", "leq"]`): Defines what type of check should be performed. \
  There are the following options: `eq` or `equal`, which means that it must be exactly equal to the required
  accuracy. \
  `geq` or `greaterorequal`, which checks if the current accuracy is greater than or equal to the required accuracy. \
  `leq` or `lessorequal`, which checks if the current accuracy is less than or equal to the required accuracy. \
  `neq` or `notequal`, which checks if the current accuracy is not equal to the required accuracy. \
  And there is `none`, which means that no check is required and that it will always work. \
  Use this as a placeholder when you are not sure yet.

- "video_caller_requirement_ids" (Example: `56` or `[51, 27, 32]`): This is a special type of check. It checks if one
  got the caller right or wrong and displays it depending on the result. For example: `[51, 27, 32]`, if you provide
  (via the key below this one) `[true, false, true]` as well, you get the requirement that the 51st caller must have
  been answered correctly and that the 27th caller was answered incorrectly and that the player got the 32nd caller
  correct.

- "video_caller_requirement_should_be_correct" (Example: `true` or `[true, false, true]`): If it is required for the
  caller to be correct or incorrectly answered for this to unlock. See above for an example.

- "video_ignore_accuracy_checks" (Default: `false`): (This should only be used for testing) If this video should not use
  the newer accuracy checks. (Always should unlock on the unlock day and ignore any accuracy checks)

### Advanced

- "video_order_priority" (Example: `2` or `-7`) (Default: `0`): Ordering of the video file on the desktop. Higher
  priority means that it will appear (order) on the desktop first. Lower priority (Example: `-1`) means that it will
  appear (order) later on the desktop.

- "video_desktop_position" (Example: `5` or `12`): Hard set position for the desktop video to appear in.

---

# Custom Music Values

### Main Values

- "custom_campaign_attached" (Example: `"Name of the custom campaign"`): Name of the custom campaign to be included in.

- "music_audio_clip_name" (Example: `"music.wav"`): The music file name. This is what gets played.

- "unlock_day" (Default: `0`) (Example: `1`): Music is allowed to play on any day. By providing an unlock day, this
  music can only play starting from that day onwards.

- "only_play_on_unlock_day" (Default: `false`) (Example: `true`): If it should only play on the unlock day. Per default,
  music plays from the unlock day and onward.

### Intermission Music

- "is_intermission_music" (Default: `false`) (Example: `true`): If this music should be intermission music instead.
  Intermission music is a special music that instead plays between callers.

- "start_range" (Example: `0.2` or `[0, 10]` or `[5, 10.5, 20]`): Start of the intermission music. If only a single
  value, it will always start at that value. If values two are in a list, it will pick a random start between the two
  values. Then, if three or more values are in the list, it will pick one of the elements in the list as the start.

- "end_range" (Example: `70.5` or `[20, 30.8, 80.1]`): End of the intermission music. If only a single value, it will
  always end at that value. If two in a list, it will pick a random end between the two values. Then, if three or more
  values are in the list, it will pick one of the elements in the list as the end value.

### Advanced

- "music_compress_audio" (Default: `true`): If NewSafetyHelp should compress your audio file to save on memory.

---

# Custom Theme Values

### Main Values

- "theme_custom_campaign_attached" (Example: `"Name of the custom campaign"`):
  Name of the custom campaign to be included in.

- "theme_name" (Example: `"Coolest Theme ever"`): The name of the theme. Required for conditional themes.

- "theme_in_main_campaign" (Default: `false`) (Example: `true`): If the theme should be in the **main campaign** only.

- "title_bar_color" (Example: `[0.5, 1, 1]`): Color of the title bar. It is in RGB (Red, Green, Blue) format. You can
  also append the A (Alpha) at the end.

- "menu_color" (Example: `[0.5, 1, 1]`): Color of the different menu options, such as buttons and text fields. It is in
  RGB (Red, Green, Blue) format. You can also append the A (Alpha) at the end. (These can either be in 0-1 format (1 =
  100% and 0 = 0%). Or they can be in 0-255 format (255 = 100% and 0 = 0%))

- "main_window_color" (Example: `[255, 0, 125]`): Color of the main window, usually the background of the window. It is
  in RGB (Red, Green, Blue) format. You can also append the A (Alpha) at the end. (These can either be in 0-1 format
  (1 = 100% and 0 = 0%). Or they can be in 0-255 format (255 = 100% and 0 = 0%))

- "entry_font_color" (Example: `[0.5, 1, 1]`): Color for the entry text. This is the color of the text that you see when
  you see the entry list. It is in RGB (Red, Green, Blue) format. You can also append the A (Alpha) at the end. (These
  can either be in 0-1 format (1 = 100% and 0 = 0%). Or they can be in 0-255 format (255 = 100% and 0 = 0%))

### Conditional Theme

- "unlock_day": (Example `[3, 4]`): If you want your theme to only appear on certain days, you can give a list of days.
  This requires the option below!

- "attached_to_theme": (Example: "Default Custom Campaign Theme"): If you have a conditional theme, you must make sure
  it's attached to a general theme for fallback. This option lets you attach it to a named theme.

---

# Custom Ringtone Values

### Main Values

- "ringtone_audio_clip_name" (Example: `"evilRingtone.mp3"`): Audio file name of the ringtone to be played.

- "custom_campaign_attached" (Example: `"Name of the custom campaign"`): Name of the custom campaign to be included in.

- "unlock_day" (Example: `1`): When this ringtone gets unlocked. Please note it will play only on this day. If you don't
  want this, use the below option.

- "only_play_on_unlock_day" (Default: `true`): If the ringtone is only supposed to play on the unlock day. If you want
  the ringtone to be for every day, either set the unlock day to 0 or set this value to false.

### Extra Options

- "is_glitched_version" (Default: `false`): If you wish to replace the glitched phone call ringtone.

- "is_append_ringtone" (Default: `false`): If you wish this ringtone to instead be added as a possible candidate.
  Meaning it will be randomly chosen from all ringtones that have been set to "append".

- "ringtone_chance" (Default: `1.0`) (Example: `0.7`): Requires "is_append_ringtone". The chance for a ringtone gets
  picked. For example, if you provide 0.7 and another ringtone with 1.0. Then there is a 42% chance for the 0.7 ringtone
  to appear (0.7/1.7).

### Advanced

- "ringtone_compress_audio" (Default: `true`): If NewSafetyHelp should compress your audio file to save on memory.

---

# Custom Cutscene Values

### Main Values

- "cutscene_custom_campaign_name" (Example: `"Name of the custom campaign"`): Name of the custom campaign to be included
  in.

- "custom_cutscene_video_file" (Example: `"final_cutscene.mp4"`): Video file to show in the cutscene.

### Cutscene Requirement

- "custom_cutscene_required_accuracy" (Example: `0.2` or `[0.2, 0.5, 0.1]`):
  The accuracy or multiple accuracies required for this cutscene to be selected.

- "custom_cutscene_accuracy_days" (Example: `1` or `[5, 2, 6]`): For which days the accuracy should be checked for. If,
  for example, the required accuracy is set to `[0.2, 0.5, 0.1]` with the days `[5, 2, 6]`, then it means that on day 5
  the accuracy needs to be 0.2 (20%), for day 2 it's 0.5 (50%), and for day 6 it's 0.1 (10%). Now if that can be
  combined with the check types to check if greater or smaller or not equal.

- "custom_cutscene_accuracy_check_type" (Example: `"eq"` or `["geq", "leq"]`): Defines what type of check should be
  performed. \
  There are the following options: `eq` or `equal`, which means that it must be exactly equal to the required
  accuracy. \
  `geq` or `greaterorequal`, which checks if the current accuracy is greater than or equal to the required accuracy. \
  `leq` or `lessorequal`, which checks if the current accuracy is less than or equal to the required accuracy. \
  `neq` or `notequal`, which checks if the current accuracy is not equal to the required accuracy. \
  And there is `none`, which means that no check is required and that it will always work. \
  Use this as a placeholder when you are not sure yet.

- "custom_cutscene_caller_requirement_ids" (Example: `56` or `[51, 27, 32]`): This is a special type of check. It checks
  if one got the caller right or wrong and displays it depending on the result. For example: `[51, 27, 32]`, if you
  provide (via the key below this one) `[true, false, true]` as well, you get the requirement that the 51st caller must
  have been answered correctly and that the 27th caller was answered incorrectly and that the player got the 32nd caller
  correct.

- "custom_cutscene_caller_requirement_should_be_correct" (Example: `true` or `[true, false, true]`): If it is required
  for the caller to be correct or incorrectly answered for this to unlock. See above for an example.

### Advanced

- "custom_cutscene_priority" (Example: `2` or `-7`) (Default: `0`): Ordering of the cutscene priority. Higher priority
  means that it will be checked first. Lower priority (Example: `-1`) means that it will be checked last. This shouldn't
  usually be used, but it helps order the decision order of cutscenes with the exact same requirements.

---

# Custom Text File Values

### Main Values

- "text_file_desktop_name" (Example: `"final_cutscene.mp4"`): Desktop file name of the text file.

- "text_file_contents" (Example: `"This is text inside the text file."`): Contents of the text file.

- "custom_campaign_attached" (Example: `"Name of the custom campaign"`): Name of the custom campaign to be included in.

### Text File Requirement

- "text_file_unlock_day" (Default: `0`) (Example: `1`): On which day onward this text file unlocks.

- "text_file_required_accuracy" (Example: `0.2` or `[0.2, 0.5, 0.1]`):
  The accuracy or multiple accuracies required for this text file to appear.

- "text_file_accuracy_days" (Example: `1` or `[5, 2, 6]`): For which days the accuracy should be checked for. If, for
  example, the required accuracy is set to `[0.2, 0.5, 0.1]` with the days `[5, 2, 6]`, then it means that on day 5 the
  accuracy needs to be 0.2 (20%), for day 2 it's 0.5 (50%), and for day 6 it's 0.1 (10%). Now if that can be combined
  with the check types to check if greater or smaller or not equal.

- "text_file_accuracy_check_type" (Example: `"eq"` or `["geq", "leq"]`): Defines what type of check should be
  performed. \
  There are the following options: `eq` or `equal`, which means that it must be exactly equal to the required
  accuracy. \
  `geq` or `greaterorequal`, which checks if the current accuracy is greater than or equal to the required accuracy. \
  `leq` or `lessorequal`, which checks if the current accuracy is less than or equal to the required accuracy. \
  `neq` or `notequal`, which checks if the current accuracy is not equal to the required accuracy. \
  And there is `none`, which means that no check is required and that it will always work. \
  Use this as a placeholder when you are not sure yet.

- "text_file_caller_requirement_ids" (Example: `56` or `[51, 27, 32]`): This is a special type of check. It checks if
  one got the caller right or wrong and displays it depending on the result. For example: `[51, 27, 32]`, if you provide
  (via the key below this one) `[true, false, true]` as well, you get the requirement that the 51st caller must have
  been answered correctly and that the 27th caller was answered incorrectly and that the player got the 32nd caller
  correct.

- "text_file_caller_requirement_should_be_correct" (Example: `true` or `[true, false, true]`): If it is required for the
  caller to be correct or incorrectly answered for this to unlock. See above for an example.

### Advanced

- "text_file_order_priority" (Example: `2` or `-7`) (Default: `0`): Ordering of the text file on the desktop. Higher
  priority means that it will appear sooner than other text files with the same priority. Lower priority (Example: `-1`)
  means that it will appear later on the desktop.

- "text_file_desktop_position" (Example: `10` or `5`): Hard set position on the computer desktop to set the text file
  at.

---

# Custom 3D Computer Screen

### Main Values

- "computer_3D_screen_custom_campaign_attached" (Example: `"Name of the custom campaign"`): Name the custom computer 3D
  screen should belong to.

- "title_logo" (Example: `"title_image.png"`): Image associated with the title logo.

- "title_text" (Example: `"Press no key to continue"`): Text shown below the logo.

### Lights

- "disable_computer_3D_screen_main_light" (Default: `false`): If to disable the main light in the scene.
- "computer_3D_screen_main_light_color" (Example: `[255, 80, 0]`): Color of the main light in the scene.


- "disable_computer_3D_screen_second_main_light" (Default: `false`): If to disable the second main light in the scene.
- "computer_3D_screen_second_main_light_color" (Example: `[255, 80, 0]`): Color of the second main light in the scene.


- "disable_computer_3D_screen_desk_light" (Default: `false`): If to disable the desk light in the scene.
- "computer_3D_screen_desk_light_color" (Example: `[255, 80, 0]`): Color of the desk light in the scene.


- "disable_computer_3D_screen_keyboard_light" (Default: `false`): If to disable the keyboard in the scene.
- "computer_3D_screen_keyboard_light_color" (Example: `[255, 80, 0]`): Color of the keyboard light in the scene.


- "disable_computer_3D_screen_right_light" (Default: `false`): If to disable the right light in the scene.
- "computer_3D_screen_right_light_color" (Example: `[255, 80, 0]`): Color of the right light in the scene.

### Objects

- "disable_computer_screen_object" (Default: `false`): If to disable the computer screen.

- "disable_keyboard_object" (Default: `false`): If to disable the keyboard.

- "disable_table_object" (Default: `false`): If to disable the table.

### Scene / Camera

- "computer_3D_screen_background_color" (Example: `[0.5, 1.0, 0.34]`): Background color of the entire scene.

- "disable_computer_3D_screen_post_processing" (Default: `false`): If to disable the different effects applied to the
  camera.

# Particles

- "disable_particles" (Default: `false`): If to disable the dust particles.

- "particle_emission_rate" (Default: `10`): The rate at which dust particles are created.

- "particle_start_size" (Default: `0.01`): The size of the dust particles.

- "particle_color" (Example: `[0.5, 1.0, 0.34]`): Color of the dust particles.

- "particle_image_name" (Example: `fire_particle.png`): Image that gets used when creating the dust particles.

# Music

- "computer_3D_screen_music_clip_name" (Example: `summer_dance.mp3`): Music file to be played in the scene.

- "disable_computer_3D_screen_music" (Default: `false`): By setting this to true, one can disable the music.

- "computer_3D_screen_music_volume" (Default: `0.07`): Volume of the music.

- "computer_3D_screen_music_move_closer" (Default: `false`): If to bring the music closer to the camera (louder).

- "computer_3D_screen_center_music" (Default: `false`): If to center the music to appear as if it came from the center
  of the screen.

- "computer_3D_screen_compress_music" (Default: `true`): If NewSafetyHelp should compress your audio to save on memory.

### Settings

- "computer_3D_screen_skip_click_wait_time" (Default: `false`): By default the game waits a bit before allowing to the
  player to click on the 3D computer screen to skip it. By setting this to `true`, the wait gets skipped and one can
  press immediately.

### Extra Image

- "enable_computer_3D_screen_background_image" (Default: `false`): Adds a second image behind the logo, can be used to
  for example place a sun.

- "computer_3D_screen_background_image" (Example: `sun.png`) (Requires `enable_computer_3D_screen_background_image`):
  Image to set behind the title logo. E.g. a sun image.

### Advanced

- "computer_3D_screen_priority" (Example: `2` or `-7`) (Default: `0`): Since only a single custom computer 3D screen can
  appear, you can the priority here.

- "computer_3D_screen_add_sun" (Default: `false`): This option is in work in progress. It adds a fake sun to the scene.

---

# Link Apps

### Main Values

- "link_app_custom_campaign_name" (Example: `"Name of the custom campaign"`): To which custom campaign the link app
  belongs to.

- "link_app_desktop_name" (Example: `"cat.html"`): Name that appears on the desktop.

- "link_app_click_url" (Example: `"google.html"`): The link to open in the browser when double-clicked. (Please note,
  there are security checks in place to prevent misuse, so not all links will work)

- "link_app_desktop_icon" (Example: `"dog.png"`): Image of the link app on the desktop.

### Unlock Conditions

- "link_app_unlock_day" (Example: `0` or `5`): Day at which this link app can appear at.

- "link_app_unlock_when_game_finished" (Default: `false`): If to unlock only when the custom campaign has been finished.

- "link_app_required_accuracy" (Example: `0.2` or `[0.2, 0.5, 0.1]`): The accuracy or multiple accuracies required for
  this link app to appear.

- "link_app_accuracy_days" (Example: `1` or `[5, 2, 6]`): For which days the accuracy should be checked for. If, for
  example, the required accuracy is set to `[0.2, 0.5, 0.1]` with the days `[5, 2, 6]`, then it means that on day 5 the
  accuracy needs to be 0.2 (20%), for day 2 it's 0.5 (50%), and for day 6 it's 0.1 (10%). Now if that can be combined
  with the check types to check if greater or smaller or not equal.

- "link_app_accuracy_check_type" (Example: `"eq"` or `["geq", "leq"]`): Defines what type of check should be
  performed. \
  There are the following options: `eq` or `equal`, which means that it must be exactly equal to the required
  accuracy. \
  `geq` or `greaterorequal`, which checks if the current accuracy is greater than or equal to the required accuracy. \
  `leq` or `lessorequal`, which checks if the current accuracy is less than or equal to the required accuracy. \
  `neq` or `notequal`, which checks if the current accuracy is not equal to the required accuracy. \
  And there is `none`, which means that no check is required and that it will always work. \
  Use this as a placeholder when you are not sure yet.

- "link_app_caller_requirement_ids" (Example: `56` or `[51, 27, 32]`): This is a special type of check. It checks if one
  got the caller right or wrong and displays it depending on the result. For example: `[51, 27, 32]`, if you provide
  (via the key below this one) `[true, false, true]` as well, you get the requirement that the 51st caller must have
  been answered correctly and that the 27th caller was answered incorrectly and that the player got the 32nd caller
  correct.

- "link_app_caller_requirement_should_be_correct" (Example: `true` or `[true, false, true]`): If it is required for the
  caller to be correct or incorrectly answered for this to unlock. See above for an example.

### Advance

- "link_app_priority" (Example: `"5"`): Ordering of the link app on the desktop. Higher priority means that it will
  appear sooner than other link apps with the same priority. Lower priority (Example: `-1`) means that it will appear
  later on the desktop.

- "link_app_desktop_position" (Example: `"5"` or `"13"`): Hard set position where the link app will appear on the
  desktop.

---

# Custom Modifier Values

### Main Values

- "modifier_custom_campaign_attached" (Example: `"Name of the custom campaign"`):
  Name of the custom campaign to be included in.

### Conditional Modifier

- "unlock_day": (Example `[3, 4]`):
  If you want your modifier to only appear on certain days, you can give a list of days.

- "only_if_game_beaten" (Default: `false`): If this modifier should only apply after the game has been beaten.

### Desktop Values

- "desktop_username_text" (Example: `Bob`): Username shown on the desktop.

- "video_player_desktop_wide_mode" (Default: `false`): If the desktop video player should be set to wide mode instead of
  using 4:3. Use this feature if you wish to play video files that do no fit into 4:3 cleanly (Example: 16:10 or 16:9).

- "date_label_custom_text" (Example: `"2019/11/17"`): Option to set the date to any custom string. It does not have to
  be anything date related, you could simply let it show `"The cat dances"`.

### Desktop Background Values

- "desktop_backgrounds" (Example: `["cat.png", "dog.png"]`): Different desktop backgrounds. Will attempt to show the
  backgrounds in the same order as the unlock day if provided. If not, it will attempt to show it following the list.

- "animated_desktop_backgrounds" (Example: `"test_video.mp4"` or `["cats.mp4", "dog.mov"]`): The different animated
  desktop backgrounds. Must be videos. Use the same logic as the normal desktop image backgrounds.

- "remove_background_with_animated_background" (Default: `false`): If we are using an animated background, the animated
  background may not be large enough to cover the screen, so, if we provide a static desktop background, we can show it
  in the background. This option disables this feature.

- "game_finished_desktop_background" (Example: `"cat.png"`): Image shown when the player has beaten the game.

- "disable_green_color_on_desktop" (Default: `false`): If you want to disable the green tint on the desktop background.

- "desktop_background_color" (Example: `[0, 0.5, 0.5]`):
  A new option that allows setting the background tint to another color instead. It is in RGB (Red, Green, Blue) format.
  You can also append the A (Alpha) at the end.

- "disable_desktop_logo" (Default: `false`): If to disable the logo that hovers above the desktop background.

- "desktop_logo_image_name" (Example: `"cat.png"`):
  If you want to change the logo that hovers above the desktop background to a different image.

- "desktop_logo_transparency" (Example: `0.2627`): Option to change the transparency of the logo. Note: This can also be
  done by setting the color.

### In Game Values

- "campaign_day_names" (Example: `["First Day", "Second Day", "Funny name"]`):
  List of different name days that get shown at the beginning of a workday.

- "disable_phone_static" (Default: `false`): If to disable the phone static that plays when you are in a call.

- "show_accuracy_display" (Default: `false`): If to display the accuracy of the day while playing.

- "submit_window_default_show_last_selected" (Default: `false`): When you open the submit window if it should default to
  the last submitted entry.

- "submit_window_show_current_selected" Default: `false`): When you open the submit window if it should default to the
  currently selected entry.

- "incoming_call_title" (Example: `"Phone is ringing"`): The title of the incoming caller window.

- "incoming_call_label_text" (Example: `"Someone is calling..."`): The small status text of the incoming caller window.

- "incoming_call_answer_button_text" (Example: `"Answer Call"`): The text on the accept call button of the incoming
  caller window.

- "incoming_call_answer_button_image" (Example: `"cat.png"`): Replaces the icon on the accept call button in the
  incoming caller window.

- "in_game_clock_start_audio_name" (Example: `"meow.mp3"`): Replaces the clock sound effect at the start of the day.

- "in_game_day_start_audio_name" (Example: `"nyah.mp3"`): Replaces the day start sound effect at the start of the day.

- "in_game_logo_fade_in_sound" (Example: `"fade.mp3"`): Replaces the logo fade sound effect at the start of the day.

- "in_game_clock_in_logo_animation" (Example: `["firstImage.png", "secondFrame.png", "thirdAndSoOn.png"]`): A sequence
  of images to replace the clock in animation with.

- "in_game_clock_in_logo_fade_duration" (Default: `1.82`): The duration of the clock in animation during fading in and
  later fading out. (Total *2, since it will run twice)

- "in_game_clock_in_logo_hold_duration" (Default: `1.42`): The duration of the clock in animation holds the logo before
  fading away.

- "in_game_clock_in_logo_scale" (Example: `2`) (Default: `1`): The factor by which the clock in logo should be scaled.

- "in_game_phone_call_icon_center" (Default: `false`): If the in game phone call icon should be centered.

- "submit_window_title" (Example: `"Decide their fate"`): The title shown for the submit window.

- "submit_window_text" (Example: `"What is their issue?"`): The status text shown for the submit window.

- "submit_window_icon" (Example: `"not_cat.png"`): The window icon shown for the submit window.

- "in_game_clock_in_animation" (Example: `["firstImage.png", "secondFrame.png", "thirdAndSoOn.png"]`): A sequence of
  images to replace the clock animation with. (NOTE: This is the clock, not the logo)

- "in_game_clock_in_animation_duration" (Default `2.25`): Duration of the clock animation.

- "in_game_clock_in_animation_scale" Example: `2`) (Default: `1`): The factor by which the in game clock animation
  should be scaled by.

### Desktop Program Modifier Values

- "rename_main_game_desktop_icon" (Example: `"New main game desktop icon name"`):
  The name of the game's icon on the desktop.

- "main_game_desktop_icon_path" (Example: `"cat.png"`): Icon of the game on the desktop.


- "show_mailbox_icon_on_desktop" (Example: `false`): If to enable or disable the mailbox. Please note, setting it to
  false will hide the icon on the desktop.

- "desktop_mailbox_image_name" (Example: `"two_cats.png"`): Changes the mailbox program icon to the provided valid
  image.

- "rename_mailbox_program" (Example: `"Home Safety Mailbox"`): Renames the mailbox program to a different name.

- "desktop_mailbox_program_title" (Example: `"Home Safety Mailbox"`): Renames the title of the mailbox (when the window
  is open) to the given name.


- "show_entry_browser_icon_on_desktop" (Example: `false`): If to enable or disable the entry browser. Please note,
  setting it to false will hide the icon on the desktop. This option is different from the custom campaign one.

- "desktop_entry_browser_image_name" (Example: `"two_cats.png"`): Changes the entry browser program icon to the provided
  valid image.

- "rename_entry_browser_program" (Example: `"Home Safety Entry Browser"`): Renames the entry browser program to a
  different name.

- "desktop_entry_browser_program_title" (Example: `"Home Safety Entry Browser"`): Renames the title of the entry browser
  (when the window is open) to the given name.


- "show_scorecard_icon_on_desktop" (Example: `true`): If to enable or disable scorecard. Please note, setting it to
  false will hide the icon on the desktop. This option is different from the custom campaign one.

- "desktop_scorecard_image_name" (Example: `"two_cats.png"`):
  Changes the scorecard program icon to the provided valid image.

- "desktop_scorecard_program_image_name" (Example: `"Weekly Report"`): Renames the weekly report / scorecard program to
  a given name.

- "desktop_scorecard_program_title" (Example: `"Weekly Report"`): Renames the weekly report / scorecard window title to
  a given name.


- "show_artbook_icon_on_desktop" (Example: `false`): If to enable or disable artbook. Please note, setting it to false
  will hide the icon on the desktop. This option is different from the custom campaign one.

- "desktop_artbook_image_name" (Example: `"two_cats.png"`):
  Changes the artbooks program icon to the provided valid image.

- "rename_artbook_program" (Example: `"Small Book"`): Renames the artbook program to a given name.

- "desktop_artbook_program_title" (Example: `"Small Book"`): Renames the artbook window title to a given name.


- "show_arcade_icon_on_desktop" (Example: `true`): If to enable or disable arcade. Please note, setting it to false will
  hide the icon on the desktop. This option is different from the custom campaign one.

- "desktop_arcade_image_name" (Example: `"two_cats.png"`): Changes the arcade program icon to the provided valid image.

- "rename_arcade_program" (Example: `"Arcade and not training mode"`): Renames the arcade desktop program name to a
  given name.


- "artbook_page_titles" (Example: `"All Pages"` or `["First Page", "Second Page"]`): Either a list of titles or you
  provide a single string for all pages to have the same title.

- "artbook_page_descriptions" (Example: `"Description on all pages"` or
  `["First Description on Page One", "Second Description on Page Two"]`): The description of the artbook page. If you
  provide a list, each element represents the description for that page in order. If you only provide a single
  description (not as a list), it will make every page have the provided description.

- "artbook_page_first_images" (Example: `["cat.png", "test.jpg"]`) A list of images to show on the different artbook
  pages. Can be empty.

- "artbook_page_second_images" (Example: `["cat.png", "test.jpg"]` or `["", "cat.png", ""]`) If you provide a first
  image, you can also show a second image on the same page. If you wish to skip a page (not provide a second image for a
  page) simply provide an empty string (i.e. `""`).


- "desktop_credits_image_name" (Example: `"two_cats.png"`): Changes the credits program icon to the provided valid
  image.

- "desktop_credits" (Example: `"We thank Nick Lives for the game and every..."`): Contents of the desktop credits.

- "hide_desktop_credits" (Default: `false`): If to hide the desktop credits.

- "rename_credits_program" (Example: `"Credits and Life Story Document"`): Renames the credits program on the desktop to
  a given name.


- "rename_options_program" (Example: `"Special Settings"`): Renames the option program on the desktop to a given name.

- "desktop_options_program_title" (Example: `"Special Settings"`): Renames the option program window name to a given
  name.

- "desktop_options_image_name" (Example: `"two_cats.png"`): Changes the options program icon to the provided valid
  image.

### Timed Caller Values

- "use_clock_instead_of_timer" (Default: `false`): If the timed caller should show an analog clock instead of a digital
  clock.


- "caller_digital_clock_tick_rate" (Example: `1` or `5.5`): Update rate at which the digital clock should update its
  values. If at 1 second, it will update every 1 second. If, for example, we have it at 10 seconds, it will update every
  10 seconds.
- "caller_analog_clock_tick_rate" (Example: `0.05` or `1`): Update rate at which the analog clock should move the clock
  handle. If at 0.1 seconds, it will move the clock handle every 0.1 seconds. If, for example, we have it at 1 second,
  it will move the clock handle every second.


- "timed_caller_disconnect_message" (Example: `"CALLER DISCONNECTED: CONNECTION LOST"`): Message to show after a timed
  caller timed out (the player did not answer in time).


- "timed_caller_start_audio_name" (Example: `"bell.wav"`): Sound effect played at the start of the timed caller.
- "timed_caller_half_point_audio_name" (Example: `"pipe.wav"`): Sound effect played at the half point of the timed
  caller.
- "timed_caller_critical_audio_name" (Example: `"critical_sound.wav"`): Sound effect played close to the end of the
  timed caller when time is running out.


- "timed_caller_base_clock_image_name" (Example: `"clock_image.png"`): Image of the clock without the clock handle.
- "timed_caller_clock_hand_image_name" (Example: `"clock_image.png"`): Image of the clock handle.


- "timed_caller_profile_clock_size" (Default: `57.5`) (Example: `25`): How large the analog clock should be. (This
  refers to the clock on the caller window).
- "timed_caller_profile_clock_size_multiplier" (Default: `1`) (Example: `2`): By how much we should multiply the size
  for. (This refers to the clock on the caller window).
- "timed_caller_profile_clock_vertical_spacing" (Default: `5`) (Example: `10`): By how much the clock should be spaced
  vertically. Zero (`0`) would mean that it is exactly on the corner. (This refers to the clock on the caller window).
- "timed_caller_profile_clock_horizontal_spacing" (Default: `5`) (Example: `10`): By how much the clock should be spaced
  horizontally. Zero (`0`) would mean that it is exactly on the corner. (This refers to the clock on the caller window).

### Final Cutscene Values

- "final_cutscene_fade_to_black" (Default: `true`): If the final cutscene should fade to black.


- "final_cutscene_shake" (Default: `true`): If the final cutscene should shake the screen while fading.


- "final_cutscene_glitch_sounds" (Default: `true`): If the final cutscene should play the glitch sound effects while
  fading.


- "final_cutscene_prevent_clicks" (Default: `true`): If the final cutscene should prevent the user from clicking things.


- "final_cutscene_fade_to_black_duration" (Default: `3`) (Example: `5`): How long the fade to black should be.
- "final_cutscene_extra_fade_to_black_duration" (Default: `1`) (Example: `5`): After the fade to black finished, this
  extra duration waits for a few seconds before playing the final cutscene.


- "final_cutscene_audio_name" (Example: `"dance_music.wav"`): Custom audio to play while the end cutscene is fading to
  black.
- "final_cutscene_stop_audio_after_fade" (Default: `true`): If the final cutscene sounds should stop playing the sound
  effects after the fade has finished.


- "final_cutscene_return_to_computer_start_menu" (Default: `false`): If after the cutscene has finished, it should
  return to the 3D Computer start menu.
- "final_cutscene_stay_in_custom_campaign" (Default: `false`): If after the cutscene has finished, it should stay in the
  custom campaign and not switch back to the main campaign.


- "final_cutscene_disable_skipping" (Default: `false`): Disables the cutscene from being skipped by pressing `Space` or
  `Enter`.

### Helper Values

- "skip_desktop_loading" (Default: `false`): If enabled, this option allows skipping the desktop loading screen (OS boot
  sequence).

### Advanced

- "final_cutscene_compress_audio" (Default: `true`): If NewSafetyHelp should compress your final cutscene audio to save
  on memory.

- "timed_caller_compress_audio" (Default: `true`): If NewSafetyHelp should compress your timed caller audio to save on
  memory. This is only for the clock sound effects.

- "clocked_in_compress_audio" (Default: `true`): If NewSafetyHelp should compress your clock in audio to save on memory.
  This is the audio that gets played while your clocking in.

***

That covers all the JSON values. If you have any questions or something is unclear, do not be afraid to ask!
