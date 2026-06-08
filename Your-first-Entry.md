# Your First Entry

This following section will cover all the basics on how to create a new entry for **NewSafetyHelp**.

## Setup

But first, a small section on how to set up a new entry.

First, please make sure the mod is correctly installed. \
That means [MelonLoader](https://melonwiki.xyz/#/?id=requirements) installed and the [NewSafetyHelp](https://github.com/Gasterbuzzer/NewSafetyHelp/releases) ".dll" file moved to the mod's folder. \
After this, launch the game at least once. 
This will ensure that it is correctly set up and all the necessary files are created.

You can find the game's folder via Steam 
(Right-click the game and choose "**Manage**" and then "**Browse local files**")
or by pressing the folder icon in the MelonLoader Installer.\
Here, navigate to **UserData**:\
![FolderSelect](https://github.com/user-attachments/assets/39dff4ab-2753-49b1-bc6b-3bb170bef1fa)

A folder named **NewSafetyHelp** should be here. If not, launch the game once.
The inside of this folder should be empty if no extra user mods or entries were installed.\
![UserDataInside](https://github.com/user-attachments/assets/a52a4957-e877-41b4-ab7c-cd624a34fc25)

Here we can create any new folder that can hold any amount of entries and custom content. \
We do require creating a folder (inside this empty folder), but you are free to name it anything.\
Step inside the newly created folder and create a new text file: \
![NewTXT](https://github.com/user-attachments/assets/e5453d3d-df99-47b7-947d-6d4ecfaca030)

If you have file extensions shown, replace the ".txt" to ".json" which is a format that NewSafetyHelp understands.
JSON is a human-readable format, that machines also understand. \
If you cannot see the ".txt" either enable it under [Folder Options](https://support.microsoft.com/en-us/windows/common-file-name-extensions-in-windows-da4a4430-8e76-89c5-59f7-1cdbbc75cb01#id0ebf=windows_11) 
(Recommended) or open the file and make sure to save it as a ".json" file by writing it to the end of the file name. \
In case the file ending (extension) is hidden for you, see the image, 
which shows where you can disable the hiding of file extensions (Folder Options): \
![hiddenfolder](https://github.com/user-attachments/assets/aafef095-9bc7-413b-8045-14e6788f02f5) \

After converting or creating the JSON file, it should look like this: \
![image](https://github.com/user-attachments/assets/1aaa3d76-5a0d-4826-8dde-9271df828b89)

Open the file with your preferred editor (for example, Notepad++ or Visual Studio Code) 
and insert the following lines for a simple entry in the game.
Before we continue, please know that "Entry", simply means "Monster" or "Creature" in the game. 
We simply call it entry, because it's an entry in the list of monsters.
Going back to the JSON:
(The curly brackets are required, so don't forget to copy them):
```JSON
{
  "entry_name": "A monster name",
  "entry_description": "A monster description",
  "entry_portrait_image_name": "image_of_a_monster.png",
  "access_level": 0
}
```

After this, save the file, and you have finished the setup for a simple monster.
Next up, we will cover how to modify the entry.

## Simple Entry

Now that we have a simple file containing the basic structure of an entry, we can start working on it.

As you can see, all options are separated by a line followed with a comma value,
this is required, so that the mod knows where a line start or where a line ends.

All texts (Like "A monster name") (strings) must be contained inside two double quotes: "a random description".
Numbers (such as 2 or 3.4) do not use any double quotes.

If you wish to add a new line or option,
just add it below the lowest line and make sure that it stays between the curly brackets. \
And don't forget to use commas! \
For now, we ignore what exactly it means,
but notice that every line (except the last) has a comma at the end:
```JSON
{
  "entry_name": "A monster name",
  "entry_description": "A monster description",
  "entry_portrait_image_name": "image_of_a_monster.png",
  "access_level": 0
}
```

Now, let us analyze what each line actually means.

```JSON
"entry_name": "A monster name",
```

The option "entry_name" denotes how the monster should be named. 
The option is then separated by a colon ":" followed by the name of the entry in double quotes. \
For this case, we have as the name "A monster name". Feel free to name it whatever you wish (Like: "Bob").

```JSON
"entry_description": "A monster description",
```
Just as the name implies, we can also provide a description. 
The description for standard entries in the game are written in [Rich Text Markup](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html),
this allows for a lot of customization but can get quite difficult to understand. 

But if you ever wish to change the color or do some crazy things, visit the link above. \
Now, let us see an example of how the game formats it's description:

```JSON
"entry_description": "<b>DESCRIPTION:</b>\n\nExample Description. \n\n<b>DANGER:</b>\n\nExample Danger Description. \n\n<b>SOLUTION:</b>\n\nExample Solution Description.",
```

Here, all sections are divided by a `\n\n<b>SECTION_NAME:</b>\n\n` attribute string,
anything followed by it will appear as if it belonged to that section.
The "\n" denotes a newline (You can add more "\n" if you wish to add more empty lines). \
While the 'b' around the text `<b> TEXT BETWEEN </b>` makes the text in between bold.

We can also provide an image and an audio clip for our entry:

```JSON
"entry_portrait_image_name": "image_of_a_monster.png",
"entry_audio_clip_name": "monster_audio_clip.mp3"
```

For these to work,
the file names must also be included in the same folder as the JSON file: \
![image](https://github.com/user-attachments/assets/5ec3b324-e4dc-43e8-bc27-99c9ac1d8563)

(Tip for the advance: You can create subfolders for organizing)

Now after I added the audio clip, our file should look something like this:

Now, after adding one or two phobias, our file looks like this (a new line added):

```JSON
{
  "entry_name": "A monster name",
  "entry_description": "A monster description",
  "entry_portrait_image_name": "image_of_a_monster.png",
  "access_level": 0,
  
  "entry_audio_clip_name": "monster_audio_clip.mp3"
}
```

In the JSON file, the name of the file with its extension must be provided. 
This ensures that they are correctly imported. Not all formats are supported, but most modern and most used are.
If your image or audio isn't loading, you can find a list of supported audio files here: ([Audio Types](https://docs.unity3d.com/ScriptReference/AudioType.html), [Image, and other File Types](https://docs.unity3d.com/Manual/AssetTypes.html))

Excluding the audio and the image,
you should see a new entry appear in the game that looks like this (Renamed to "Random Name" for example):
![image](https://github.com/user-attachments/assets/099a000a-adc0-4934-8073-08ec07b530b8)

Now an extra section we have glossed over is the `access_level`,
this allows us to set when the entry is allowed to be accessed.
Since some entries need a specific day to be accessed,
perhaps you may also want your entry to only be accessed on a specific day.
By default, it is 0, which means it can be accessed at any time, no matter the current day. \
We can set the entry to unlock on day 3 with the following line:

```JSON
"access_level": 3
```

The game also supports some accessibility features that automatically hides any image that may contain a phobia. \
I recommend doing so since it allows others to also enjoy your custom entries. 
Every phobia is set to false by default, so there is no need to mention or add every single one. (Only add those you require) \
Here is a list of all available phobias and how to enable them. 
They can hold either the value `true` or `false`.
Which is different to the strings (text) we previously had which required the double quotes.
Booleans (true or false) describe if something should be turned on or off.
They do not use double quotes.

```JSON
"spider_phobia": true,
"darkness_phobia": true,
"dog_phobia": true,
"holes_phobia": false,
"insect_phobia": true,
"watching_phobia": false,
"tight_space_phobia": true
```

For a more detailed description, you can read the documentation section on each of the values and much more. \
This should cover how a simple entry works, for the next section, let us expand our monster and use more features.

## Extending the Example

We can not only create a new entry and be happy to see it, but we can even make a caller for it. \
Please be aware, that the following caller sections are for the **main game only**! 
Custom Campaigns use different files for callers.
This is because custom campaigns add new callers and not replace callers.
So use the following section if you wish to use it in the main campaign only! \
A custom caller will replace a main campaign caller with a certain chance (By default: 10% = 0.1).

For this, we add this new example section into our JSON.
It must be in the same JSON file for it to be associated to the same entry.

```JSON

"include_campaign": true,

"caller_name": "Caller Name Here",
"caller_transcript": "Caller Text Here: Hello I need help!",
"caller_image_name": "caller_image.jpg",
"caller_audio_clip_name": "caller_audio.mp3"
```

The first line:
```JSON
"include_campaign": true
```

Allows us to enable the caller for the main campaign. If not provided, it will assume it's only for arcade/training mode.
Since the internals of the game call it "arcade", we stick to that name, but it just means the training mode.

Let's get back to the caller, similar to how we can set the name and the description,
we can set the name and the call's transcript:
```JSON
"caller_name": "Caller Name Here",
"caller_transcript": "Caller Text Here: Hello, I need help!",
```
(Note, the transcript will automatically be adjusted to the clip's length, so no need to adjust the audio)

And again, we can set the audio and the image of the caller:
```JSON
"caller_image_name": "caller_image.jpg",
"caller_audio_clip_name": "caller_audio.mp3"
```

Now let us see a more advanced caller and how to test it. \
The caller has a random chance to replace the actual caller. We can adjust the chance to a higher one.
By setting it to 100% (1.0), we get:
```JSON
"caller_chance": 1.0
```

By default, the callers can appear every time you restart the game. 
But for immersion, you may want it to instead only call once. 
With the below option, you can set the entry caller to only call once and never again (Until you set it back to true).
(Like the phobia section, we can provide either true or false (Default: true)). \
Here we set the caller to only call once. \
**PS: You can skip this for now, since we are still testing:**
```JSON
"allow_calling_again_over_restarts": false
```

If we provide all the valid lines, a caller could look like this now:
![image](https://github.com/user-attachments/assets/b3698840-f38f-41a0-b575-424442690cfd)

We can also allow the custom entry to work only in the DLC (Seasonal Worker) or in both the main game and the DLC. \
We can provide either one of these:
```JSON
"only_dlc": true,
"include_dlc": true
```
The only DLC option means the entry will only appear in the DLC,
while `"include_dlc"` means to also include it in the DLC along with the base campaign.

Since the original caller may call back after being provided a wrong answer (Consequence Caller),
you can also provide a caller profile for that call. Again, this is for the main campaign and not custom campaigns.
This works the same as it works for the normal caller, 
other than not requiring to provide a chance (since it will always happen):

```JSON
"consequence_caller_name": "Consequence Caller Name Here",
"consequence_caller_transcript": "ConsequenceCaller Text Here: Hello I need help!",
"consequence_caller_image_name": "consequence_caller_image.jpg",
"consequence_caller_audio_clip_name": "consequence_caller_audio.mp3"
```

This covers all the basic functionalities of creating entries in the mod,
the next section will cover a more advanced topic of replacing an entry instead of adding a new one.

## Advanced Features (Replacing an Entry)

In order to replace an entry, we do it the following way:

We do so by providing the `replace_entry` tag:

```JSON
"replace_entry": true
```
If true, it will replace the entry with the provided name. 
So, for example, if we wish to replace the Animation entries description, we would create the following file:

```JSON
{
  "entry_name": "Animation",
  "replace_entry": true,
  "entry_description": "No, no more entry for the Animation for you!"
}
```

Now, the "Animation" entry should look like this (I also added a hat to it):
![image](https://github.com/user-attachments/assets/fa0e3dd7-877e-4950-9be1-fba7eb085603)

And that covers how to create a monster! \
If you want to read what each tag does in a quick overview, then feel free to check out the documentation.  \
If you want to dig deeper into JSON, here is a small tutorial: [JSON Tutorial](https://www.w3schools.com/js/js_json_intro.asp). \
Have fun creating your new monsters!