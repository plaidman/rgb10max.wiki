## notes

- my goal was to make quake mods and mission packs loadable in ES -- a la doom
- my secondary goal is to avoid using .sh files, instead opting for a config-driven system for two reasons:
    - with .sh files you have to look up the command options and remember where binary files live
        - you still need to look up the config format but .sh files can be way more complex and esoteric
    - if the binary or core files move for whatever reason, then all your .sh files are broken
- I plan on doing something similar for doom where you can define .wad and .pk3 files in a text file instead of copying a .sh file around
- of course theme packs will probably have to be updated to include this new "system"
    - I didn't consider this to be a huge downside, since most ES themes don't contain pico-8 either

## setup the scripts

1) add an entry into `/etc/emulationstation/es_systems.cfg`:

```
   <system>
      <name>Quake</name>
      <fullname>Quake</fullname>
      <path>/roms/quake/</path>
      <extension>.quake</extension>
      <command>perfmax; /usr/local/bin/quake.sh %ROM%; perfnorm</command>
      <platform>ports</platform>
      <theme>quake</theme>
   </system>
```

2) add a .sh file `/usr/local/bin/quake.sh`:
    - **NOTE:** this will require sudo permissions to write to this directory

```
#!/bin/bash
echo "Quake: " | tee ~/.emulationstation/last_launch.log
FOLDER=`cat "$1"`
/opt/retroarch/bin/retroarch32 --config /home/odroid/.config/retroarch32/retroarch.cfg -L /home/odroid/.config/retroarch32/cores/tyrquake_libretro.so /roms/quake/$FOLDER/pak0.pak 2>&1 | tee -a ~/.emulationstation/last_launch.log
```

3) add a folder `quake` into `/roms`
4) add `id1` folder with the shareware pak0.pak into `/roms/quake`
    - you can grab this file from `/roms/ports/quake/quakepaks`
    - this folder name is important: mods will look for this folder
5) add a `Quake (shareware).quake` text file that only contains the string `id1` to `/roms/quake`
6) optional: create a new theme card for quake (see below)

## how to upgrade to full version

1) add `pak1.pak` and any `music` folder to `/roms/quake/id1`
2) rename `Quake (shareware).quake` to `Quake (full game).quake`
    - this step is not *required* but it makes the game list look better

## how to add mission packs and mods

1) add your mission pack or mod folder into `/roms/quake` that contains your pak files and music files
    - e.g. `/roms/quake/rogue`
2) create a `<modname>.quake` text file that contains the name of the folder
    - e.g. `/roms/quake/Dissolution of Eternity.quake` file with the text `rogue`
3) restart emulationstation

## how to make a new theme card

1) find your theme `/etc/emulationstation/themes/<your theme>/`
2) copy an existing system to a new folder `quake`
3) modify the image(s) using gimp or photoshop to have a quake theme
