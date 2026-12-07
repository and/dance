# Beat-synced dance

Load any song and a skinned 3D dancer performs motion-capture steps cut to the music's beat.

![Beat-synced dance: the stage with Play, Choose song and Controls](docs/screenshot.png)

Controls drawer (hidden by default):

![Controls drawer with tempo, motion library and analysis](docs/screenshot-controls.png)

## Run
**Live:** https://and.github.io/dance/ — open it, press **Choose song**, then **Play**. Nothing to install; audio is analysed in your browser and never uploaded.

To run locally instead, serve the folder (e.g. `python3 -m http.server`) and open `index.html`.
three.js, the GLTF/FBX/BVH loaders and fflate load from cdnjs / jsdelivr, so you need internet.

## Use
- Under the stage: **Play / Pause**, the elapsed time, and a **seekable timeline**. Each block is a dance step coloured by the song's energy (soft / medium / high), with the loudness profile drawn over it. Click or drag to jump.
- On the stage: **Choose song**, **⛶ Full screen** (`F`) and **⚙ Controls**. Everything else is in the Controls drawer (`C` to open, `Esc` to close): tempo (half/double/shift), motion library, analysis and the step list.
- **Untested styles:** only Samba has been checked end to end (feet on the floor, joint twists, transitions). The CMU styles carry an *untested* tag and start switched off; tick them at your own risk (known issues: odd ankle/leg twists on some steps). *Tested only* resets to Samba.
- **Dance styles per song:** in the drawer, tick the styles you want for the current song (or *All styles* / *Tested only*). The dance is re-planned immediately. Each song remembers its own choice, and a new song starts with every style on.
- **Keyboard:** `Space` play/pause · `←` / `→` previous / next step (`←` first restarts the current step) · `Shift+←` / `Shift+→` jump 5 s · `F` full screen · `C` controls.
- The dance has an arc: each section gets a *movement size* from how loud it is relative to the rest of the song. Quiet intros start small and build, loud parts go full size, and a quiet ending winds down (a loud one stops abruptly).
- Nothing is hard-coded to a song: tempo, beats, downbeat and 8-beat sections are detected from the audio, then steps are chosen and cross-faded so the dance is continuous.

## Dance styles
Bundled: Samba (Mixamo) and, from the CMU Graphics Lab mocap library (BVH conversion by B. Hahne, no usage restrictions), Charleston, lindy hop, lambada, modern dance, Russian dance, Macarena, salsa and Indian dance (`motions.js`, 30 fps, retargeted onto the character at load). The choreographer mixes them by section energy and pose continuity.

## Add motion
Import `.fbx` (e.g. Mixamo, "without skin"), `.bvh` (e.g. CMU mocap) or `.glb` clips from the drawer. They are retargeted onto the character automatically.

## Licences — read before redistributing
- `motions.js` is CMU mocap data: free to use per CMU and the BVH converter. Please keep the credit: *The data used in this project was obtained from mocap.cs.cmu.edu; the database was created with funding from NSF EIA-0196217.*
- `michelle.js` embeds the Mixamo "Michelle" character and a Samba clip. Mixamo assets have their own terms and may not be redistributable; replace it with a model/clip you have rights to before making the repo public.
- Do not commit any copyrighted songs, videos or choreography.
- No LICENSE has been chosen yet.
