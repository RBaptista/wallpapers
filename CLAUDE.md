# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

An image-only repo of wallpapers for [RBaptista/dotfiles](https://github.com/RBaptista/dotfiles). There is no code, build, lint, or tests here. Each top-level folder is a theme (`cyan/`, `red/`); the folder name must match a theme in the dotfiles (`theme/themes/<name>`).

How it's consumed (lives in the dotfiles, not here):
- `install.sh` clones this repo to `~/Pictures/wallpapers` with `--depth 1`.
- `set-theme.sh <name>` points the wallpaper rotation (`wallpaperd.sh`, awww), hyprlock and the SDDM login screen at `~/Pictures/wallpapers/<name>/`. Each theme file in the dotfiles (`theme/themes/<name>`) names a `lock=` image and a `login=` video in its folder: never move or rename those two without updating that file.

So renaming or removing a theme folder breaks the dotfiles theme of the same name, and adding a theme needs both a folder here and `theme/themes/<name>` in the dotfiles.

## "Commit and push" workflow

The user's flow is to drop downloaded images into a theme folder, then ask Claude to "commit and push". When asked, do all of this without further prompting:

1. Find new images with `git status --porcelain` (untracked or added files in theme folders).
2. Open each image with the Read tool to see what it shows, and rename it (`mv`) to a descriptive kebab-case name. Keep the original extension, drop source IDs and resolution suffixes, and don't reuse a name that already exists in that folder.
3. If an image's main colour clearly doesn't match its folder, don't move it. List it in the summary so the user can decide.
4. Commit with a conventional message (e.g. `feat: add new cyan and red wallpapers`), then `git push` to `origin main`.
5. Report the old → new names.

## Conventions

- Files are named with descriptive kebab-case names of what the image shows (e.g. `crimson-moon-clouds.png`, `turquoise-lake-waterfall.png`), not source IDs.
- An image belongs in the folder whose color matches its dominant palette, regardless of its name (see commit `3609060`, which moved `red-portal-machinery.png` from `cyan/` to `red/`).
- Both `.png` and `.jpg` are in use.
- Each folder also holds one or more `.mp4`: the one named by `login=` is the login screen video, the rest are
  kept alternates (never delete them; the user is still picking). The wallpaper rotation and picker only take
  image extensions, so videos never become wallpapers.

## Login videos

The SDDM login screen plays `login=` sharp, looped and muted when it's a video (a still image is blurred
instead). The current set came from MoeWalls (https://moewalls.com; Wallhaven has no animated wallpapers),
picked by the folder's mood like any wallpaper. Get the full download, not the site's 720p preview clip,
then make it 1080p (the monitors' size) without audio, keeping it under ~16 MB:

    ffmpeg -i in.mp4 -vf scale=1920:1080:flags=lanczos -c:v libx264 -preset medium -crf 18 \
        -pix_fmt yuv420p -an -movflags +faststart out.mp4

Raise `-crf` (to ~27) for very detailed clips: the bamboo forest was 58 MB at 18 and looks the same at 16 MB.
A clip that is already 1080p just needs its audio dropped (`-map 0:v:0 -c copy -an`).

What makes a login video work (green, red, mono set the bar; decided 2026-11-09): a dark scene, one glowing
focal subject in the theme's colour, and a dark, calm bottom-right third, where the clock, date and password
field sit. Bright clutter there (a lit car, a big blurred flower) is the usual reason a clip falls short; a
clip with no direction can be mirrored with `hflip` to move it to the left. MoeWalls burns a faint "recorded by
moewalls.com" into the bottom-right, so crop 5% off that corner (`crop=iw*0.95:ih*0.95:0:0`, or
`:iw*0.05:0` after `hflip`) before scaling. Downloads: the page's `data-url` goes to
`https://go.moewalls.com/download.php?video=<data-url>`.
- Commit messages use conventional-commit prefixes (`feat:`, `fix:`).

## Theme moods

Several themes share a hue, so a folder is defined by mood as well as colour. When an image could fit two folders, the mood decides. Decided on 2026-11-01, when pink/purple and the blues were split this way.

- `pink/` (Dracula): loud. Neon, synthwave, cyberpunk, magenta glow, saturated pink sunsets.
- `purple/` (Catppuccin): quiet twilight. Dusk, mist, night forests, fantasy, calm violet skies.
- `cyan/` (Tokyo Night, the default): electric. Sci-fi, tech, HUDs, neon, night auroras, underwater glow.
- `blue/` (Kanagawa): indigo night Japan. Torii, temples, rainy neon streets, moonlit cities.
- `frost/` (Nord): bright snow and ice. Daylight, white, overcast, glaciers. Night auroras go to cyan; frost keeps only `night-aurora-tundra` (its login image before the login videos).
- `amber/` (Gruvbox): warm gold and orange. Sunsets, deserts, golden light, fire.
- `green/` (Everforest): forests, ferns, lush nature, terminal/matrix green.
- `red/` (Rosé Pine palette, true-red accent): crimson. Blood moons, red shrines, fire.
- `mono/`: black and white, near-grey, a single small colour accent at most.

An image goes in exactly one folder.

## Adding wallpapers from Wallhaven

How the 2026-10-31 top-up was done; reuse it.

1. Search the API with curl (`https://wallhaven.cc/api/v1/search`): `categories=110` (general + anime), `purity=100` (SFW), `atleast=1920x1080`, `ratios=16x9,16x10`, `sorting=toplist`, `topRange=1y` (the default 1M returns very few), `colors=<hex>` from Wallhaven's fixed colour list plus a mood word in `q` (`snow`, `dusk`, `fog`, `japan night`). Skip files over ~9 MB. Use curl rather than a script with a spoofed user agent: the API rejects Python's default one.
2. Download the small thumbnails, build numbered contact sheets with `montage`, look at them, and pick by mood (above), not only by colour.
3. Before adding, compare every pick against the whole repo with a perceptual hash (9x8 grayscale dHash; flag distance ≤ 12). Toplist results overlap heavily with what's already here. Dark or flat images give false matches, so confirm flagged pairs by eye.
4. Name and commit as in the workflow above.

## "Get new wallpapers" workflow

When the user asks to "get new wallpapers" (or similar), do all of this without further prompting:

1. Count images per folder and top up the 3 themes with the fewest images. There's no target count: every run
   grows the bottom 3, so the themes keep rising together. `cyan/` (the default) is much bigger and is only
   included if it ever falls into the bottom 3; it isn't excluded by rule.
2. For each theme, read its entry in `THEMES.md` (palette, accent, lock/login, Wallhaven colours and `q` words, taken from the dotfiles) and search Wallhaven as in "Adding wallpapers from Wallhaven" below. Toplist pages overlap with what's here, so go to `page=2`+ or `topRange=all` when page 1 is mostly known.
3. Download thumbnails into the scratchpad, build contact sheets with `montage`, look at them, and pick 5–10 per theme by mood.
4. dHash the thumbnails against the whole repo (flag ≤ 12, confirm by eye) and drop duplicates.
5. Download the full images (skip > 9 MB) and dHash them again: Wallhaven's small thumbnails are cropped to 3:2, so exact repo duplicates can slip past step 4 (four did on 2026-11-04). Open each one with Read, give it a descriptive kebab-case name, check the name isn't already used in any folder, and put it in its folder. If a pick's colour fits another theme better, put it there.
6. Commit (`feat: more <themes> wallpapers`), push to `origin main`, and report what was added per theme with before → after counts.

If a theme changes in the dotfiles (new accent, lock image, login video, palette), update `THEMES.md`.

