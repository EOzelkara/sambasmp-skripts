<h1 align="center">SambaSMP Skripts</h1>

<p align="center">Thirteen Skript files that run the SambaSMP Minecraft survival server.</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> |
  <a href="README.tr.md">🇹🇷 Türkçe</a> |
  <a href="README.de.md">🇩🇪 Deutsch</a> |
  <a href="README.es.md">🇪🇸 Español</a> |
  <a href="README.ja.md">🇯🇵 日本語</a> |
  <a href="README.ar.md">🇸🇦 العربية</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skript-2.17.1-blue?style=for-the-badge" alt="Skript 2.17.1">
  <img src="https://img.shields.io/badge/Minecraft-1.21.11-green?style=for-the-badge" alt="Minecraft 1.21.11">
  <img src="https://img.shields.io/badge/server-Paper-yellow?style=for-the-badge" alt="Paper server">
  <img src="https://img.shields.io/badge/scripts-13-purple?style=for-the-badge" alt="13 scripts">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-all%20rights%20reserved-red?style=for-the-badge" alt="All rights reserved"></a>
</p>

These scripts add an economy, player market, clans, events and an anti-cheat to a Paper server. They were written for SambaSMP and can be adapted to other servers.

## Features

- **Economy:** money, selling, a menu shop and a player market with orders (`/sell`, `/shop`, `/ah`, `/order`).
- **Community:** clans, bounties, safe trading, teleport requests and ranks (`/klan`, `/bounty`, `/takas`, `/tpa`).
- **Events:** blood moon, airdrops, boss fights, chat games and graves.
- **Anti-cheat:** suspicion points and stepped penalties for spam, auto totem, auto crystal, boat fly, speed and flight.
- **Lobby:** separate inventories for survival and skyblock.
- **Performance:** timed item clean-up and mob limits (`/lag`).

## Installation

Tested with Paper 1.21.11, [Skript](https://github.com/SkriptLang/Skript) 2.17.1 and SkBee 3.25.4; older versions are untested. EssentialsX is needed for temporary bans, a plugin providing `/is` for Skyblock and [SkBee](https://github.com/ShaneBeee/SkBee) for the scoreboard.

```bash
git clone https://github.com/EOzelkara/sambasmp-skripts.git
```

## Usage

Copy the files you want from `skripts/` into `plugins/Skript/scripts/`, then run this on the server:

```bash
/sk reload all
```

Set your own invite link in the `discord` option of `sambasmp.sk`, and check the coordinates in `sambalobi.sk`.

## Project structure

```text
skripts/
  samba_anticheat.sk
  sambaekstra.sk
  sambakit.sk
  sambalobi.sk
  sambamekanik.sk
  sambapazar.sk
  sambashop.sk
  sambasistem.sk
  sambasmp.sk
  sistem.sk
  ayarlar.sk
  optimizasyon.sk
  tabrank.sk
```

## Known limitations

- Try the scripts on a test server first. This collection has no automated tests.
- Messages and most commands are in Turkish.
- The login system is not included, because it stored passwords as plain text. Use a maintained login plugin instead.
- `sambakit.sk` gives the starter kit only after `sambalobi.sk` has set survival mode.

## Credits

Made by Efe. AI tools were used while preparing the project and its documentation. Not affiliated with Mojang or Microsoft.

## License

All rights reserved. You may read the code here, but you may not copy, change, distribute or sell it without written permission. See [LICENSE](LICENSE).
