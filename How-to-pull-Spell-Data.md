1. Delete `DBCache.bin` from your World of Warcraft cache folder.
    - i.e. `World of Warcraft/Cache/ADB/enUS/DBCache.bin`
2. Launch the game and log in to regenerate `DBCache.bin`
3. Copy the new `DBCache.bin` into `simc/dbc_extract3/cache/live/`
4. Run `simc/casc_extract/WinGenerateSpellData.bat`
5. Rebuild SimC binary
6. Run `simc/SpellDataDump/spelldatadump.bat`
7. Bump `build_level` on build number increase whenever you generate the data in `engine/dbc/sc_const_data.cpp`

After that is done you can run `git diff` and `git status` to see what will be committed/what was changed. The files in `SpellDataDump` aren't actually used by simc, its the actual files in `engine` that matter. The dump files are just there to have a place that is more human readable for the changes.