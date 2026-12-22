# video3d

A spike exploring video (and animated GIFs) as WebGL textures with Three.js.

![video-scene.html playing clip.mp4 on a flat screen and a lit, rotating cube](images/screenshot.png)

## What's in the demo

`video-scene.html` is a single self-contained page that plays `clip.mp4` on two surfaces:

- **Screen**: `MeshBasicMaterial`, so it ignores lighting and reads as a display.
- **Rotating cube**: `MeshStandardMaterial`, so the video is shaded like a printed surface.

Both share one `VideoTexture`, so each frame is uploaded once. The page also has orbit controls and Play/Pause, Mute, and Choose video buttons.

Three.js is pinned to `0.170.0` and loaded from jsDelivr via an import map, so you need to be online unless you vendor it.

## Quick start

Put `clip.mp4` next to `video-scene.html` and serve the folder over HTTP:

```bash
npx serve .
```

Then open `/video-scene.html` at the address it prints.

## Troubleshooting

- **Opened by double-clicking (`file://`)**: `clip.mp4` won't load because the browser treats it as cross-origin. The **Choose video** button still works, and the file stays on your machine.
- **Why not `python -m http.server`?** It ignores Range requests, which Safari needs for video and Chrome needs for reliable seeking.
- **Colour bars and an error message**: the clip didn't load. The usual cause is the codec, because HEVC support is patchy. Convert it to H.264:

  ```bash
  ffmpeg -i in.mov -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart clip.mp4
  ```

## Tested on

- Desktop Chrome: playback, pausing, and swapping videos all work.
- Safari and mobile: not yet tested.

## Notes

WebGL only knows about textures, so both video and GIFs come down to uploading frames to the GPU and mapping them onto geometry. Video works well, but GIFs need a workaround.

### Video

- `texImage2D` accepts an `HTMLVideoElement` directly, so you re-upload the current frame as it plays. Three.js wraps this as `VideoTexture`.
- Use `requestVideoFrameCallback` rather than uploading on every render tick, or you'll push 30 fps video 60 or more times a second.
- Autoplay needs `muted` and `playsInline`, or a user gesture.
- Cross-origin video needs CORS headers plus `crossOrigin = "anonymous"`, or the upload throws a security error.
- Transparency is awkward because VP9/AV1 alpha in WebM isn't reliable in Safari. The portable trick is to pack colour and alpha side by side in one ordinary video and recombine them in the shader.

Minimal setup:

```javascript
const video = Object.assign(document.createElement("video"), {
  crossOrigin: "anonymous", loop: true, muted: true, playsInline: true,
  src: "clip.mp4",
});
video.play().catch(err => console.error("Playback blocked:", err));

const texture = new THREE.VideoTexture(video);
texture.colorSpace = THREE.SRGBColorSpace;
const screen = new THREE.Mesh(
  new THREE.PlaneGeometry(16, 9),
  new THREE.MeshBasicMaterial({ map: texture, toneMapped: false })
);
scene.add(screen);
```

### Animated GIFs

- Passing an animated GIF `<img>` to `texImage2D` gives you a static image, normally the first frame.
- To animate it, decode the frames yourself with `ImageDecoder` (WebCodecs) or a library such as gifuct-js, draw them to a canvas, and use that canvas as the texture.
- It's usually better to convert to MP4/WebM, which is far smaller and hardware-decoded. For short loops or sprites, use a sprite sheet and shift the UVs, which costs one upload and then almost nothing per frame.

### Performance and alternatives

- The practical limit is usually how many videos can decode at once, not WebGL. A few 1080p streams are normally fine on desktop, but phones run out sooner, so pause anything off-screen.
- For a wall of screens, pack them all into one video and give each mesh its own UV region.
- If you only need a flat, interactive video or iframe positioned in 3D, `CSS3DRenderer` overlays real DOM elements, but you lose proper depth occlusion and lighting.
