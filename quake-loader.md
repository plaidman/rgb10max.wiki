1) add an entry into `/etc/emulationstation/es_systems.cfg`:

```
   <system>
      <name>Quake</name>
      <fullname>Quake</fullname>
      <path>/roms/quake/</path>
      <extension>.quake .q1</extension>
      <command>perfmax; /usr/local/bin/quake.sh %ROM%; perfnorm</command>
      <platform>ports</platform>
      <theme>quake</theme>
   </system>
```

2) add a .sh file `/usr/local/bin/quake.sh`:

```
#!/bin/bash
echo "Quake: " | tee ~/.emulationstation/last_launch.log
FOLDER=`cat $1`
/opt/retroarch/bin/retroarch32 --config /home/odroid/.config/retroarch32/retroarch.cfg -L /home/odroid/.config/retroarch32/cores/tyrquake_libretro.so /roms/quake/$FOLDER/pak0.pak 2>&1 | tee -a ~/.emulationstation/last_launch.log
```

3) add a folder `quake` into `/roms`
4) add `id1` folder with the shareware pak0.pak into `/roms/quake`
5) add a `Quake (shareware).q1` text file that only contains the string `id1` to `/roms/quake`

---

Users can add `pak1.pak` to the existing `/roms/quake/id1` folder to upgrade to the full version. They can also add other folders with mission packs or mods into `/roms/quake`, then add a `.q1` file named whatever they want, that contains the name of the mission or mod folder.