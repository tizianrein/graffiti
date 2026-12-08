# graffiti

Spray paint on a real wall, live in AR, from a web page. For iPhone, iPad and Android phones.

`index.html` is the whole thing. Point the phone at a wall, fix the wall with a tap, then paint with a finger
on the screen. The can sprays a cone: close to the wall the line is fine and dense, from further away it gets
wide and thin. Eight paints, three caps, undo, several walls, floors and tables too.

## How it gets AR

The page uses WebXR (`immersive-ar` with `hit-test`, and `dom-overlay` and `anchors` where the device has them).

- Android: Chrome has WebXR.
- iPhone and iPad: Safari has none. The page loads the Variant Launch SDK, which sends iOS visitors to the
  Launch viewer (an App Clip) and brings them back to the page with WebXR. The SDK key in `index.html` belongs
  to one Launch project and works only on the domains authorised there (launchar.app, Authorised Domains).
- three.js draws the picture and is loaded from jsdelivr.

The page has to be served over https from an authorised domain. With GitHub Pages: Settings, Pages,
"Deploy from a branch", `main`, `/ (root)`.

## How the paint is kept

A fixed wall is a flat frame in the room: x to the right, y up, z out of the wall. The paint lies in square
pieces of 0.64 m with 512 pixels a side, made where paint first lands, so a wall has no edge. Each puff of the
can is drawn into these pieces; only pieces that changed are sent to the graphics card. Where the device has
anchors, the wall follows its anchor.

## State

8 Dec 2026: first version (write on the page, then place the writing with Apple's AR viewer) replaced by live
painting; the first version is commit fc19b14. Tried in desktop Chrome with a WebXR emulator (IWER, a Quest
in a scanned room): finding a wall, fixing it, painting by touch and by controller, walking around, undo,
a second wall, a table, clear, end. Not yet tried on a phone, and not yet inside the Launch viewer.
