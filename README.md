[![Lithic, a stone carving studio](cover.jpg)](https://new-stone-age.github.io/lithic/)

# Lithic

[Play in your browser](https://new-stone-age.github.io/lithic/) · [Start in Low power](https://new-stone-age.github.io/lithic/?quality=lite) · [Visit the gallery](https://new-stone-age.github.io/lithic/?gallery=bough)

[Walk around a 5.17 m sculpture](https://new-stone-age.github.io/lithic/?sculpt=monument&view=hall) · [Start with a blank monument](https://new-stone-age.github.io/lithic/?sculpt=monument-block) · [Refine a portrait](https://new-stone-age.github.io/lithic/?sculpt=portrait)

## Carve a statue

Open **Statues** with **U**. Choose marble, jade or sandstone. Start from a blank at 60 cm, 1.8 m or 5.17 m, or work on an original study. The Muse is a portrait bust. The Keeper is a standing figure with a scroll. Each starting shape and material has its own save. The links above open the marble projects.

1. Press **V** to see your sculpture at full size. Walk with **WASD** or the pad and drag to look around. Click a spot on the stone, or aim the sight and press **E**, to focus there on the workbench. **T** switches between the hall and the studio.
2. Try **Face** (**J**) on a study or **Focus** (**Z**) and tap a point. Scroll or pinch to zoom. Drag to orbit. **R** brings the whole sculpture back into view.
3. Start a blank with a Rough flat. Use **5** to change size. For an eyelid, choose **Point**, **Detail** and a light strike. Press **C** and enable **Place before striking**. Slide the tip into position and press **Strike** or **Space**.
4. Open **Built with Stone** to see how much detail memory you are using. Statues can record up to **262,144 marks**. One gesture can contain several marks. Detail regions grow as you carve. Scattered fine cuts can fill the available memory first.

## At the tabletop

Free a working marble ring, cut a wheel from jade, engrave a branch or carve your own relief. Walk around the studio to see your pieces on display.

- Start with the two gold markers on the marble ring. Click each twice or press **A A D D**.
- Press **N** for **Pattern**. Shuffle the mineral grain or the sculpted relief. Enter six digits to repeat a pattern, or choose **Original**. Your first strike fixes the relief. Grain stays editable.
- Press **C** to angle and place the chisel, **V** to walk around, **S** to share or **H** for help.
- Open **Built with Stone** to inspect the scene and change graphics settings. For integrated graphics, start with **Low power**, then choose **Test this device**. If movement feels slow, choose **Fast** under Motion detail. The browser needs WebGL 2 or WebGPU.

## Keep or share a carving

Return to the same shape and material in this browser to resume. With IndexedDB available, Lithic saves your changes as you carve and stores a compressed geometry checkpoint every 64 marks. With complete checkpoints, reopening a statue requires replaying at most 63 marks. Portable files rebuild the sculpture on first import.

Press **O** for **Carving files**. Choose **Request persistent storage** where available to help keep your work on this device. The browser can decline and clearing site data removes local saves. Choose **Save carving** to keep a separate editable `.lithic` backup with undo and redo. If an orange dot appears on the folder, save a file before leaving.

Export a binary STL in millimeters for the full carved shape. **Copy replay link** includes the visible cuts and patterns. Anyone with the link can watch and open a copy. For longer pieces, save a self-contained HTML replay. **Share on X** opens a draft that you control.

## Built with Stone

Stone generates the figures, mineral patterns and both rooms. It refines the solid under the chisel, models impacts and fracture, builds the mesh and records undo history and geometry checkpoints. These systems compile into one WebAssembly module. Its only host import submits drawing commands. JavaScript connects the engine to input, IndexedDB, sharing and the browser’s graphics APIs. WebGL 2 and WebGPU draw the same carving.

Open the [Stone website](https://new-stone-age.github.io/stone/) or [Stone on GitHub](https://github.com/new-stone-age/stone) from the lower left of the workbench. On small landscape screens, open the renderer panel there to find both links. Each opens in a new tab so you can keep carving.

This repository hosts the playable release. To play offline, [download the HTML file](https://github.com/new-stone-age/lithic/raw/refs/heads/main/index.html) and open it in your browser. Offline files and the live game may have separate saves. Stone and typeface license notices are embedded in the file.
