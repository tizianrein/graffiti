# graffiti

Write on a page with a finger, then put the writing on a wall in AR. For iPhone and iPad.

`index.html` is the whole thing: one file, nothing to install, nothing loaded from elsewhere.

Lines in eight paints and three widths, with runs of paint if wanted. "on the wall" writes the lines as a flat mesh
into a usdz file, in the browser, and opens it in Apple's AR viewer (AR Quick Look), anchored to a vertical plane.
The longer side of the writing gets the chosen size (0.3 to 4 m). In AR it can be moved, turned and scaled.

## Online

The page has to be opened from a web address; opened as a file from disk it does not start AR.
With GitHub Pages: push this folder to a repository, then Settings, Pages, "Deploy from a branch", `main`, `/ (root)`.

## The file

The writing lies in the x-z plane and faces +y, 4 mm off the wall. Strokes of one colour in a row are one mesh,
each mesh 0.6 mm above the last. Triangles, one normal per vertex, no textures, nothing see-through.

## State

8 Dec 2026: page written. Tried in Chrome on a desktop: drawing, undo, the file. The file opens with usd-core,
passes its validators, and all triangles face +y. Not yet tried on a phone: whether the AR viewer takes the file,
and whether the writing stands upright on the wall (assumed: +x to the right, -z up).
