# AR in the browser: an example to build from

How to make a web page that puts things into the room around you, on an iPhone, an iPad or an Android phone, with nothing to install.
The example here is a spray can for real walls. The can is only the example: the aim is that you build something of your own the same way.

<p>
  <img src="docs/paint.gif" width="32%" alt="A wall is found, then painted with a finger">
  <img src="docs/walk.gif" width="32%" alt="Walking along the wall and painting more">
  <img src="docs/smile.gif" width="32%" alt="A detail on a poster, then the whole wall from the side">
</p>

Finding the wall and painting. Walking along it and painting more. A detail, then the whole wall from the side: the paint stays where it is.

The example, recorded on an iPhone: <https://tizianrein.github.io/graffiti/>

## What it is made of

| Piece | What it does | Where it comes from |
|---|---|---|
| WebXR | The browser's own AR: camera picture, position of the phone in the room, real surfaces. | Built into Chrome on Android. |
| Variant Launch | Brings WebXR to iPhone and iPad, where Safari has none. | One script tag and a key from [launchar.app](https://launchar.app). |
| three.js | Draws 3D things into the camera picture. | Loaded from a CDN by one line. |
| GitHub Pages | Serves the page over `https`, which AR needs. | Free for public repositories. |

There is no build step and nothing to install. A page is one HTML file.

## 1. Get the starter running

`starter.html` is the smallest useful AR page, about 100 lines: a ring shows where the phone points, a tap puts a cube there.

1. **Fork** this repository on GitHub.
2. **Get a Launch key.** Make an account and a project at [launchar.app](https://launchar.app). Copy the script tag under "Your SDK Key"
   and put it in place of the one in `starter.html` (line 9).
3. **Authorise your domain.** In the same project, under "Authorised Domains", add `yourname.github.io`.
   A key works only on the domains of its own project, so the key in this repository will not work on your page.
4. **Turn on Pages.** In your fork: Settings, Pages, "Deploy from a branch", `main`, `/ (root)`.
5. **Open it on the phone:** `https://yourname.github.io/graffiti/starter.html`.
   An iPhone shows the banner below: tap **Open**. Android asks for the camera.

<img src="docs/launch-banner.png" width="360" alt="The banner of the Variant Launch viewer in Safari">

Android does not need the key, so steps 2 and 3 can wait if you only test there.

## 2. The five building blocks

Every AR page of this kind has the same five parts. They are numbered the same way in `starter.html`.

**1. WebXR for the iPhone.** One script tag, first thing in the `<head>`. On iOS it sends the visitor to the Launch viewer, which opens your page with WebXR in place.

**2. A scene.** three.js with `renderer.xr.enabled = true`. All lengths are metres. The origin is where the phone was when AR started, y points up.

**3. A session.** This turns the camera on. It has to be asked for from a tap.

```js
const session = await navigator.xr.requestSession('immersive-ar', {
  requiredFeatures: ['local', 'hit-test'],
  optionalFeatures: ['dom-overlay'],
  domOverlay: { root: document.getElementById('ui') }    // HTML that stays visible in AR
});
await renderer.xr.setSession(session);
```

**4. A hit test, every frame.** The device says where a ray meets a real surface: a place, and how the surface is turned (y points out of it).

```js
const hits = frame.getHitTestResults(hitSource);
const pose = hits[0].getPose(renderer.xr.getReferenceSpace());
ring.matrix.fromArray(pose.transform.matrix);
```

**5. Your idea.** A tap arrives as the event `select`. What happens then is up to you: in the starter a cube appears, in the example paint lands on the wall.

## 3. Make it your own

Change step 5 first, and keep the rest until it gets in your way.

| You want to | Change |
|---|---|
| place your own model at 1:1 | Load it with three.js' `GLTFLoader` and add it where the cube is added. One unit in the model is one metre in the room. |
| draw or write on a surface | Keep the surface from the first hit, then cut a ray with it every frame. This is what the example does. |
| measure | Remember two hits and show the distance between them. |
| leave notes in a room | Put a text sprite or a marker at each hit. |
| add buttons and sliders | Ordinary HTML inside the `domOverlay` element. It has to be a direct child of `<body>`. |
| keep things exactly in place | Ask for the feature `anchors` and call `hit.createAnchor()`. See `follow()` in `index.html`. |

The work loop: edit, commit, push, wait about a minute for Pages, reload on the phone.

## What goes wrong

- **Nothing starts.** AR needs `https`. A file opened from disk will not do, and the request has to come from a tap.
- **The key does not work.** The exact host has to be authorised, `yourname.github.io`, not `github.io`.
- **The camera picture is hidden.** On iOS it lies behind the page. Give `body` and everything above the canvas a transparent background while AR runs.
- **Buttons vanish in AR.** Only the `domOverlay` element stays visible.
- **No surface is found.** Plain white walls are hard, mostly on phones without LiDAR. Move slowly; posters, edges and texture help.
- **You cannot see the error.** Connect the phone to a computer: Safari's Web Inspector for the Launch viewer ([how](https://launch.variant3d.com/docs/using-devtools-with-launch-viewer)), `chrome://inspect` for Android.
- **Too many taps to get in.** In the Launch dashboard, "Generate Launch Codes" makes a QR code that opens the viewer directly, without the detour through Safari.

## The example: a spray can

`index.html` is the same five blocks grown into a small app, about 560 lines.
Look at a wall until a white ring lies on it, then paint with a finger. Close to the wall the line is fine and dense, from further away it gets wide and faint.
The bar has eight paints, three caps, `undo`, `clear`, `new wall` and `end`.

| What happens | In the code |
|---|---|
| The session starts, without a tap where the device allows it. | `start()`, `tick()` |
| A ring follows the hit test. | `aim()` |
| The first touch turns the hit into a fixed wall: x to the right, y up, z out of the wall. An anchor keeps it in place. | `fix()`, `follow()` |
| A ray from the camera through the finger is cut with that wall. The result is a point in metres on the wall. | `spray()`, `meet()` |
| Soft dots are drawn into 2D canvases that lie on the wall as textures. | `paintAlong()`, `puff()`, `tile()` |

<img src="docs/ray.svg" width="720" alt="A ray through the finger meets the fixed wall, which is divided into square pieces">

The paint lives in square pieces of wall, 0.64 m wide with 512 pixels a side. A piece is made when paint first lands on it, so a wall has no edge and empty parts cost nothing.

<img src="docs/cone.svg" width="720" alt="Animation: the further the phone is from the wall, the wider and fainter the spray">

Its limits: the paint is gone when the session ends, and nothing hides it, so it shows through things that stand in front of the wall.

## Further reading

- [WebXR Device API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API) at MDN
- [WebXR samples](https://immersive-web.github.io/webxr-samples/) of the Immersive Web group
- [three.js WebXRManager](https://threejs.org/docs/#api/en/renderers/webxr/WebXRManager)
- [Variant Launch docs](https://launch.variant3d.com/docs) and their [examples](https://github.com/Variant3d/launch-examples)

## State

8 Dec 2026. The spray can works on an iPhone through the Launch viewer; the clips above show it. The clips are from the first build,
where a tap fixed the wall before painting. Since then the first touch does both and the page tries to go into AR without a tap;
these two changes and `starter.html` have so far only run in desktop Chrome with a WebXR emulator (IWER). Android has not been tried.
