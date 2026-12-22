<h1 align="center">SambaSMP Skripts</h1>

<p align="center">Dreizehn Skript-Dateien für den Minecraft-Survival-Server SambaSMP.</p>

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

Diese Skripte ergänzen einen Paper-Server um Wirtschaft, Spielermarkt, Clans, Events und Anti-Cheat. Sie wurden für SambaSMP geschrieben und lassen sich anpassen.

## Funktionen

- **Wirtschaft:** Geld, Verkauf, Menü-Shop und Spielermarkt mit Bestellungen (`/sell`, `/shop`, `/ah`, `/order`).
- **Gemeinschaft:** Clans, Kopfgelder, sicherer Handel, Teleportanfragen und Ränge (`/klan`, `/bounty`, `/takas`, `/tpa`).
- **Events:** Blutmond, Airdrops, Bosskämpfe, Chatspiele und Gräber.
- **Anti-Cheat:** Verdachtspunkte und gestufte Strafen für Spam, Auto-Totem, Auto-Crystal, Boat-Fly, Tempo und Fliegen.
- **Lobby:** getrennte Inventare für Survival und Skyblock.
- **Leistung:** zeitgesteuerte Bereinigung und Mob-Grenzen (`/lag`).

## Installation

Getestet mit Paper 1.21.11, [Skript](https://github.com/SkriptLang/Skript) 2.17.1 und SkBee 3.25.4; ältere Versionen sind ungetestet. EssentialsX wird für zeitlich begrenzte Sperren benötigt, ein Plugin mit `/is` für Skyblock und [SkBee](https://github.com/ShaneBeee/SkBee) für das Scoreboard.

```bash
git clone https://github.com/EOzelkara/sambasmp-skripts.git
```

## Verwendung

Gewünschte Dateien aus `skripts/` nach `plugins/Skript/scripts/` kopieren und auf dem Server ausführen:

```bash
/sk reload all
```

In `sambasmp.sk` bei `discord` den eigenen Einladungslink eintragen und die Koordinaten in `sambalobi.sk` prüfen.

## Projektstruktur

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

## Bekannte Einschränkungen

- Zuerst auf einem Testserver ausprobieren. Es gibt keine automatischen Tests.
- Nachrichten und die meisten Befehle sind auf Türkisch.
- Das Anmeldesystem ist nicht enthalten, weil es Passwörter im Klartext speicherte. Stattdessen ein gepflegtes Login-Plugin verwenden.
- `sambakit.sk` gibt das Startpaket erst, nachdem `sambalobi.sk` den Survival-Modus gesetzt hat.

## Mitwirkung und Quellen

Erstellt von Efe. Bei der Vorbereitung des Projekts und der Dokumentation wurden KI-Werkzeuge verwendet. Nicht mit Mojang oder Microsoft verbunden.

## Lizenz

Alle Rechte vorbehalten. Der Code darf hier gelesen, aber ohne schriftliche Erlaubnis nicht kopiert, verändert, verbreitet oder verkauft werden. Siehe [LICENSE](LICENSE).

---

<sub>Diese Übersetzung wurde maschinell erstellt.</sub>
