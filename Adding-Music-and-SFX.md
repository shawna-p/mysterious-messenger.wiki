# Adding Music and SFX

**Example files to look at: [tutorial_6_meeting.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/tutorial_day_scripts/tutorial_6_meeting.rpy "tutorial_6_meeting"), [tutorial_3b_VN.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/tutorial_day_scripts/tutorial_3b_VN.rpy "tutorial_3b_VN")**

Much like chatrooms, music can be played via

```renpy
call play_music(mystic_chat)
```

where `mystic_chat` can be replaced by the name of whatever music you want. There are several files already pre-defined in [variables_music_sound.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/variables_music_sound.rpy) under the heading **BACKGROUND MUSIC DEFINITIONS**.

To add sound effects, use

```renpy
call play_sfx(door_knock_sfx)
```

where `door_knock_sfx` can be replaced by the name of whatever sound effect you want. There are several files already pre-defined in [variables_music_sound.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/variables_music_sound.rpy) under the heading **SFX DEFINITIONS**.

Note that although Ren'Py has built-in functions to take care of playing music and sound, using these calls instead makes them compatible with the accessibility options such as Audio Captions, which can be found in [accessibility_options.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/accessibility_options.rpy).
