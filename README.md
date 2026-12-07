# Beat-synced dance

Load any song and a skinned 3D dancer performs motion-capture steps cut to the music's beat.

![Beat-synced dance: the stage with Play, Choose song and Controls](docs/screenshot.png)

Controls drawer (hidden by default):

![Controls drawer with timeline, tempo, motion library and analysis](docs/screenshot-controls.png)

## Run
**Live:** https://and.github.io/dance/ — open it, press **Choose song**, then **Play**. Nothing to install; audio is analysed in your browser and never uploaded.

To run locally instead, serve the folder (e.g. `python3 -m http.server`) and open `index.html`.
three.js, the GLTF/FBX/BVH loaders and fflate load from cdnjs / jsdelivr, so you need internet.

## Use
- **Play** and **Choose song** sit on the stage. Everything else is hidden in the **Controls** drawer.
- Open it with the ⚙ button or `C`; close with `Esc`. `Space` plays/pauses.
- The drawer holds the timeline, tempo (half/double/shift), motion library, analysis and the step list.
- Nothing is hard-coded to a song: tempo, beats, downbeat and 8-beat sections are detected from the audio, then steps are chosen and cross-faded so the dance is continuous.

## Add motion
Import `.fbx` (e.g. Mixamo, "without skin"), `.bvh` (e.g. CMU mocap) or `.glb` clips from the drawer. They are retargeted onto the character automatically.

## Licences — read before redistributing
- `michelle.js` embeds the Mixamo "Michelle" character and a Samba clip. Mixamo assets have their own terms and may not be redistributable; replace it with a model/clip you have rights to before making the repo public.
- Do not commit any copyrighted songs, videos or choreography.
- No LICENSE has been chosen yet.
