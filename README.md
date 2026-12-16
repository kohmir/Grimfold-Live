# Grimfold Live

Browser playtest build of **Warweave** (the 2-lane grid defense rebuild), exported with Godot 4.7.2.

## Play

https://kohmir.github.io/Grimfold-Live/

Open in a recent browser with WebGL 2 support. On iPhone Safari, landscape is recommended. The build uses single-threaded WebAssembly and includes mobile textures; real iPhone compatibility has not yet been verified.

## Hosting

In **Settings → Pages**, choose **Deploy from a branch**, **main**, **/ (root)**, then Save. `.nojekyll` ensures the exported files are served directly.

This is a manual build snapshot from `kohmir/Linear` branch **grid-defense** at commit `59341f339d9022a399b248d7059c4921473c522d` (M6: tools, balance doc, captures for the final layout, README). Import, all 84 tests (700 checks), startup, a wave-1 playthrough in Chrome, and Web release export passed with Godot 4.7.2. The Web export preset and ETC2/ASTC texture import were enabled locally for this export only; they are not in the source branch yet.

Future source changes require a new export and upload here.
