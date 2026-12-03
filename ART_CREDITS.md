# Asset credits

WRCX uses original Vesper R4 geometry and livery, bridge and building models, course layouts, music and sound synthesis. The racing numerals, rev strip and pace-note pictograms were drawn for WRCX. UI captions use Windows system fonts. Japanese pace notes are included as recorded assets.

Poly Haven provides the following CC0 photographic materials and skies. Embedded copies are included in the Unity resources and Windows player. [Poly Haven asset licence](https://polyhaven.com/license)

- [Gravel Floor](https://polyhaven.com/a/gravel_floor) — gravel albedo and tangent normals, including the worn racing surface.
- [Forest Floor](https://polyhaven.com/a/forest_floor) — woodland ground albedo and normals.
- [Asphalt 04](https://polyhaven.com/a/asphalt_04) — tarmac albedo and normals used for the paved road, wet wheel tracks and ice blend.
- [Lakeside Sunrise](https://polyhaven.com/a/lakeside_sunrise), [Montorfano](https://polyhaven.com/a/montorfano) and [Lago d'Isola](https://polyhaven.com/a/lago_disola) — panoramas for the three fictional venues. The Finnish shore and Alpine treeline were remapped for distance using `tools/stage_horizons.py`.
- [Fir Tree 01](https://polyhaven.com/a/fir_tree_01) and [Pine Tree 01](https://polyhaven.com/a/pine_tree_01) — game impostors baked in Blender from the original trees.
- [Boulder 01](https://polyhaven.com/a/boulder_01) — simplified roadside rock with its material.
- [Fern 02](https://polyhaven.com/a/fern_02), [Shrub 02](https://polyhaven.com/a/shrub_02) and [Grass Medium 01](https://polyhaven.com/a/grass_medium_01) — source vegetation baked into the shared roadside atlas.
- [Rock Face 03](https://polyhaven.com/a/rock_face_03) — exposed alpine rock and road cuttings.
- [Leafy Grass](https://polyhaven.com/a/leafy_grass), [Snow 02](https://polyhaven.com/a/snow_02) and [Asphalt Snow](https://polyhaven.com/a/asphalt_snow) — vegetation and winter surfaces.

The five original scores for the paddock, three stages and results screen are composed in `audio/compose.py`. Their instruments are synthesized in `audio/score_instruments.py`. The timing signals, control sounds and stereo exterior ambience are synthesized in `audio/stage_fx.py`. The engine, transmission and tyre sounds are generated live from the car's telemetry by `Assets/Rally/DriveAudioSynth.cs`.

Japanese co-driver calls use HTS Voice “Mei”, released by the MMDAgent Project Team. Copyright © 2009–2013 Nagoya Institute of Technology, Department of Computer Science. The short original calls were synthesized, trimmed and radio-filtered for WRCX. The resulting voice clips are provided under [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/). The original notice is supplied in `Mei-VOICE-LICENSE.txt`.

Unity runtime and bundled third-party components retain their respective notices. See the player data and Mono distribution.

