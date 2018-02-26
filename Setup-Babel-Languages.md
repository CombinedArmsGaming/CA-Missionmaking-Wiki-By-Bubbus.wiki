## [< Back to the Checklist](./YOU'RE-NOT-DONE-YET:-A-checklist.)

If you have a mission which uses troops from different nationalities, you might want to change the ACRE2 Babel languages so that the players 'speak' Russian instead of English, or the enemies speak German instead of Greek.  Here's how:

## Setting up Babel Languages:

1. Go into your mission folder, then go to `f/radios/acre2/`.  Open up `acre2_settings.sqf`.

![](https://github.com/CombinedArmsGaming/CA-Missionmaking-Wiki-By-Bubbus/raw/master/Setup-Babel-Languages/bl2-folder.png)

2. This is the configuration file for ACRE2 radios - and also for the language system.  Scroll down the file until you see a section like this:

![](https://github.com/CombinedArmsGaming/CA-Missionmaking-Wiki-By-Bubbus/raw/master/Setup-Babel-Languages/bl2-a2config.png)

This controls which languages exist in your mission, and who speaks them.  Languages are grouped by their ID-name, and their display name.  See below:

```
["english","English"]
english: the internal ID which you use in code.
English: the name that players see in-game

This also works:

["cool","Bubbusese"]
```

3. Edit the available languages and who speaks them using this section of code.

Here are a few examples:

![](https://github.com/CombinedArmsGaming/CA-Missionmaking-Wiki-By-Bubbus/raw/master/Setup-Babel-Languages/bl2-fullenglish.png)

This makes everyone in the mission speak English.  This is useful for when you want players to understand enemy speech - which is cool if you're Zeusing and want to taunt them.


![](https://github.com/CombinedArmsGaming/CA-Missionmaking-Wiki-By-Bubbus/raw/master/Setup-Babel-Languages/bl2-klingon.png)

This makes BLUFOR speak one language, and INDFOR and OPFOR share another language.  This also shows that the languages don't need to make sense, and the BLUFOR language doesn't need to be English...

4. Save the file.  You're done.