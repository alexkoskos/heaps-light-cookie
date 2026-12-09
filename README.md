# Heaps light cookie

Animated sun light cookie made with the [Heaps](https://heaps.io) engine and built for WebGL.
Everything is in one self-contained page, `index.html`.

**Live demo:** https://alexkoskos.github.io/heaps-light-cookie/

```
cookie = smoothstep(lo, hi, saturate(tex1*mul1 * tex2*mul2 - tex3*mul3))
```

Each texture is projected in world space along the sun direction. Each layer scrolls as a whole, and its offset is driven by a sum of sines, so the direction of motion keeps changing.

The **Objects** panel on the right lists the scene objects: toggle visibility, select, delete, and set the size, rotation and position of the selected one. **Texture for selected...** assigns an image to it. Textures are matched to FBX materials by file name; if there is no match and only one image was given, it goes on every material.

Controls:
- Sliders on the left.
- **Save settings...** / **Load settings...** (or drop a `.json` onto the page): all cookie, sun, sky and exposure parameters in a text JSON file.
- Click a cookie texture preview (or drop an image on it) to replace that layer; `default` restores it.
- Click a panel header to collapse or expand it. `A-` / `A+` change the UI size. A panel taller than the screen scrolls with the mouse wheel.
- `C`: cookie on/off.
- `W`: white clay.
- `H`: hide UI.
- `Space`: pause.
- `I` or **Import FBX...**: load your own FBX together with its textures (multi-select), or drag and drop them onto the page.
- `Del`: delete the selected object.
- Camera, touchpad friendly (Blender / Maya style): Alt+drag orbit, Alt+Shift+drag pan, Alt+Ctrl+drag zoom; middle / right mouse button also work. Scroll or pinch zooms, Shift+scroll pans, Alt+scroll orbits. Arrows orbit, Shift+arrows pan, PgUp / PgDn zoom. `F` frames the selected object, `Home` resets the view.
