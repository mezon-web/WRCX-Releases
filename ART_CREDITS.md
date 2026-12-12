# Asset credits

WRCX is developed and published by Mezon-R. © 2026 Mezon-R.
Created by Mezon-R

WRCX uses original Vesper R4 geometry and livery, bridge and building models, course layouts and vehicle sound synthesis. The covered Valkama grandstand and four meadow plant models were built in Blender for WRCX. The wordmark, timing gantries, venue graphics, menu icons, racing numerals, rev strip and pace-note pictograms were drawn for the game. Spectators, service shelters, timing equipment, racing kerbs, bridge paint and the spray patterns on the bodywork are original procedural work. UI captions use Windows system fonts. Japanese pace notes are included as recorded assets.

The five instrumental score cues were generated locally for WRCX with ComfyUI and ACE-Step 1.5 Turbo, then edited into loops and mastered for the game. [ACE-Step project](https://github.com/ACE-Music/ACE-Step-1.5)

Poly Haven provides the following CC0 photographic materials and skies. Embedded copies are included in the Unity resources and Windows player. [Poly Haven asset licence](https://polyhaven.com/license)

- [Gravel Floor](https://polyhaven.com/a/gravel_floor) — gravel albedo and tangent normals, including the worn racing surface.
- [Forest Floor](https://polyhaven.com/a/forest_floor) — woodland ground albedo and normals.
- [Asphalt 04](https://polyhaven.com/a/asphalt_04) — tarmac albedo and normals used for the paved road, wet wheel tracks and ice blend.
- [Lakeside Sunrise](https://polyhaven.com/a/lakeside_sunrise), [Montorfano](https://polyhaven.com/a/montorfano) and [Lago d'Isola](https://polyhaven.com/a/lago_disola) — panoramas for the three fictional venues. `tools/stage_horizons.py` builds the Finnish background from the open-water sector and original sun and upper sky. It also remaps the Alpine treeline for distance.
- [Fir Tree 01](https://polyhaven.com/a/fir_tree_01) and [Pine Tree 01](https://polyhaven.com/a/pine_tree_01) — source of the bark and tree geometry. For close trees and saplings the original needles and woody branches are separated by depth, rendered in Blender and mapped back onto fitted 3D surfaces. Distant trees use full-tree portraits.
- [Boulder 01](https://polyhaven.com/a/boulder_01) — simplified roadside rock with its material.
- [Fern 02](https://polyhaven.com/a/fern_02), [Shrub 02](https://polyhaven.com/a/shrub_02) and [Grass Medium 01](https://polyhaven.com/a/grass_medium_01) — source vegetation baked into the shared roadside atlas.
- [Rock Face 03](https://polyhaven.com/a/rock_face_03) — exposed alpine rock and road cuttings.
- [Leafy Grass](https://polyhaven.com/a/leafy_grass), [Snow 02](https://polyhaven.com/a/snow_02) and [Asphalt Snow](https://polyhaven.com/a/asphalt_snow) — vegetation and winter surfaces.

The soundtrack production settings and loop edits are in `audio/rally_score.json`. The timing signals, control sounds and stereo exterior ambience are synthesized in `audio/stage_fx.py`. The engine, transmission and tyre sounds are rendered live from the car's telemetry by `Assets/Rally/DriveAudioSynth.cs` and `Assets/Rally/DriveEngine.cs`.

Two [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) recordings from Freesound supply the upper engine harmonics and mechanical texture. `audio/engine_banks.py` converts short sections to crank-angle samples, separates the low orders and prepares three bandwidths in `Assets/Resources/Audio/drive_cycles.bytes`. The Vesper R4 has its own synthesized firing, induction, transmission and exhaust model.

- [WRX - Exhaust sounds](https://freesound.org/people/ulose2piranha/sounds/273334/) by ulose2piranha — exhaust textures during a throttle opening and the subsequent deceleration.
- [Honda Engine Start and Rev.wav](https://freesound.org/people/thepodcastdoctor/sounds/487553/) by thepodcastdoctor — idle and free-rev mechanical textures.

Japanese co-driver calls use HTS Voice “Mei”, released by the MMDAgent Project Team. Copyright © 2009–2013 Nagoya Institute of Technology, Department of Computer Science. The short original calls were synthesized, trimmed and radio-filtered for WRCX. The resulting voice clips are provided under [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/). The original notice is supplied in `Mei-VOICE-LICENSE.txt`.

Unity Player, IL2CPP and the bundled third-party components retain their respective notices.

