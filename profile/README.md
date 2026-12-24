<img src="https://raw.githubusercontent.com/byteprinthq/.github/main/profile/logo.png" width="72" height="72" alt="Byteprint">

# Byteprint

Install, update and undo extensions and themes for **Pterodactyl v2** with one command, or build your own. By [Zrzur](https://zrzur.com).

> **Not released yet.** The first version is being tested. The commands below work from the day of the first release.

## Install something

    byp install https://github.com/byteprinthq/saves

`byp` checks the file, saves a way back, installs, and looks at your panel. If the panel is worse afterwards, everything goes back.

| You want | You type |
|---|---|
| Everything, with the arrow keys | `byp` |
| Newer versions | `byp update` |
| The last change gone | `byp undo` |
| An extension gone | `byp remove saves` |
| To know what is wrong | `byp doctor` |

Start with the tool: [byteprint](https://github.com/byteprinthq/byteprint). To build your own: [starter](https://github.com/byteprinthq/starter).

## Extensions

Every one has its own repository with pictures, an explanation and what it cannot do. All speak English, Arabic, German, French, Spanish, Russian and Chinese.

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
| [Backups](https://github.com/byteprinthq/backups-plus) | Encrypted backups that only save what changed, with single files to bring back, a plan and regular checks. |
| [Databases](https://github.com/byteprinthq/databases-plus) | Work with the databases of a server in the panel: look into tables, change rows, run SQL, import, export and copy. |
| [Importer](https://github.com/byteprinthq/importer) | Move a server here from another host: from another panel, SFTP, FTP, an archive or git, with a check at the end. |
| [Alerts](https://github.com/byteprinthq/alerts) | Hear at once when something happens to your server: on Zrzur, by email or at an address of your own. |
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
| [Tools for Rust](https://github.com/byteprinthq/rusttools) | Wipes by plan and at once, plugins, settings, people and quick actions for Rust servers. |
| [Tools for Satisfactory](https://github.com/byteprinthq/satisfactorytools) | Claim the server, see how it is, keep its saves safe and change its settings, through the game's own API. |
| [Tools for Project Zomboid](https://github.com/byteprinthq/zomboidtools) | Workshop mods in step, sandbox rules as a form, people, world resets with a way back and restarts for Project Zomboid servers. |

### Sign-in and people

| | What it does |
|---|---|
| [Sign-in](https://github.com/byteprinthq/signin) | People sign in to the panel with an account they already have: Zrzur, Google, GitHub or your own OpenID Connect or OAuth 2 provider. |
| [Sign-up](https://github.com/byteprinthq/signup) | People make their own account: openly, with an invite, from certain e-mail domains, or after an administrator has agreed. |
| [Staff](https://github.com/byteprinthq/staff) | Your helpers get exactly the rights they need, and not one more. Everything they do is written down. |
| [Support](https://github.com/byteprinthq/support) | People ask for help inside the panel, and your team answers there, without a second program. |
| [News](https://github.com/byteprinthq/news) | Tell people about news, planned work and trouble where they look anyway, and show guests on a status page whether a node answers. |
| [Zrzur Bot](https://github.com/byteprinthq/zrzurbot) | Look after your game servers from your Zrzur chat server: commands, buttons, live cards and messages when something goes wrong. |
| [Helper](https://github.com/byteprinthq/helper) | Ask why your server does not start and get an answer that fits it. Repairs are shown first and happen only when you press. |

### For hosts

| | What it does |
|---|---|
| [Plans](https://github.com/byteprinthq/plans) | Decide for each extension which games get it and how much of it. If you remove it, every extension works as it did before. |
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

## بالعربية

<div dir="rtl">

بايت‌برنت أداة لتثبيت الإضافات والسمات في لوحة Pterodactyl v2 وتحديثها والتراجع عنها بأمر واحد. تفحص الأداة الملف وتحفظ نقطة رجوع قبل كل تغيير، وتعيد لوحتك كما كانت إن ساءت حالها. من فريق زرزور.

</div>

Byteprint is an independent project. It is not made or supported by the Pterodactyl project.
