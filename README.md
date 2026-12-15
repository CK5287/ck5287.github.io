# CK Games website

Live at **https://ck5287.github.io** (GitHub Pages: free, no domain or hosting needed).

## What is in this folder

| Path | What it is |
|---|---|
| `index.html` | The home page that lists every game |
| `style.css` | How the home page looks |
| `images/` | Pictures for the game cards. `share.jpg` shows when the site link is shared |
| `flood-rescue/` | The web version of Sunimbus: Flood Rescue. Do not edit by hand: it is rebuilt from the game |
| `.nojekyll` | Tells GitHub Pages to serve every file exactly as it is |

## Update Flood Rescue after changing the game

In the game's folder (`gamemario`), run `./build_web.sh`. It rebuilds the web version and
copies it into `flood-rescue/` here. Then publish the site again.

## Add a new game

1. Make its web version (for a pygame game, with pygbag, as Flood Rescue does) and put it in a
   new folder here named after the game, in lowercase with dashes, for example `space-cats/`.
   The folder must contain an `index.html`.
2. Add a picture of the game to `images/` (16:9, about 800 pixels wide, JPEG).
3. In `index.html`, copy the block between `ONE GAME` and `END OF GAME`, paste it below, and
   change the link, picture, name, description and tags.
4. Publish the site again. The game will be at `https://ck5287.github.io/space-cats/`.

Save data: every game on this site shares the browser's storage, so each game must save under
its own name. Flood Rescue uses `sunimbus-flood-rescue-save`.
