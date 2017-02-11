To get the most out of this addon , set the settings to your preference.

# Go to Addon / Services / Bluray iso utils
![Go to addon / Services](https://github.com/Wimpie-ccc/helperfiles/blob/master/pics/wiki/All_Services.png?raw=true)  

# Select Configure  
![](https://github.com/Wimpie-ccc/helperfiles/blob/master/pics/wiki/Configure.png?raw=true)


# General Tab
![](https://github.com/Wimpie-ccc/helperfiles/blob/master/pics/wiki/Set_general_tab.png?raw=true)  
### Enable bluray iso utils service
Enable to use the addon  

## Movies  
### Use other cut if available (this feature is planned, and not yet available)  
Some bluray discs have a theatrical cut and another cut (eg Director's cut). This settings specifies what to do in this case:  
- In this directory: use the .mpls file for the "Director's cut", and place it in this directory. You will only get to see the "Director's cut" in Kodi.
- In own directory: use the .mpls file for the theatrical cut in this directory, and create a new directory for the "special" cut. You will get both theatrical and "Director's cut" in Kodi.  

## TV-Shows  
### Use extended cut if available (this feature is planned, and not yet available)  
Sometimes a tv show has an extended version of the aired episode on disc. This setting will determine what setting will be used in the normal season view. The other version will be available as extra.  

### Play "Previously on ..."   
Some bluray discs have a recap of the previous episode(s) before the new epsisode starts. You can turn these on / off with this setting.  

## Debug  
### Enable debug logging
Turn this on when you have a problem and want to send a debug log to the author of this addon.  

# Language Tab
![](https://github.com/Wimpie-ccc/helperfiles/blob/master/pics/wiki/Set_lang_tab_1.png?raw=true)
![](https://github.com/Wimpie-ccc/helperfiles/blob/master/pics/wiki/Set_lang_tab_2.png?raw=true)

## Preferred disc language
Sets the priority of languages. If the primary language is on the disc, then this is chosen, otherwise the addon will try the secundary language. If the secundary langugae is also not on the disc, then the other language is tried. A fourth language (no setting is visible for this) is used as a catchall, with settings of "original language" and show subs (see next section).  

## Audio for this disc language  
Can be "original" or "preferred dubbed".  
"Original" means the spoken language will be the production language of the video.
"Prefer dubbed" means that audio wil be a dubbed version (if available).  


# Subtitles for this disc language  
The user can select what subttiles will be shown for each of the 3 languages (if available on the disc).  

Some examples:

The user speaks flemish (a variation of dutch), and has children.
- Primary language would be "Flemish", "prefer dubbed", when dubbed no subtitles, when original show subtitles.
- Secondary language would be "Dutch", "prefer dubbed", when dubbed no subtitles, when original show subtitles.  
- Other language would be "Any", "original", and show subtitles (dubbed settings are not important here).

If the user wants to see a kids movie, with a dutch dubbed audio track, then addon would select the dubbed dutch track and show no subtitles.  
If the user wants to see a movie, with no dubbed audio track, then addon would select the original audio track and dutch subtitles.  
If the user wants to see a kids movie, with a dutch and flemish dubbed audio track, then the addon would select the flemish dubbed track and show no subtitles.  
If the user buys a disc in germany of a US movie (only german and english audio and subtitles), then the addon would select english audio and english subtitles. But external dutch subtitles would be shown if an .srt file is located with the movie.  

The user speaks english.
- Primary language would be "English", "prefer dubbed", when dubbed show no subtitles, when original show "foreign spoken languages" subtitles.
- Secondary language would be "Any", "original", when original show subtitles.  
- Other language would be "None"

If the user wants to see a US blockbuster, audio would be english, and no subs (unless there are foreign spoken languages in the movie).  
If the user wants to see a Korean movie, audio would be english and no subs.
If the user wants to   