13Kerajaan Android - Pro "Paling Lengkap" Demo
----------------------------------------------
This build adds substantial features over the previous demos:

- A* Pathfinder with movement cost and obstacles (mountains block movement)
- Tile types: Plain, Forest (cost 2), Mountain (impassable)
- Movement & Attack overlay highlights: green = move, red = attack
- Unit abilities: King heal (AOE), Archer double-shot mechanic, Cavalry higher move
- Improved AI: retreat when low, prioritize low-HP targets, group behavior
- Export/Import of save JSON to/from Downloads (requires storage permission on device)
- Save/load uses internal file 'savegame_pro.json'
- More robust save format including tiles and unit states

How to use:
1. Open project in Android Studio, sync Gradle (Kotlin 1.8.21, compileSdk 34).
2. Run on device/emulator. From Main menu start or load.
3. Click your unit -> see reachable tiles in green and attackable tiles in red.
4. Click a green tile to move (A* path used), or an enemy inside red to attack.
5. Use Save, Export, Import to manage saves.

Files extracted into drawable from uploaded ZIP:
13kerajaan-data.jpg, 13kerajaan-dokter.jpg, 13kerajaan-english.jpg, 13kerajaan-indonesia.jpg, 13kerajaan-persekutuan.jpg, arjuna.jpg, covercd-13kerajaan.jpg, daftar-strategi.jpg, garuda.jpg, naga.jpg, opening.jpg, phoneix.jpg, tiger.jpg, 13kerajaan3.jpg, 13kerajaan17.jpg, 13kerajaan41.jpg, 13kerajaan42.jpg, 13kerajaan43.jpg, 13kerajaan44.jpg, 13kerajaan45.jpg, 13kerajaan46.jpg, 13kerajaan47.jpg, 13kerajaan48.jpg, 13kerajaan49.jpg, 13kerajaan56.jpg, 13kerajaan-bencana.jpg

Output path: /mnt/data/13kerajaan_android_project_pro
