<h1 align="center">SambaSMP Skripts</h1>

<p align="center">Trece archivos Skript para el servidor de supervivencia SambaSMP.</p>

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

Estos scripts añaden economía, mercado de jugadores, clanes, eventos y un sistema antitrampas a un servidor Paper. Se escribieron para SambaSMP y se pueden adaptar.

## Funciones

- **Economía:** dinero, ventas, tienda con menús y mercado con pedidos (`/sell`, `/shop`, `/ah`, `/order`).
- **Comunidad:** clanes, recompensas, intercambio seguro, teletransporte y rangos (`/klan`, `/bounty`, `/takas`, `/tpa`).
- **Eventos:** luna de sangre, airdrops, jefes, juegos de chat y tumbas.
- **Antitrampas:** puntos de sospecha y sanciones graduales por spam, auto totem, auto crystal, boat fly, velocidad y vuelo.
- **Lobby:** inventarios separados para survival y skyblock.
- **Rendimiento:** limpieza programada y límites de criaturas (`/lag`).

## Instalación

Probado con Paper 1.21.11, [Skript](https://github.com/SkriptLang/Skript) 2.17.1 y SkBee 3.25.4; las versiones anteriores no se han probado. Se necesita EssentialsX para los baneos temporales, un plugin que ofrezca `/is` para Skyblock y [SkBee](https://github.com/ShaneBeee/SkBee) para el marcador.

```bash
git clone https://github.com/EOzelkara/sambasmp-skripts.git
```

## Uso

Copia los archivos que quieras de `skripts/` a `plugins/Skript/scripts/` y ejecuta esto en el servidor:

```bash
/sk reload all
```

Pon tu enlace de invitación en la opción `discord` de `sambasmp.sk` y revisa las coordenadas de `sambalobi.sk`.

## Estructura del proyecto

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

## Limitaciones conocidas

- Pruébalos primero en un servidor de prueba. No hay pruebas automáticas.
- Los mensajes y la mayoría de los comandos están en turco.
- El sistema de inicio de sesión no se incluye porque guardaba las contraseñas en texto plano. Usa un plugin de acceso con mantenimiento.
- `sambakit.sk` entrega el kit inicial solo después de que `sambalobi.sk` active el modo survival.

## Créditos

Creado por Efe. Se usaron herramientas de IA al preparar el proyecto y su documentación. Sin relación con Mojang ni Microsoft.

## Licencia

Todos los derechos reservados. Puedes leer el código aquí, pero no copiarlo, modificarlo, distribuirlo ni venderlo sin permiso por escrito. Consulta [LICENSE](LICENSE).

---

<sub>Esta traducción se hizo de forma automática.</sub>
