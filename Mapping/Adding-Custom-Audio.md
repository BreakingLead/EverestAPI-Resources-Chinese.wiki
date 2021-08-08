# Adding Custom Audio

*   [Setting Yourself Up](#setting-yourself-up)
*   [Creating Banks](#creating-banks)
*   [Custom Sounds](#custom-sounds)
*   [Cassette Music](#cassette-music)

## Setting Yourself Up

You'll need:
- FMOD Studio **1.10.\*** (**Don't** use FMOD Studio 2.\*, as it is incompatible with Celeste and will break projects made in 1.\*.). You will find it on the [FMOD downloads page](https://www.fmod.com/download) (you need to create an account, but the program is free).
- The Celeste FMOD project: you will also find it on the [FMOD downloads page](https://www.fmod.com/download), in the Learning Resources section. **Make sure to read the EULA.**

_FMOD Studio is compatible with WINE._

:information_source: **Don't modify and share modified music, sfx, ui and master banks.**

If you have any further questions regarding audio mods, ask for help in the #modding_help channel on the Discord server.

## Creating Banks

Here is a step-by-step guide to create a bank with music you have as sound files:

1. Open the Celeste FMOD project in FMOD Studio: `fmodstudio20000celeste-project/FMOD Studio Celeste Project/celeste_audio.fspro`.
2. On the left panel, switch to the Banks tab, and create a new bank for your mod. You need 1 bank per mod: if you have multiple tracks for the same mod, you can fit them all in one bank. Name it, for example, `yournickname_mapname`.

![](https://cdn.discordapp.com/attachments/445236692136230943/714571482231210024/unknown.png)

3. Select File > Import Audio Files... then browse to your song. This brings up a new "Audio Bin" window. You'll want to right click on your song, then select "Create New Event":

![image](https://cdn.discordapp.com/attachments/445236692136230943/714572284194455603/unknown.png)

Choose "2D Event", hit Create, then close the Audio Bin window.

4. On the left panel, switch to the Events tab: you'll find your song there. Drag it into a directory with your nickname and rename it so that the name doesn't contain symbols / spaces / etc.

5. Assign your song/sound to your bank:

![image](https://cdn.discordapp.com/attachments/445236692136230943/714573969512071289/unknown.png)

6. Re-route your new event to the right bus:

    - Open the mixer window.  
    ![](https://cdn.discordapp.com/attachments/429775352295063563/476487647892602892/unknown.png)

    - Right-click your event and reroute the event to the mains group. Don't create a new group.  
    ![](https://cdn.discordapp.com/attachments/429775352295063563/476488253382590464/unknown.png)

    - You can now close the mixer window.

7. Add the fade parameter to your music:

    - Add the shared fade parameter by clicking the (+) tab.  
    ![](https://cdn.discordapp.com/attachments/445236692136230943/714576338199117824/unknown.png)

    - Add automation to the master volume in the fade parameter tab.  
    ![](https://cdn.discordapp.com/attachments/445236692136230943/714576523293884476/unknown.png)

    - Add two points at the 2 edges of the graph: -∞ dB to 0.00 dB  
    ![](https://cdn.discordapp.com/attachments/429775260108324865/478316724907671552/unknown.png)

    - You now have a "fade" cursor on top of the screen, adjusting now will control the music volume. This is what music fade triggers use to adjust the music volume as well.
    ![](https://cdn.discordapp.com/attachments/445236692136230943/714577386758340688/unknown.png)

8. Make your music loop:

    - Switch back to the Timeline tab, then right click the black logic track above your audio track, and select "Add Loop Region". 
    ![](https://cdn.discordapp.com/attachments/445236692136230943/714577912963268698/unknown.png)

    - Extend the loop region to however you see fit.

    ![](https://cdn.discordapp.com/attachments/462498749097443330/547105130441605160/loop.gif)

9. Right-click your bank and press Build. When this is done, you will find your bank in `fmodstudio20000celeste-project/FMOD Studio Celeste Project/Build/Desktop`. 
   - Take **only** the .bank file that has the name of the bank you created earlier, for example `yournickname_mapname.bank` (**don't** take Master Bank.bank and other ones, those are the vanilla banks) and copy it to your mod's folder, in `Mods/yourmod/Audio`.

9. **Generate the GUIDs.txt**:

![](https://cdn.discordapp.com/attachments/429775260108324865/473619203174301706/unknown.png)

Once generated, you'll find it in `fmodstudio20000celeste-project/FMOD Studio Celeste Project/Build/GUIDs.txt`. Copy it to your mod's folder, in `Mods/yourmod/Audio` and rename it to `yourbankname.guids.txt`:

![](https://cdn.discordapp.com/attachments/445236692136230943/714582075646279860/unknown.png)

11. In Ahorn, you can use your music by typing its event name manually. For example, if you have this in the Events tab:

![](https://cdn.discordapp.com/attachments/445236692136230943/714582221805060228/unknown.png)

You can use this in Ahorn:

![](https://cdn.discordapp.com/attachments/445236692136230943/714583243806212157/unknown.png)

Type the path manually, it does not appear in the dropdown. That's normal!

## Custom Sounds

The procedure to add custom **sounds** is similar to this, but sounds need to be redirected to another bus and you can skip the "make it loop" and "add a fade parameter" steps. For _gameplay_ sounds, use the `gameplay_sfx/game/general/yes_pause` bus.

## Cassette Music
1. Find the bpm of the song you will be using (vanilla songs are 90bpm)

2. Convert that bpm to milliseconds and then take the ms value that corresponds with 1/16 to get your 16th note value (https://tuneform.com/tools/time-tempo-bpm-to-milliseconds-ms)

3. Splice up the audio into (inset that amount of milliseconds) segments. You can do this in audacity, there are tutorials out there.

4. Save each one as an audio file of some sort, and then import them into your FMOD project.

5. Now comes the "fun" part. Copy one of the in game cassette songs and in the 16th note tab on the top, delete all the notes.

6. There should be a little box slider thing at the bottom. You can drag it to make it smaller and the timeline will get smaller as well. Do this until the numbers at the top go in sequential order.

7. Drag each audio file you imported into the top track and make sure that a yellow line shows up to the left of the file before you place it. If you did everything correctly, they should line up with the numbers at the top. 

:information_source: If you press the play button, put your cursor on the first note, and then tap the right arrow key repetitively, it should play the song. If it skips a beat you will need to move the audio file it skipped so that the yellow line shows up.

8. When routing the song, save into music/cassette instead of music/tunes. If you copied one of the existing cassette songs it should already be routed here.

9. Use the FMOD banks tutorial on this page to make a bank file and export your files as normal.

10. In metadata in Ahorn, set your cassette music like you would for normal music.