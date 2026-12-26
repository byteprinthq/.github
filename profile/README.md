<p align="center">
  <img src="https://github.com/byteprinthq/.github/raw/main/profile/banner.png" alt="Byteprint, extensions for Pterodactyl v2" width="100%">
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp;&nbsp;
  <a href="https://byteprinthq.github.io/">Website with pictures</a> &nbsp;&nbsp;
  <a href="https://github.com/byteprinthq/byteprint">The tool</a> &nbsp;&nbsp;
  <a href="https://github.com/byteprinthq/roost">The look</a> &nbsp;&nbsp;
  <a href="#extensions">50 extensions</a> &nbsp;&nbsp;
  <a href="https://github.com/byteprinthq/starter">Build your own</a> &nbsp;&nbsp;
  <a href="#بالعربية">العربية</a>
</p>

## What Byteprint is

Byteprint adds things to your **Pterodactyl v2** panel, and takes them away again. One command, `byp`, installs an extension, looks at your panel afterwards, and puts everything back if the panel does not answer any more.

- **50 extensions** for files, worlds, backups, players, plugins, domains, tickets and more, each with its own page and pictures
- **Roost**, a complete new look, with a studio where you press any part of the panel and change it
- **A way back** before every change: `byp undo`
- **A kit for builders**: start, try and pack your own extension
- **Seven languages** in every extension: English, Arabic, German, French, Spanish, Russian and Chinese

It is free. There is no paid part, no advertising and no tracking.

## Install

On the Linux machine your panel is on, installed directly or in Docker:

    curl -fsSL https://github.com/byteprinthq/byteprint/releases/latest/download/install.sh | sh

Then take what you like, with the address of its page or by its name:

    byp install https://github.com/byteprinthq/roost
    byp install saves

| You want | You type |
|---|---|
| Everything, with the arrow keys | `byp` |
| Newer versions | `byp update` |
| The last change gone | `byp undo` |
| An extension gone | `byp remove saves` |
| To know what is wrong | `byp doctor` |

Everything comes from the releases in this organisation. What was tested, and what not yet, stands in the [README of the tool](https://github.com/byteprinthq/byteprint#good-to-know-before-you-start).

## Roost, the look

Every server is a world of its own. The sun is up while it runs, and it is night when it is off.

<a href="https://github.com/byteprinthq/roost"><img src="https://github.com/byteprinthq/roost/raw/main/art/server.webp" alt="A server page in Roost, with a landscape, numbers and the console" width="100%"></a>

**Loupe** is its studio. Your real panel is in the middle. Press something, change it, and save when you like it. Nobody sees it before that.

<a href="https://github.com/byteprinthq/roost"><img src="https://github.com/byteprinthq/roost/raw/main/art/loupe.webp" alt="The studio Loupe: designs on the left, the real panel beside them" width="100%"></a>

Right to left in Arabic, and made for the phone too:

<p align="center"><a href="https://github.com/byteprinthq/roost"><img src="https://github.com/byteprinthq/roost/raw/main/art/arabic.webp" alt="The servers in Arabic, from right to left" width="68%"></a> <a href="https://github.com/byteprinthq/roost"><img src="https://github.com/byteprinthq/roost/raw/main/art/phone.webp" alt="The servers on a phone" width="26%"></a></p>

## Extensions

Each has a repository with a picture of every feature, what it needs, and what it cannot do. All of them are shown in Roost and also work with the look the panel comes with.

### For every server

| | What it does |
|---|---|
| [Files](https://github.com/byteprinthq/files) | Search all files of a server, see what takes the space, fetch files from an address and get earlier versions back. |
| [Trash](https://github.com/byteprinthq/trash) | Deleted files wait in a trash and can be brought back. |
| [Saves](https://github.com/byteprinthq/saves) | See, copy, switch, download, upload and wipe the saves and worlds of game servers, by hand or by plan, with a way back. |
| [Logs](https://github.com/byteprinthq/logs) | Find out why a server does not run: every log in one place, known problems in plain words, and links for helpers without private things. |
| [Console Tools](https://github.com/byteprinthq/commands) | A console you like to use: own buttons for commands, suggestions while you type, search, colours, and a small console on every page. |
| [Config](https://github.com/byteprinthq/config) | The settings files of a game server as clear forms, for Minecraft, Rust, ARK, Palworld and more. |
| [Automation](https://github.com/byteprinthq/automation) | When this happens, do that: rules for a server, put together by choosing. |
| [Planner](https://github.com/byteprinthq/planner) | A calendar of everything that runs by itself on your servers, schedules in plain words, and planned maintenance from the warning to the check. |
| [Templates](https://github.com/byteprinthq/templates) | Save a finished game server as a template, with its settings, plugins and start, and make new servers from it. Passwords and keys stay out. |
| [Backups](https://github.com/byteprinthq/backups-plus) | Encrypted backups that only save what changed, with single files to bring back, a plan and regular checks. |
| [Databases](https://github.com/byteprinthq/databases-plus) | Work with the databases of a server in the panel: look into tables, change rows, run SQL, import, export and copy. |
| [Importer](https://github.com/byteprinthq/importer) | Move a server here from another host: from another panel, SFTP, FTP, an archive or git, with a check at the end. |
| [Alerts](https://github.com/byteprinthq/alerts) | Hear at once when something happens to your server: on Zrzur, by email or at an address of your own. |
| [Hooks](https://github.com/byteprinthq/hooks) | Signed messages to an address of your own for everything that happens on the panel, and an honest address that says whether everything is well. |
| [Apps](https://github.com/byteprinthq/apps) | For bots, websites and programs: code from Git, settings, packages, start file, and why it stopped. |

### Minecraft

| | What it does |
|---|---|
| [Versions](https://github.com/byteprinthq/versions) | Change the software and the version of a Minecraft server in a few clicks, and go back if it goes wrong. |
| [Worlds](https://github.com/byteprinthq/worlds) | See, switch, make, copy, download, upload and clean up the worlds of a Minecraft server, with a way back. |
| [Players](https://github.com/byteprinthq/players) | See and look after the people on a game server: who is on, kick and ban, notes and history. Minecraft and 19 more. |
| [Market](https://github.com/byteprinthq/market) | Find, install, update and remove plugins, mods, modpacks, data packs and resource packs for a server. |
| [Network](https://github.com/byteprinthq/network) | Connect your Minecraft servers behind one Velocity or BungeeCord proxy without editing a file by hand. If you remove it while it is switched on, nothing of it stays. |
| [Server List](https://github.com/byteprinthq/motd) | What people read in their Minecraft server list while your server is off, starts, is stopped for work, installs or is suspended. Joining can wake it. |

### Other games

| | What it does |
|---|---|
| [Tools for ARK](https://github.com/byteprinthq/arktools) | Map, mods, rates, players, wipes and clusters for ARK: Survival Evolved and Ascended servers. |
| [Tools for FiveM](https://github.com/byteprinthq/cfxtools) | Resources, permissions, people and builds of a FiveM or RedM server, without editing files by hand. |
| [Factorio](https://github.com/byteprinthq/factorio) |  |
| [Tools for Rust](https://github.com/byteprinthq/rusttools) | Wipes by plan and at once, plugins, settings, people and quick actions for Rust servers. |
| [Palworld](https://github.com/byteprinthq/palworld) |  |
| [Tools for Satisfactory](https://github.com/byteprinthq/satisfactorytools) | Claim the server, see how it is, keep its saves safe and change its settings, through the game's own API. |
| [Terraria](https://github.com/byteprinthq/terraria) | Everything a Terraria server needs in one place: settings as forms, players and bans, worlds with a way back, mods and plugins, versions and events. |
| [Tools for Project Zomboid](https://github.com/byteprinthq/zomboidtools) | Workshop mods in step, sandbox rules as a form, people, world resets with a way back and restarts for Project Zomboid servers. |

### Sign-in and people

| | What it does |
|---|---|
| [Sign-in](https://github.com/byteprinthq/signin) | People sign in to the panel with an account they already have: Zrzur, Google, GitHub or your own OpenID Connect or OAuth 2 provider. |
| [Sign-up](https://github.com/byteprinthq/signup) | People make their own account: openly, with an invite, from certain e-mail domains, or after an administrator has agreed. |
| [Staff](https://github.com/byteprinthq/staff) | Your helpers get exactly the rights they need, and not one more. Everything they do is written down. |
| [Support](https://github.com/byteprinthq/support) | People ask for help inside the panel, and your team answers there, without a second program. |
| [News](https://github.com/byteprinthq/news) | Tell people about news, planned work and trouble where they look anyway, and show guests on a status page whether a node answers. |
| [Pages](https://github.com/byteprinthq/pages) | Your own pages for the panel: imprint, privacy, terms, rules and help, linked where people look, with agreement when you ask for it. |
| [Zrzur Bot](https://github.com/byteprinthq/zrzurbot) | Look after your game servers from your Zrzur chat server: commands, buttons, live cards and messages when something goes wrong. |
| [Bot Studio](https://github.com/byteprinthq/botstudio) | Build and host bots for Zrzur: from the token to online in a few steps, ready modules with forms, and every error in plain words. |
| [Helper](https://github.com/byteprinthq/helper) | Ask why your server does not start and get an answer that fits it. Repairs are shown first and happen only when you press. |

### For hosts

| | What it does |
|---|---|
| [Plans](https://github.com/byteprinthq/plans) | Decide for each extension which games get it and how much of it. If you remove it, every extension works as it did before. |
| [Fleet](https://github.com/byteprinthq/fleet) | Administrators work on many servers at once: move, resize, start, stop, suspend, with a plan first and a way back. |
| [Insights](https://github.com/byteprinthq/insights) | What servers and nodes used over hours, days and weeks, and what follows from it. |
| [Splitter](https://github.com/byteprinthq/splitter) | People make smaller servers out of one server and share its memory, processor and disk among them, never more than it was given. |
| [Subdomains](https://github.com/byteprinthq/subdomains) | Players join at survival.example.com instead of an address with a port. People choose the name, the DNS records look after themselves. |
| [Web Domains](https://github.com/byteprinthq/proxy) | A map, shop or website of a server gets its own https address. People point their domain to the node, the certificate comes by itself. |
| [Switch Game](https://github.com/byteprinthq/eggs) | Use the same server for another game, and come back to the one before. |
| [Game Library](https://github.com/byteprinthq/library) | Well-known games, ready made: add one with a press instead of hunting for egg files. |
| [Scanner](https://github.com/byteprinthq/scanner) | Finds harmful files on game servers early, says how sure it is and what to do. |
| [Node](https://github.com/byteprinthq/node) | A small program beside Wings that searches, fetches and backs up files for other extensions. |

### Look and language

| | What it does |
|---|---|
| [Roost](https://github.com/byteprinthq/roost) | Every server is a world of its own. A game look for the whole panel, with every colour in your hands. |
| [Seasons](https://github.com/byteprinthq/seasons) | Dress your panel for Ramadan, both Eids, Christmas, New Year and 25 more celebrations, or for the season. The right days come by themselves, and everybody can switch it off. |
| [Languages](https://github.com/byteprinthq/languages) | The whole panel in seven languages, right to left for Arabic, and every text yours to change. |

## Who builds Byteprint

Byteprint is a volunteer project, like [Zrzur](https://zrzur.com), the open-source chat platform it comes from. It was started in December 2026 by the founder of Zrzur, who works on both alongside school and pays the costs personally. It belongs to [zrzur.com](https://zrzur.com). There is no company behind it, no salary and no full-time team.

What this means for you:

- An update, a fix or an answer can take a while. We read every report.
- We do not promise dates we cannot keep. A version comes out when it was tested.
- We say openly what was not tried yet. Every page has a part about its limits.

Thank you to everyone who tries it, reports a problem, corrects a translation or tells a friend. If you want to help with the running costs: [Zrzur on Ko-fi](https://ko-fi.com/zrzur).

## Take part

- **Something does not work?** Open an issue in the repository it belongs to. `byp doctor` tells you what to write.
- **Found a security problem?** Do not open an issue. Follow the [security policy](https://github.com/byteprinthq/.github/blob/main/SECURITY.md).
- **Want to change something?** Read the [guide](https://github.com/byteprinthq/.github/blob/main/CONTRIBUTING.md) first.
- **Want to talk?** Join the [Zrzur server](https://zrzur.cc/zrzur).

## Licence

Everything here belongs to [Zrzur](https://zrzur.com) and comes under its licence, [PolyForm Perimeter 1.0.0](https://github.com/byteprinthq/byteprint/blob/main/LICENSE). You may use Byteprint for free, also on a panel you earn money with, read all of the code and change it for yourself. You may not sell it, sell a changed version, or offer something in its place. The [starter](https://github.com/byteprinthq/starter) is MIT: what you build with it is yours.

Byteprint is an independent project. It is not made or supported by the Pterodactyl project.

## بالعربية

<div dir="rtl" align="right">

### ما هو بايت‌برنت

بايت‌برنت يضيف إلى لوحة **Pterodactyl v2** ما ينقصها، ويزيله متى أردت. أمر واحد هو <code>byp</code> يثبّت الإضافة، ثم يفحص لوحتك، ويعيد كل شيء كما كان إن توقفت اللوحة عن الاستجابة.

- إضافات للملفات والعوالم والنسخ الاحتياطية واللاعبين والنطاقات والتذاكر وغيرها، ولكل منها صفحة وصور
- مظهر كامل جديد اسمه Roost، مع استوديو تضغط فيه على أي جزء من اللوحة وتغيّره
- نقطة رجوع قبل كل تغيير
- سبع لغات، والعربية من اليمين إلى اليسار في كل صفحة

وهو مجاني، بلا أجزاء مدفوعة ولا إعلانات ولا تتبّع.

### من يبني بايت‌برنت

بايت‌برنت مشروع تطوعي مثل [زرزور](https://zrzur.com)، منصة المحادثة مفتوحة المصدر التي خرج منها. بدأه مؤسس زرزور في ديسمبر 2026، ويعمل على المشروعين إلى جانب دراسته، ويتحمّل التكاليف شخصيًا. لا تقف خلفه شركة ولا فريق متفرغ، ولا راتب فيه.

لذلك قد يتأخر أحيانًا تحديث أو إصلاح أو رد، لكننا نقرأ كل بلاغ. ولا نعد بمواعيد لا نستطيع الوفاء بها، ونكتب بوضوح ما لم نجرّبه بعد.

شكرًا لكل من يجرّب المشروع أو يبلّغ عن خطأ أو يصحّح ترجمة أو يخبر صديقًا.

</div>
