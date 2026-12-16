# to boldly go · טריטוריות

A 3D version of the Miro board "to boldly go - טריטוריות". The clusters float above a dotted Miro-style floor.

- **X axis:** דיגיטלי ↔ פיזי
- **Y axis:** מחקרי ↔ יישומי
- **Z axis:** משחקי (playfulness). The colour sets each cluster's height: yellow is lowest, then orange, then red.

Live: https://lukori.github.io/territories/

## Controls
- Drag to pan. Use the wheel or a pinch to zoom.
- Shift + drag, a right-drag or the rotate tool orbits the view.
- The 2D button gives the flat top view, like Miro. The 3D button goes back to the angled view.
- The page opens in the flat 2D view.
- Tap a card to enlarge it and open its link. Tap a sticky to edit it. The note button (N) adds a free note.
- The height tool (↕, key Z) moves things on the playfulness axis. Tap anything in a territory to pick all of it: a territory always moves as one group. Then drag up or down, use the slider, or press the ↑ ↓ keys. "איפוס" puts it back.

Edits, notes and heights are saved in the artifact's database on claude.ai. On GitHub Pages they stay in each visitor's browser.

## Territories laid out by hand
FRICTION and שכבות copy the Miro layout: every item has `at:[left, top, width]`, stickies use `stickyAt`, and `lines` draws the board's connectors. שכבות also holds "שפה של כיף" and "רפרנס לשחר", all at one height (orange, 380).

The floor is painted at a third of its size and scaled up. At full size it used so much memory that browsers dropped pictures in the 3D view.

## Unrated clusters
Clusters with `play:'none'` have no playfulness dot on the Miro board yet. They float at z 200 (`UNSET`) with a white floor dot. Give one a colour by changing it to `red`, `orange` or `yellow`.

A `z` on a cluster is a height set by hand with the height tool, and it wins over the colour. FRICTION has `z:549` and מוצרים שמקשרים בין אנשים has `z:1339`.

## Tuned values (in `index.html`)
- Cluster heights (`PLAY`): yellow 70, orange 380, red 700. Before these were 120 / 330 / 560.
- The "משחקי ↑" label sits at z=1800 and the pole is 1780 tall. The label is outlined, at the same size as the axis labels.
- Axis labels lie flat in the 2D view. They stand up, perpendicular to the floor and facing the camera, when the pitch is over 35° or the yaw is over 50°.

The first images were cropped from screenshots of the Miro board. Those added on 2026-12-16 come from the original files, scaled to 700px wide. `docs/` holds the two research PDFs written for this project. Other people's papers and books are linked to their official pages, not stored here.
