# Heaps light cookie

Animated sun light cookie made with the [Heaps](https://heaps.io) engine and built for WebGL.
Everything is in one self-contained page, `index.html`.

**Live demo:** https://alexkoskos.github.io/heaps-light-cookie/

```
cookie = smoothstep(lo, hi, saturate(tex1*mul1 * tex2*mul2 - tex3*mul3))
```

Each texture is projected in world space along the sun direction. Each layer scrolls as a whole, and its offset is driven by a sum of sines, so the direction of motion keeps changing.

Controls:
- Sliders on the left.
- `C`: cookie on/off.
- `W`: white clay.
- `H`: hide UI.
- `Space`: pause.
- Mouse: orbit, pan and zoom.
