<p align="center">
  <img src="docs/banner.png" alt="Playbench: remix, test and publish small games" width="100%">
</p>

<h1 align="center">Playbench</h1>

<p align="center">
  <b>An AI studio for small games: remix a ready-made game, test it with bots and publish it</b><br>
  Start from a playable template, tell your AI assistant what to change, watch the result in a live preview, check balance with automated playtests and send the finished game to stores, chats and ad networks.
</p>

<p align="center">
  <a href="#installation"><img src="docs/badges/nodejs.svg" alt="Node.js 22+"></a>
  <a href="LICENSE"><img src="docs/badges/license.svg" alt="License"></a>
  <img src="docs/badges/built-by.svg" alt="Built by Mira Studio">
  <a href="#templates"><img src="docs/badges/templates.svg" alt="25 game templates"></a>
  <img src="docs/badges/windows.svg" alt="Platform: Windows">
</p>

<p align="center">
  <a href="#installation">Quick Start</a> ·
  <a href="#features">Features</a> ·
  <a href="#templates">Templates</a> ·
  <a href="#playtests">Playtests</a> ·
  <a href="#publish">Publish</a> ·
  <a href="#faq">FAQ</a>
</p>

## Installation

You need Windows 10 or 11 and an internet connection. It takes one command; here it is step by step.

**Step 1. Open PowerShell.**
The quickest way: press **Win + R** on your keyboard, type `powershell` in the small window that appears and press **Enter**.
Another way: press **Win + X** and choose **Terminal** from the menu.

**Step 2. Paste the command.**
Copy the line below, then right-click inside the PowerShell window or press **Ctrl + V**:

```powershell
irm https://YOUR-SITE/playbench/install.ps1 | iex
```

**Step 3. Press Enter.**
Wait a little: Playbench downloads, installs and opens on its own in your browser at `http://127.0.0.1:4173`.

From then on, you can launch it from the Start menu, where a **Playbench** shortcut will appear.

## Why you need it

Making a game used to mean months of learning an engine, drawing art, writing code and then working out how to get the result in front of players. Now an AI assistant can write most of the code, but a blank prompt still produces a blank, wobbly game: the controls feel off, the levels are too hard or too easy, and nobody told you the cover image had the wrong shape for the store.

**Playbench** removes the blank page. You begin with a game that already plays well, change it in plain language, and the studio takes care of everything around the game: previews, automated testing, covers, trailers and packaging for each place you want to publish. You make the creative decisions; the boring, error-prone parts are handled for you.

Everything runs on your own computer. Your projects are ordinary folders you can open, copy and back up, and you bring your own AI assistant and your own keys.

## Who it is for

- **Indie developers and hobbyists** who want to ship small games quickly without building a pipeline first.
- **Marketers and ad teams** who need short, interactive 9:16 previews of a game for ad networks.
- **Teachers and student clubs** looking for a friendly way to see how a game is put together and then change it.
- **Studios** that want to try many ideas cheaply: reskin a proven mechanic, test it, and keep only what works.
- **Anyone curious** who has an idea for a small game and a free weekend.

## Features

<a id="templates"></a>

### 25 playable templates
Racing on a neon highway, a pixel fox crossing moonlit rooftops, a match-three board, a voxel tower defence, a stormy boat race, a cyberpunk runner, an orbital shooter, an island action game, a dice roguelite and more. Every template is a complete game with art, controls, sound and translations. Play it first, then open it up.

### Remix in plain language
Describe a change the way you would to a colleague: "make the fox faster and add a golden lantern that gives a double jump". Your assistant edits the game, the studio reloads the preview, and the editor shows exactly which values changed. Sliders for speed, jump height, gravity and more let you fine-tune by hand.

### Re-style without touching the rules
Swap the character, the world, the palette, the music and the interface font while scoring, levels and controls stay exactly as they were. Compare the original and the new look side by side before you apply anything.

### Live preview in two shapes
Switch between 16:9 and 9:16 to see how the game feels on a monitor and on a phone. The preview shows frame rate, a console with what the game is doing, and a play area you can actually control.

<a id="playtests"></a>

### Automated playtests
Send hundreds or thousands of bots through your game with no window at all. The report shows how many finish each level, where players fail, how long a session lasts and which of the logic checks need a look: unreachable checkpoints, soft-locks after respawn, a boost that grows past its cap. Re-run it after every change and see whether the game got better.

### Covers and trailers
Cover images in every size a store asks for and a short gameplay trailer are generated from the game itself, so you are not left with a missing square cover on release day.

<a id="publish"></a>

### Publishing to many places
One screen shows every target with its status: ready, in review, published, or what is missing. Packages are prepared for Telegram, itch.io, TapTap, WeChat, Douyin and QQ mini-game platforms, with each platform's size limits checked before you send anything.

### Playable ads
Turn a game into a 15-second interactive ad in portrait format with an end card and a call to action. Choose the networks, keep an eye on the package size against each network's limit, and keep several variants to compare.

### Bring your own assistant
Playbench works with the AI coding assistants you already use in a terminal or editor. It detects them, links them with one click and exposes a dozen studio tools they can call: list templates, run a playtest, check logic, export a cover and more.

## Screenshots

**Templates**: the library with play, remix and source buttons on every card:

![Templates](docs/01-templates.png)

**Editor**: the assistant on the left, the running game in the middle, tunable values on the right:

![Editor](docs/02-editor.png)

**Re-style**: four looks for the same game, with character, world, palette and music options:

![Re-style](docs/03-restyle.png)

**Playtest report**: 2,000 bots on Neon Lane, completion by level and the logic checks that need attention:

![Playtest](docs/04-playtest.png)

**Publish**: every target with its status, plus the cover, trailer and a pre-flight checklist:

![Publish](docs/05-publish.png)

**Playable ads**: a portrait ad with an end card, the chosen networks and the package size:

![Playable ads](docs/06-playable-ads.png)

**Connections**: linked assistants, the local studio server and your keys:

![Connections](docs/07-connections.png)

## Getting started

1. Open **Templates** and press **Play** on a game that looks fun. Spend a few minutes with it.
2. Press **Remix**. The game opens in the editor with a live preview.
3. Tell your assistant what you want to change, or drag the sliders on the right. Try one small change first, such as a faster character.
4. Open **Re-style** to give the game its own look, then press **Apply style**.
5. Open **Playtests** and run a batch. Read the report, fix anything marked "Check" and run it again.
6. Open **Publish**, connect the places you want and press the publish button. For ads, use **Playable ads** instead.

## FAQ

**Do I need to know how to program?**
No. You can change a game with plain sentences and sliders. If you do program, every project is an ordinary folder with readable source files you can edit in any editor.

**Which AI assistants does it work with?**
Most popular terminal and editor assistants are detected automatically. You can use your own accounts and keys; nothing is sent to anyone except the assistant and model providers you choose.

**Does it need an internet connection?**
Browsing the library works right away. A template downloads its artwork the first time you play or remix it, and a few templates work fully offline. Publishing and AI changes need a connection.

**Can I publish a game I made from a template?**
Yes. You decide what to change and what to publish. Re-style and remix tools exist precisely so the result becomes your own game.

**How realistic are the bots?**
They are simple players that follow goals and try random moves with a fixed seed, so a run can be repeated exactly. They are great at finding impossible jumps, dead ends and wildly uneven difficulty, but they do not replace a few real friends playing your game.

**Where are my projects stored?**
In the projects folder you choose on first launch. Copy it to another computer and your games come with you.

## Technical details

| | |
|---|---|
| Games | HTML5 and Three.js, playable in the browser and in the studio preview |
| Studio | local web application at `http://127.0.0.1:4173` |
| Assistants | any local terminal or editor assistant through a tool interface (12 studio tools) |
| Playtests | headless, seeded bots; level completion, fail rate, session length and logic checks |
| Packaging | per-platform bundles with size and cover checks |
| Ad formats | 9:16 interactive packages, end card, per-network size limits |
| Languages | English by default, translations bundled with each template |
| Storage | plain project folders on disk |
| Platform | Windows 10/11 x64 |

**How a remix works.** Each template carries a short design document that explains its rules and the values that matter. Your assistant reads it first, so it knows what it may change safely. The studio applies the change, reloads the preview, runs the logic checks and shows a readable difference.

**How playtests work.** A batch starts many copies of the game without graphics, each driven by a bot with its own random seed. The studio records every finish, failure and timing, then summarises them per level. Because seeds are stored, any interesting run can be replayed exactly.

## Limitations

- Playbench helps you build small games: mini-games, arcade, puzzle, casual and short 3D experiences. It is not meant for large open-world productions.
- AI changes are only as good as the instruction and the assistant you use; always play the result before publishing.
- Bots find structural problems, not whether a game is fun.
- Some platforms ask for their own accounts, reviews and age ratings, which the studio can prepare for but cannot complete for you.
- Publishing and AI features need an internet connection and your own keys.
