# 3d video test

Yes, video works well; GIFs need a workaround. WebGL itself only knows about textures, so in both cases you're uploading frames to the GPU and mapping them onto geometry.

## Video

- texImage2D accepts an HTMLVideoElement directly, so you re-upload the current frame as it plays. Three.js wraps this as VideoTexture.

- Use requestVideoFrameCallback rather than uploading on every render tick, otherwise you push 30fps video 60 or more times a second.

- Autoplay needs muted and playsInline, or a user gesture.

- Cross-origin video needs CORS headers plus crossOrigin = "anonymous", or the upload throws a security error.

- Transparency is awkward: VP9/AV1 alpha in WebM isn't reliable in Safari. The portable trick is to pack colour and alpha side by side in one ordinary video and recombine them in the shader.

## GIFs

- Passing an animated GIF <img> to texImage2D gives you a static image, normally the first frame.

- To animate it, decode the frames yourself with ImageDecoder (WebCodecs) or a library such as gifuct-js, draw them to a canvas, and use that as the texture.

- It's usually better to convert to MP4/WebM, which is far smaller and hardware-decoded. For short loops or sprites, use a sprite sheet and shift the UVs, which costs one upload and then almost nothing per frame.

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

The practical limit is usually simultaneous decodes, not WebGL. A few 1080p streams are normally fine on desktop, but phones run out sooner, so pause anything off-screen. For a wall of screens, pack them all into one video and give each mesh its own UV region.

If you just need a flat, interactive video or iframe positioned in 3D, `CSS3DRenderer` overlays real DOM elements, though you lose proper depth occlusion and lighting.
I'll write it as a single self-contained file and check that it runs.

`video-scene.html` plays `clip.mp4` on a screen and on a rotating lit cube, with orbit controls and play, mute, and file-picker buttons. I ran it in desktop Chrome with a test clip, and playback, pausing, and swapping videos all worked. I haven't tried it in Safari or on a phone.

Put it next to `clip.mp4` and serve the folder over HTTP:

```bash
npx serve .
```

Then open /video-scene.html at the address it prints.

- Opening it by double-click: `clip.mp4` won't load over `file://`, because the browser treats it as cross-origin. The "Choose video" button should still work there, and the file stays on your machine.

- Why not `python -m http.server`: it ignores Range requests, which Safari needs for video and Chrome needs for reliable seeking.

- If the clip won't load: you'll see colour bars and a message. The usual cause is the codec, as HEVC support is patchy. This converts it to H.264:

```bash
ffmpeg -i in.mov -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart clip.mp4
```

The two surfaces show the main material choice. The screen uses MeshBasicMaterial, so it ignores lighting and looks like a display. The cube uses MeshStandardMaterial, so the video is shaded like a printed surface. Both share one texture, so each frame is uploaded only once.

Three.js is pinned to 0.170.0 and loads from jsDelivr, so you'll need to be online unless you vendor it.
