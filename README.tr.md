<h1 align="center">SambaSMP Skripts</h1>

<p align="center">SambaSMP Minecraft hayatta kalma sunucusunu çalıştıran 13 Skript dosyası.</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> |
  <a href="README.tr.md">🇹🇷 Türkçe</a> |
  <a href="README.de.md">🇩🇪 Deutsch</a> |
  <a href="README.es.md">🇪🇸 Español</a> |
  <a href="README.ja.md">🇯🇵 日本語</a> |
  <a href="README.ar.md">🇸🇦 العربية</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skript-2.14%2B-blue?style=for-the-badge" alt="Skript 2.14+">
  <img src="https://img.shields.io/badge/Minecraft-1.21.5%2B-green?style=for-the-badge" alt="Minecraft 1.21.5+">
  <img src="https://img.shields.io/badge/server-Paper-yellow?style=for-the-badge" alt="Paper server">
  <img src="https://img.shields.io/badge/scripts-13-purple?style=for-the-badge" alt="13 scripts">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-all%20rights%20reserved-red?style=for-the-badge" alt="All rights reserved"></a>
</p>

Bu betikler Paper sunucusuna ekonomi, oyuncu pazarı, klanlar, etkinlikler ve anti-cheat ekler. SambaSMP için yazıldı, başka sunuculara uyarlanabilir.

## Özellikler

- **Ekonomi:** para, satış, menülü market ve siparişli oyuncu pazarı (`/sell`, `/shop`, `/ah`, `/order`).
- **Topluluk:** klan, başa ödül, güvenli takas, ışınlanma isteği ve rütbeler (`/klan`, `/bounty`, `/takas`, `/tpa`).
- **Etkinlikler:** kanlı ay, airdrop, boss savaşı, sohbet oyunları ve mezarlar.
- **Anti-cheat:** spam, auto totem, auto crystal, bot uçurma, hız ve uçma için şüphe puanı ve kademeli ceza.
- **Lobi:** survival ve skyblock için ayrı envanterler.
- **Performans:** zamanlı eşya temizliği ve canlı sınırı (`/lag`).

## Kurulum

Paper 1.21.5 veya üstü, [Skript](https://github.com/SkriptLang/Skript) 2.14 veya üstü ve süreli banlar için EssentialsX gerekir. Skyblock için ayrıca `/is` komutunu sağlayan bir eklenti gerekir. Skor tablosu için [SkBee](https://github.com/ShaneBeee/SkBee) gerekir.

```bash
git clone https://github.com/EOzelkara/sambasmp-skripts.git
```

## Kullanım

İstediğin dosyaları `skripts/` klasöründen `plugins/Skript/scripts/` klasörüne kopyala, sonra sunucuda şunu çalıştır:

```bash
/sk reload all
```

`sambasmp.sk` içindeki `discord` ayarına kendi davet bağlantını yaz ve `sambalobi.sk` içindeki koordinatları kontrol et.

## Proje yapısı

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

## Bilinen sınırlar

- Betikleri önce bir test sunucusunda dene. Bu koleksiyonda otomatik test yok.
- Mesajlar ve komutların çoğu Türkçedir.
- Giriş sistemi dahil değildir, çünkü şifreleri düz metin olarak saklıyordu. Bunun yerine güncel bir giriş eklentisi kullan.
- `sambakit.sk`, başlangıç kitini yalnızca `sambalobi.sk` survival modunu ayarladıktan sonra verir.

## Katkılar ve kaynaklar

Efe tarafından yapıldı. Projenin ve belgelerin hazırlanmasında yapay zekâ araçlarından yararlanıldı. Mojang veya Microsoft ile bağlantılı değildir.

## Lisans

Tüm hakları saklıdır. Kodu burada okuyabilirsin, ancak yazılı izin olmadan kopyalayamaz, değiştiremez, dağıtamaz veya satamazsın. Ayrıntılar: [LICENSE](LICENSE).
