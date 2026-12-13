# Production notes for every film in scripts/

## TikTok safe zone (vertical 1080 × 1920)

TikTok lays its own interface over the video: the top tabs, the like / comment / share / profile buttons
down the right side, and the username, caption and sound line along the bottom. Anything under them is hidden.

Keep everything that matters inside the safe box: characters, signs, props the story points at, the hook,
captions, titles and the end card.

| Edge | Keep clear | Covered by |
|---|---|---|
| Top | 160 px | "Following / For You" tabs, search, LIVE |
| Right | 140 px | like, comment, save, share, profile, sound disc |
| Bottom | 480 px | username, caption (up to 3 lines), sound name |
| Left | 140 px | (nothing; mirrors the right margin so centred text stays centred) |

Safe box: **x 140–940, y 160–1440**. Background (wet street, walls, sky, reflections) may run to the edges.

How to check: render stills with the safe box drawn over them (the film's `?safe=1` overlay) at every
shot change and on every caption, and look for anything important outside the box.
