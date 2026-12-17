# Grimfold Live

Browser playtest build of **Warweave** (the 2-lane grid defense rebuild), exported with Godot 4.7.2.

## Play

https://kohmir.github.io/Grimfold-Live/

Open in a recent browser with WebGL 2 support. On iPhone Safari, landscape is recommended. The build uses single-threaded WebAssembly and includes mobile textures; real iPhone compatibility has not yet been verified.

## Hosting

In **Settings → Pages**, choose **Deploy from a branch**, **main**, **/ (root)**, then Save. `.nojekyll` ensures the exported files are served directly.

This is a manual build snapshot from `kohmir/Linear` branch **grid-defense** at commit `a39282ade721b0639632cb1a67f3871519deb4a8` (all 45 heroes in the slot pool, Pine & Brass HUD restyle). Import, all tests, Web release export, and startup plus a new run in headless Chrome passed with Godot 4.7.2. The Web export preset and ETC2/ASTC texture import were enabled locally for this export only; they are not in the source branch yet.

Future source changes require a new export and upload here.
