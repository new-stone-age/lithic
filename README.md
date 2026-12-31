# Lithic

[Open the carving studio](https://new-stone-age.github.io/lithic/)

Free a ring from a block of Carrara marble, cut a working wheel, engrave jade or make your own relief. Walk around the studio to see your carvings on display.

- For a first cut, click each gold marker twice on the marble ring. The keyboard shortcut is **A A D D**.
- Press **C** to angle the chisel, **V** to explore the room, **S** to share a carving or **H** for the controls.
- Choose **Built with Stone** to inspect the renderer. A browser with hardware acceleration and WebGL 2 or WebGPU is recommended.

Lithic runs on your device. Work is saved in the current browser. Use **Carving files** to keep an editable backup. A shared link includes the carving and anyone with the link can open a copy. Share on X opens a draft that you control.

## Built with Stone

The [Stone](https://github.com/new-stone-age/stone) program compiles to WebAssembly. It models the solid, computes impacts and fracture, builds the studio and sends draw commands to the browser. The browser supplies input, storage, audio playback and graphics APIs.

This repository hosts the playable release. To use it offline, [download the HTML file](https://github.com/new-stone-age/lithic/raw/refs/heads/main/index.html) and open it in your browser. Local files and the live page may have separate saves. The Stone and typeface license notices are embedded in the file.
