<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:120914,50:4d1025,100:b33b47&text=Chase's%20Halloween%20Heat&fontColor=f8efe7&fontAlignY=38&desc=Cartoon%20Parody%20Branch&descAlignY=58&descColor=8ff1e0" alt="Chase's Halloween Heat banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Azeret+Mono&weight=700&size=18&pause=1200&color=8FF1E0&center=true&vCenter=true&width=900&lines=Loot+the+block.;Dodge+No-Face.;Light+the+beacon.;Get+Chase+home." alt="Animated tagline" />
</p>

<p align="center">
  <a href="https://dacameragirl.github.io/Chases_Parody_GTA_Haunt/"><img src="https://img.shields.io/badge/Play-Live%20Site-EA6A3C?style=for-the-badge&logo=githubpages&logoColor=fff" alt="Live site" /></a>
  <a href="https://github.com/DaCameraGirl/Chases_Parody_GTA_Haunt"><img src="https://img.shields.io/badge/View-Repository-141A2A?style=for-the-badge&logo=github&logoColor=fff" alt="Repository" /></a>
  <img src="https://img.shields.io/badge/Engine-Three.js-0B111E?style=for-the-badge&logo=threedotjs&logoColor=fff" alt="Three.js" />
  <img src="https://img.shields.io/badge/Format-Single%20File%20Browser%20Game-3B1531?style=for-the-badge" alt="Single file browser game" />
</p>

<p align="center">
  <img src="./readme-parody-screenshot.png" alt="Chase's Halloween Heat gameplay screenshot" width="960" />
</p>

<p align="center">
  <strong>Covington chaos.</strong> <strong>Cartoon Chase.</strong> <strong>No-Face on your neck.</strong>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0c1120,100:0c1120&height=4&section=header" alt="" />
</p>

> **This repo is the playable preview of the After Dark Edition**, deployed separately so the [original game](https://dacameragirl.github.io/Chases_Parody_GTA_Haunt/) stays untouched. Play the preview at https://dacameragirl.github.io/Chases_Parody_GTA_Haunt_After_Dark_Preview/ .

## The Vibe

This is the loud, stylized, Halloween-parody version of the game: low-poly, dramatic, funny, weird, and built to move fast in a browser.

## After Dark Edition branch

The `after-dark-edition` branch adds a connected haunted carnival district, neon skyline, wet streets, upgraded car lighting, interactive rides, graphics presets, photo mode, and a minimap while retaining the original mission and driving systems. [Play the separate After Dark preview](https://dacameragirl.github.io/Chases_Parody_GTA_Haunt_After_Dark_Preview/). The public `main` deployment remains the original game. See [the edition handoff](AFTER_DARK_HANDOFF.md) and [asset manifest](assets/AFTER_DARK_ASSET_MANIFEST.md) for implementation details and measured test results.

Additional edition controls: `P` enters photo mode, `C` saves a screenshot, and `U` cycles a car's underglow color while driving. Graphics quality can also be changed from the on-screen menu.

## Mission Route

1. Hit `Costume Crypt` and disguise Chase.
2. Break into `Hearse Garage` for the keys.
3. Grab the ward sigil from `Hex Market`.
4. Light the ritual beacon in the middle of the block.
5. Escape back to the safehouse before No-Face shuts the run down.

## What This Branch Does Well

- Keeps the whole game lightweight and easy to tweak.
- Uses one main `index.html` file for rapid changes.
- Lets the parody tone stay front and center.
- Works great for fast gameplay experiments, mission flow, HUD changes, and cartoon-style Chase updates.

## Feature Stack

- `Streetlamps` calm fear and give the route more shape.
- `Candy bombs` stun No-Face.
- `Loot stashes` pay out cash and snacks.
- `Costume Crypt` rotates Chase through Halloween looks.
- `Spooky background loop` starts when the run begins.
- `Shops and pickups` support faster replay loops.
- `Parked cars` are all driveable, hop in for a faster, GTA-style getaway.

## Built With

- One main `index.html` with inline JavaScript and CSS, using Three.js. No build step.
- The After Dark Edition adds `after-dark.js` and Python QA tools under `tools/` and `qa/`.

## Controls

- `WASD` move (on foot) or gas/reverse + steer (in a car)
- `Shift` sprint (on foot) or brake (in a car)
- `Left click` or `Space` throw candy bomb
- `Right drag` orbit camera
- `E` interact with stores, beacon, and safehouse, or get in/out of a car
- `R` restart after win or loss

## Run Local

```powershell
py -3.11 -m http.server 8000
```

Open:

```text
http://127.0.0.1:8000/
```

## GitHub Pages

Live branch URL:

```text
https://dacameragirl.github.io/Chases_Parody_GTA_Haunt/
```

If Pages ever falls over:

1. Open `Settings -> Pages`.
2. Confirm the source is `main` with `/root`, or the repo workflow if you switch to Actions later.
3. Wait for the latest deployment to finish.
4. Reload the live site.

## Branch Purpose

This branch is the parody browser game on purpose. It is not the branch for true GTA-style realism. That realism push lives in the companion repo:

```text
Chases_Halloween_Heat_Realism
```

## Status and license

This is the playable After Dark preview, still in development. Measured test results and remaining work are in [AFTER_DARK_HANDOFF.md](AFTER_DARK_HANDOFF.md). Third-party asset licenses are listed in [assets/THIRD_PARTY_LICENSES.md](assets/THIRD_PARTY_LICENSES.md). This repository has no LICENSE file for its own code, so no license is granted. A family fan project by Angela (DaCameraGirl), built with AI coding assistants.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:120914,50:4d1025,100:b33b47" alt="Footer" />
</p>
