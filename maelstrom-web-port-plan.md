# Maelstrom Web Port Plan

## Overview

Maelstrom is a C++/SDL2 remake of the classic Asteroids arcade game, originally developed and open-sourced by Ambrosia Software (now maintained at https://github.com/libsdl-org/Maelstrom). This plan outlines the steps to port Maelstrom to run in a web browser using WebAssembly (WASM) via Emscripten.

The end goal is a fully playable browser version hosted on the web (e.g., GitHub Pages or itch.io), allowing anyone to play without installing anything.

---

## Approach: Emscripten + WebAssembly

SDL2 has first-class Emscripten support. Emscripten can:
- Compile C++ source to WebAssembly
- Provide a WebGL-backed SDL2 implementation (rendering to an HTML5 `<canvas>`)
- Bridge SDL2 audio to the Web Audio API
- Emulate a filesystem via IndexedDB or in-memory virtual FS
- Map SDL2 input events from browser keyboard/mouse/gamepad events

This is the lowest-risk, highest-fidelity approach — minimal code changes required.

---

## Phase 1: Environment Setup

### 1.1 Fork and Clone the Source

```bash
# Fork https://github.com/libsdl-org/Maelstrom on GitHub
git clone https://github.com/<your-fork>/Maelstrom
cd Maelstrom
```

### 1.2 Install Emscripten SDK

```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh
```

Verify: `emcc --version`

### 1.3 Review the Existing Build System

Maelstrom uses CMake. Confirm with:

```bash
ls CMakeLists.txt
```

Emscripten integrates with CMake via its toolchain file:

```bash
emcmake cmake -DCMAKE_BUILD_TYPE=Release ..
```

---

## Phase 2: Audit the Codebase

Before building, audit the source for platform-specific patterns that need adjusting:

### 2.1 Main Loop

**Problem:** Emscripten cannot block the main thread with a `while(true)` game loop — this freezes the browser tab.

**Fix:** Replace the main loop with `emscripten_set_main_loop()`:

```cpp
#ifdef __EMSCRIPTEN__
#include <emscripten.h>
emscripten_set_main_loop(GameLoop, 0, 1);
#else
while (running) {
    GameLoop();
}
#endif
```

Where `GameLoop` is a no-argument function containing one tick of the game logic.

### 2.2 File I/O

**Problem:** Maelstrom reads game data (sounds, graphics, fonts) from disk. The browser has no native filesystem.

**Fix:** Use Emscripten's `--preload-file` flag to bundle all assets into a virtual FS at compile time:

```bash
emcc ... --preload-file assets@/assets
```

All `fopen`, `SDL_RWFromFile`, etc. calls work transparently against the virtual FS.

Identify all asset directories:

```bash
grep -r "SDL_RWFromFile\|fopen\|LoadFile" src/ --include="*.cpp" -l
```

### 2.3 Threading

**Problem:** Emscripten requires special handling for POSIX threads (needs `SharedArrayBuffer` + COOP/COEP headers).

**Fix:** Audit for thread usage:

```bash
grep -r "pthread\|SDL_Thread\|SDL_CreateThread" src/ --include="*.cpp"
```

If threads are used, either:
- Compile with `-pthread` and configure proper HTTP headers on the host, or
- Refactor to a single-threaded event-driven model (simpler for a game like Maelstrom)

### 2.4 Networking

Maelstrom supports local network multiplayer. TCP/UDP sockets are not available in browsers.

**Fix (Phase 1):** Disable networking for the initial web port. Add a compile-time flag:

```cpp
#ifndef __EMSCRIPTEN__
// Multiplayer networking code
#endif
```

**Fix (Future):** Reimplement multiplayer using WebSockets (e.g., via a relay server or WebRTC).

### 2.5 SDL2 Subsystems

Verify which SDL2 subsystems are used:

| Subsystem     | Emscripten Support | Notes                          |
|---------------|--------------------|--------------------------------|
| SDL_Renderer  | Yes (WebGL)        | No changes needed              |
| SDL_Mixer     | Yes (Web Audio)    | May need `-s USE_SDL_MIXER=2`  |
| SDL_TTF       | Yes                | May need `-s USE_SDL2_TTF=2`   |
| SDL_Image     | Yes                | May need `-s USE_SDL2_IMAGE=2` |
| SDL_Net       | No                 | Must be disabled               |

---

## Phase 3: Build Configuration

### 3.1 CMake Toolchain Integration

Create a `web-build` directory and configure with Emscripten's CMake toolchain:

```bash
mkdir web-build && cd web-build
emcmake cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_EXE_LINKER_FLAGS="\
    -s USE_SDL=2 \
    -s USE_SDL_MIXER=2 \
    -s USE_SDL_IMAGE=2 \
    -s WASM=1 \
    -s ALLOW_MEMORY_GROWTH=1 \
    -s INITIAL_MEMORY=67108864 \
    --preload-file ../data@/data \
    -o maelstrom.html"
emmake make
```

### 3.2 Output Files

The build produces three files:
- `maelstrom.html` — Shell page (can be replaced with a custom one)
- `maelstrom.js` — Emscripten glue code
- `maelstrom.wasm` — Compiled game binary
- `maelstrom.data` — Preloaded asset bundle

### 3.3 Custom HTML Shell

Replace the default Emscripten shell with a custom `index.html` that:
- Sizes the canvas correctly (800×600 or the game's native resolution)
- Adds a loading progress bar
- Hides the console output area
- Adds a fullscreen toggle button
- Provides mobile-friendly meta tags

Example shell template:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Maelstrom</title>
  <style>
    body { margin: 0; background: #000; display: flex; justify-content: center; align-items: center; height: 100vh; }
    canvas { display: block; }
    #loading { color: #fff; font-family: monospace; }
  </style>
</head>
<body>
  <div id="loading">Loading Maelstrom...</div>
  <canvas id="canvas" oncontextmenu="event.preventDefault()"></canvas>
  <script>
    var Module = {
      canvas: document.getElementById('canvas'),
      setStatus: function(text) {
        document.getElementById('loading').innerText = text || '';
      }
    };
  </script>
  <script src="maelstrom.js"></script>
</body>
</html>
```

---

## Phase 4: Code Modifications

### 4.1 Conditional Compilation Guards

Wrap all non-web-compatible code with `#ifdef __EMSCRIPTEN__` guards. Keep the native build working at all times — the web port should be additive.

### 4.2 Main Loop Refactor

Extract game loop logic into a single `void tick()` function:

```cpp
// In main.cpp or game.cpp
static bool running = true;

void tick() {
    if (!running) {
#ifdef __EMSCRIPTEN__
        emscripten_cancel_main_loop();
#endif
        return;
    }
    // Process input
    HandleEvents();
    // Update game state
    UpdateGame();
    // Render frame
    RenderFrame();
}

int main(int argc, char* argv[]) {
    InitGame();
#ifdef __EMSCRIPTEN__
    emscripten_set_main_loop(tick, 0, 1);
#else
    while (running) tick();
    CleanupGame();
#endif
}
```

### 4.3 Save Data via localStorage / IndexedDB

Maelstrom saves high scores and preferences to disk. Use Emscripten's IDBFS to persist data between sessions:

```cpp
#ifdef __EMSCRIPTEN__
#include <emscripten.h>
// Mount persistent storage
EM_ASM(
    FS.mkdir('/save');
    FS.mount(IDBFS, {}, '/save');
    FS.syncfs(true, function(err) {});
);
#endif
```

Call `FS.syncfs(false, ...)` after any save operation to flush to IndexedDB.

### 4.4 Audio

SDL2_mixer typically works out-of-the-box with Emscripten. If using OGG audio:

```cmake
-s USE_SDL_MIXER=2 -s SDL2_MIXER_FORMATS='["ogg"]'
```

Note: Browsers require a user gesture before playing audio. Handle this by waiting for a click/keypress before calling `Mix_OpenAudio`.

---

## Phase 5: Testing

### 5.1 Local Testing

Emscripten's `emrun` tool serves the files with proper MIME types:

```bash
emrun --no_browser --port 8080 .
# Then open http://localhost:8080/maelstrom.html
```

Or use Python's HTTP server:

```bash
python3 -m http.server 8080
```

### 5.2 Test Matrix

| Browser        | Engine  | Priority |
|----------------|---------|----------|
| Chrome/Chromium | V8/Blink | High    |
| Firefox         | SpiderMonkey | High |
| Safari          | JavaScriptCore/WebKit | Medium |
| Edge            | V8/Blink | Low     |
| Mobile Chrome (Android) | — | Medium |
| Mobile Safari (iOS) | — | Medium |

### 5.3 Performance Profiling

- Target 60 FPS on a mid-range desktop
- Use Chrome DevTools Performance tab for profiling
- Check WASM memory usage — set `INITIAL_MEMORY` appropriately
- Enable `ASSERTIONS=1` during development for debugging

### 5.4 Functional Checklist

- [ ] Game launches and displays title screen
- [ ] Keyboard controls work (arrow keys / WASD for ship movement)
- [ ] Shooting works (spacebar or mouse click)
- [ ] Asteroids spawn, split, and wrap around screen edges
- [ ] Lives and scoring system works correctly
- [ ] Sound effects play on game events
- [ ] Background music plays (if present)
- [ ] High score is saved between sessions (IndexedDB)
- [ ] Game over screen displays correctly
- [ ] Game can be restarted without page reload

---

## Phase 6: Deployment

### 6.1 GitHub Pages (Recommended)

```bash
# Create a gh-pages branch in the fork
git checkout --orphan gh-pages
git rm -rf .
# Copy build output
cp web-build/maelstrom.{html,js,wasm,data} .
# Rename html to index.html
mv maelstrom.html index.html
git add .
git commit -m "Deploy Maelstrom web build"
git push origin gh-pages
```

The game will be live at: `https://<username>.github.io/Maelstrom/`

### 6.2 COOP/COEP Headers (If Using Threads)

If threading is enabled, the server must send these HTTP headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

For GitHub Pages, this requires a custom `_headers` file (only works with Netlify/Cloudflare Pages — GitHub Pages does not support custom headers). In that case, use Netlify or Cloudflare Pages for hosting instead.

### 6.3 itch.io (Alternative)

Upload the HTML build to itch.io as a browser game. Itch.io supports WASM and handles the hosting. Set dimensions to match the game's native resolution.

---

## Phase 7: Update osgameclones Database

Once the web port is live, update the entry in `games/m.yaml` in this repository:

```yaml
- name: Maelstrom
  frameworks:
  - SDL2
  - WebAssembly
  langs:
  - C++
  licenses:
  - GPL2
  content: open
  development: complete
  originals:
  - Asteroids
  repo: https://github.com/<your-fork>/Maelstrom
  status: playable
  type: remake
  added: 2014-01-12
  updated: 2026-03-16
  url: https://<username>.github.io/Maelstrom/
  video:
    youtube: UQeSnOUqx-M
```

Key changes:
- Add `WebAssembly` to `frameworks`
- Update `url` to the live web build URL
- Set `development` to reflect active work
- Update `updated` date

---

## Summary Timeline

| Phase | Work Items | Estimated Effort |
|-------|-----------|-----------------|
| 1 | Environment setup | 0.5 day |
| 2 | Codebase audit | 1 day |
| 3 | Build configuration | 1 day |
| 4 | Code modifications | 2–4 days |
| 5 | Testing & bug fixes | 2–3 days |
| 6 | Deployment | 0.5 day |
| 7 | Update osgameclones | 0.5 day |
| **Total** | | **~8–11 days** |

---

## Key Risks and Mitigations

| Risk | Mitigation |
|------|-----------|
| Proprietary game assets (sounds/graphics) | Maelstrom's assets are GPL2; distribution is permitted |
| Multiplayer not working in browser | Disable for initial release; add WebSocket relay in v2 |
| Audio autoplay blocked by browsers | Wait for user gesture before initializing audio |
| Large `.data` asset bundle (slow load) | Compress assets; use lazy loading where possible |
| Safari WebGL performance | Test early; avoid features not supported in WebKit |
| Memory limits in WASM | Start with 64MB, use `ALLOW_MEMORY_GROWTH=1` as safety net |

---

## References

- [Emscripten Documentation](https://emscripten.org/docs/)
- [SDL2 + Emscripten Guide](https://emscripten.org/docs/porting/connecting_cpp_and_javascript/embind.html)
- [Maelstrom Source Repository](https://github.com/libsdl-org/Maelstrom)
- [SDL2 Emscripten Port](https://wiki.libsdl.org/SDL2/README/emscripten)
- [Emscripten File System API](https://emscripten.org/docs/api_reference/Filesystem-API.html)
