# AGENTS.md: Three.js (3D) game template

This repo is an Oyunido game template, or a game made from one. Games made from it are published on the Oyunido site (https://oyunido.com) and play on phones and computers inside a sandboxed frame.

The README is for humans (Turkish first, English below). This file is for AI coding agents. Read it all before changing anything, and read section 2 before handing in a game: makers hand in a ZIP on the site, never a GitHub repo.

The people using this template are often not developers. Explain what you do in plain words, and ask before anything that changes a GitHub account or repo settings.

Template: https://github.com/alter-team/game-template-threejs (example game: Mücevher Avı (`mucevher-avi`); `scripts/check.mjs` rejects that example slug, so every game must set its own).

## 1. This template

- `game.json`: the game's details. `dir` is `game`.
- `game/`: the whole game. `game/index.html` is required (it holds the import map for Three.js). `game/main.js` is the example game; replace it. Models, textures and sounds go in `game/assets/`.
- `game/lib/`: Three.js 0.186.1 (`three.module.js`, `three.core.js`, license), included in the repo. Don't edit it or swap it for a CDN link. Extra Three.js add-ons must be copied into `game/lib/` too.
- `game/oyun-sdk.js`: the site SDK. Don't edit it; load it in `index.html` before the game code.
- `scripts/check.mjs`: the same checks the site runs before publishing. Don't edit it. There is no GitHub Actions workflow: a finished game is handed in as a ZIP (section 2).

- Test: `npx serve game`, then open the address it prints (a local server is required for the ES modules). Opened outside the site, the game runs in preview mode (scores stay in the browser; `?lang=en` and `?player=Ali` test those cases).
- Before every commit: `node scripts/check.mjs`.
- Everything the game loads must be inside `game/`: no CDN or other websites.

SDK files for this template (copy unchanged from the template if missing, 2.6; never edit): `game/oyun-sdk.js` and `game/lib/`.

## 2. Handing in a finished game

This section is the same in all five templates (JS, Phaser, Three.js, Godot, multiplayer JS). Follow it whenever someone asks to "hand in", "submit", "publish", "upload" or "put the game on the site".

### 2.1 How a game reaches the site

Everything below is true for the site's publishing code. Do not assume anything else.

- Makers (students, interns, anyone outside the core team) hand in a **ZIP file on the site**. They get no access to the organization on GitHub, and no repo is moved, transferred or shared.
- **Students** sign in on the site and open **Oyun Atölyem** (`/ogrenci`). Each game has its own page there: the student writes the idea, picks a template, downloads the **starter package** (this template with `game.json` partly filled in and an `OGRENCI.md` note), and later uploads the finished ZIP on that same page.
- **Anyone else** sends the ZIP to the site owner, who uploads it on `/admin` → **Publish a version** → **Upload zip**.
- The site runs the same checks as `node scripts/check.mjs` on the ZIP, then publishes the folder that `game.json` → `dir` names.
- The first version waits for the site owner's approval on `/admin`. After that, each new upload of the same game goes live by itself in about a minute.
- The **slug** in `game.json` is the game's address (`/oyun/<slug>`) and its identity. A student's starter package already has the slug the site gave that game, and an upload with any other slug is refused. Never change `slug` once it is set.
- Only that student (and the site owner) can upload new versions of a game.
- A git repo in a personal account is fine for keeping your own history, but it never publishes, and nobody needs to move it anywhere.
- There are **no secrets, passwords or tokens to set up**. Never ask for one, and never add one.
- The site keeps the first approved version as the game's backup. Later versions are not kept, so keep your own copy (a folder, or your own git repo) of every version you hand in.
- Only the core team publishes from GitHub, from repos inside the organization (2.7). Makers don't use that route.

### 2.2 Rules for agents

- Don't create, transfer or rename repos in the organization, and don't ask for an invitation to it or for collaborator access. Handing in is a ZIP. If someone asks to "move the game into oyun-team" or "transfer the repo", explain in one sentence that this route was retired and make the ZIP instead (2.4).
- Never edit `scripts/check.mjs` or the SDK files listed in section 1 to "make it pass". If they are missing or broken, copy them unchanged from the template (2.6).
- Never change `slug` in `game.json` after it is set (by the starter package or by the first upload).
- Don't add a GitHub Actions workflow. Nothing uses one.
- Only the site owner can approve a game. Do not look for a way around it.
- The human may not be a developer: say in plain words what you did and where the ZIP is when it is ready.

### 2.3 Before making the ZIP

Run this in the game's folder:

```sh
node scripts/check.mjs             # must print "✓ <slug> hazır / ready" (Godot: export first, see section 1)
```

Then check:

- `game.json`: `slug` is the game's own (the starter package's, never the template's example), `author` is a nickname (not `takma-adin`), and the other fields (category, orientation, age, audience, benefits, skills, measures) describe this game, not the example game.
- The whole game is inside the folder that `game.json` → `dir` names, with `index.html` at its top. Nothing is loaded from the internet.
- File names match the code exactly, including upper and lower case. The site runs on Linux, where `Player.png` and `player.png` are different files, so a game that works on Windows or macOS can miss images on the site.
- Files and folders starting with `.` inside the game folder are left out of the published game. Don't put assets there.
- The game folder is at most 60 MB. Shrink assets if not (compressed images, `.ogg` or `.mp3` audio).

### 2.4 Making the ZIP

- Zip the **whole project folder**: `game.json` at the top (or inside one top folder, as GitHub's **Code → Download ZIP** makes it), the game folder, `scripts/`, and the notes (`README.md`, `AGENTS.md`, `CLAUDE.md`, and `OGRENCI.md` if there is one). Section 3 lists this template's files.
- Leave out `node_modules/`, older ZIPs, and anything that is not part of the game.
- The ZIP may be at most 200 MB, and the game folder inside it at most 60 MB.
- On a computer: right-click the folder → **Compress** (macOS) or **Send to → Compressed (zipped) folder** (Windows). In a terminal, from the folder above the game: `zip -r <slug>.zip <game-folder> -x '*/node_modules/*' '*.zip'`.

### 2.5 Uploading and reading the result

- **Student:** `/ogrenci` → the game's page → choose the ZIP → upload. The page answers at once: live, waiting for approval, or what the check found.
- **Anyone else:** send the ZIP to the site owner, who uploads it on `/admin` and sees the same answer there.

| What you see | Cause | Fix |
|---|---|---|
| `game.json slug must be "x"` | The ZIP's slug is not the one the site gave this game | Put `"slug": "x"` back in `game.json` |
| `slug: change the example slug to your own` / `author: put your own nickname` | `game.json` still has the template's example values | Fill in `game.json` |
| `game/index.html is missing` (or `build/...` in Godot) | No `index.html` at the top of the game folder | See section 1 for this template's game folder |
| `game.json is missing` | `game.json` is not at the top of the ZIP, or the ZIP has more than one folder level | Zip the project folder itself (2.4) |
| `game is larger than 60 MB` | The game folder is too big | Shrink assets (2.3) |
| `slug "x" is already used by another game` | Another game owns this slug | Pick another slug if this game never published; otherwise ask the site owner |
| `thumbnail ... is not in the game folder` | Wrong thumbnail path | Fix `game.json` → `thumbnail` |
| `server error` or anything about GitHub | The site itself | Tell the site owner |
| Waiting for approval for a long time | Normal for a first version | The site owner approves it on `/admin` |

### 2.6 The game was not made from a template, or files are missing

The project needs these, copied unchanged from the matching template (named at the top of this file): `scripts/check.mjs`, `game.json` (then filled in; a student keeps the slug from the starter package), `.gitignore`, and the SDK file(s) listed in section 1. The game itself must sit in the folder that `game.json` → `dir` names, with an `index.html` at its top level. Run `node scripts/check.mjs` until it passes, then make the ZIP (2.4).

### 2.7 Core team only: publishing from a repo in the organization

The site owner's team and the game factory also publish from GitHub. Makers never do.

- The repo is private, inside the `alter-team` organization, created there with **Use this template**, and named **`oyunido-<game>`**: lowercase, Turkish letters made plain (ç→c, ğ→g, ı→i, İ→i, ö→o, ş→s, ü→u), `_` between words, for example `oyunido-gece_lambasi`. The site never reads a repo without the `oyunido-` prefix.
- The site owner adds the new repo to the site's GitHub App. Only repos on that list publish.
- Every push to `main` publishes: the site downloads that commit, checks it and publishes it. Nothing runs on GitHub (no Actions). The result shows next to the commit as a ✓ or ✗ named **oyunido / yayın** (hover it for the message), and on `/admin`.
- The slug is tied to the full repo name the first time it publishes. After that, don't rename the repo and don't change the slug.
- Only `main` publishes. A repo ticked as **Template repository** in Settings never publishes.
- Don't use **Git LFS** (the site's download does not include LFS files). GitHub refuses files over 100 MB, and the site refuses a repo download over 200 MB.
- Never force-push or rewrite history on `main`.
- No ✓ or ✗ after a push: the push was not to `main`, the repo is not on the App's list, it is ticked as a template, or the site was busy. Ask the site owner to click **Publish again** on `/admin`.
- An old `.github/workflows/publish.yml` from before can be deleted; nothing uses it.

### 2.8 Games that were published from an old repo

- Games made earlier in makers' own repos (moved into the old `oyun-team` organization) keep their address, scores and players. Those repos no longer publish.
- New versions are handed in as a ZIP (2.4) with the **same slug**, sent to the site owner. The upload replaces the live version and stays tied to the game.

## 3. Three.js (3D): notes for handing in

- Nothing is built on the site: what is in `game/` is exactly what is published, including `game/lib/`.
- In the ZIP (2.4), include `game/` (with `lib/` and `assets/`), `game.json`, `scripts/`, `.github/`, `.gitignore`, `README.md`, `AGENTS.md`, `CLAUDE.md`. Leave out `node_modules/` and `game.zip`.
- 3D models and textures are the usual reason for the 60 MB limit; use compressed `.glb` files and smaller textures before handing in.
- Publishing takes well under a minute after the upload.

## 4. Measuring progress for parents

This section is the same in all four templates. **Read [MEASURING.md](MEASURING.md) before adding or changing measures**: it has the measure catalog, the rules and example code, in Turkish and English, for makers and agents alike.

In short:

- The site shows parents how a child improves in a game over time, compared only with the child's own earlier play, never with other children. A score can't show that, so each game also reports **measures**. Scores and leaderboards stay as they are: keep calling `submitScore`.
- Declare 1 to 3 in `game.json` → `measures`: `{ "id", "skill", "unit", "better", "label": { "tr", "en" } }`. Prefer a catalog `id` (`reaction_ms`, `hit_rate`, `avoid_rate`, `tap_accuracy`, `catch_rate`, `lives_lost`, `timing_accuracy`, `beat_error_ms`, `placement_accuracy`, `memory_span`, `extra_moves`, `retries`, `win_rate`, `blunders`, `solve_ms`, `early_actions`); its `skill`, `unit` and `better` must match the catalog, and the `skill` must also be in the game's `skills`. `scripts/check.mjs` enforces this, warns on ids outside the catalog, and warns when a game has no measures.
- Report each try once: `OyunSDK.measure(id, value, level)` in JavaScript, `Oyun.measure(id, value, level)` in Godot. Pass `level` (1, 2, 3...) only when the difficulty changes; only tries at the same level are compared. The SDK batches tries and never blocks the game.
- Measure one thing the child controls, not the score or luck. Keep a game clock that stops while paused. Skip tutorials and rounds with fewer than 5 events. Count failed tries too (a miss is 0, a lost level's mistakes count), and where a game has mistakes, add a mistake count (`lives_lost`, `blunders`, `retries`). Never collect anything but play, and never claim a skill improves outside the game.
- The example game is a complete, working example.
