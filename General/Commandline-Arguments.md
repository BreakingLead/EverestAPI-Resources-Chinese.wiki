A list of all currently available arguments when running Celeste.exe from the commandline.
These can also be entered into Launch.txt (or everest-launch.txt if you're using Everest) to start the game with them enabled.

Some arguments can also be set through [Environment Variables](https://github.com/EverestAPI/Resources/wiki/Environment-Variables).

## Celeste (Vanilla)
<pre>
--console
    Opens Celeste with a Console window.

--d3d
--no-d3d
    Enable/Disable using Direct3D (only Everest)
-d3d11
    Enable using Direct3D (Everest and vanilla)

--language -l
    Set the language
--default-language -dl
    Set the default language

--gui -g
    Set the gui input device prefix
    ex: keyboard, ps4, ns, xb1
</pre>
## Everest (Modded)
<pre>
--debug
    Launch Celeste in Debug mode

--debugger
    Launch Celeste in an available debugger

--dump
    Dump the specified assets
--dump-all
    Dump graphics into ModDUMP folder

--headless
    Launch Celeste headless

--everest-disabled
    Launch Celeste without Everest (not usable for speedruns)

--vanilla
    Launch Celeste without Everest (usable for speedruns)

--whitelist
    Set the mod whitelist file

--blacklist
    Set the temporary mod blacklist file (combined with blacklist.txt)
</pre>

Note that the `--headless` argument currently causes Everest to crash ([#381](https://github.com/EverestAPI/Everest/issues/381)).

For questions and feedback, please contact @coloursofnoise on the Celeste discord.