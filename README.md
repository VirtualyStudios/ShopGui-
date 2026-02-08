# ⚙️ AxMinions - Plugin de Minecraft

<div align="center">

## 📖 Descripción

Esta es una configuración del plugin de minions "AxMinios". Esta configuración incluye "Español" e "Inglés" gratis. La configuración del plugin "AxMinios" incluye: Ajustes, Idioma, Menús y un menú para comprar estos minions in-game creado con DeluxeMenus y completamente GRATIS sin extras.

---

# ✨ Características Principales

### Tipos de Miniones Disponibles
- **⛏️ Minero** - Extrae bloques de mineral automáticamente
- **🌳 Leñador** - Corta árboles y madera de forma eficiente
- **👨‍🌾 Granjero** - Cosecha cultivos automáticamente
- **🎣 Pescador** - Pesca sin parar en cuerpos de agua
- **🐛 Colector** - Recoge items del suelo circundante
- **🔨 Artesano** - Craftea items automáticamente
- **💰 Vendedor** - Vende items de un contenedor automáticamente
- **⚔️ Cazador** - Derrota mobs cercanos automáticamente

### 🎮 Funcionalidades
- ✅ Sistema de limite de miniones por jugador (configurable)
- ✅ Vinculación a contenedores de almacenamiento
- ✅ Interfaz gráfica amigable con DeluxeMenus
- ✅ Sistema de durabilidad de herramientas
- ✅ Hologramas informativos con advertencias
- ✅ Soporte bilingüe (Inglés/Español)
- ✅ Economía integrada (Vault, PlayerPoints, ShopGUIPlus)
- ✅ Sistema de carga/combustible opcionales
- ✅ Protección contra griefing con permisos

## 🚀 Instalación

### Paso 1: Descargar el Plugin
Descarga `AxMinions.jar` desde BuiltByBit o tu source confiable.

### Paso 2: Colocar los Archivos
```
1. Copia AxMinions.jar → plugins/
2. Copia la carpeta AxMinions/Configution → plugins/AxMinions/
3. Copia la carpeta DeluxeMenus → plugins/
```

### Paso 3: Configuración de Idioma
- Para **ESPAÑOL**: Copia archivos de `AxMinions/Configution/ESP/`
- Para **INGLÉS**: Copia archivos de `AxMinions/Configution/ENG/`

### Paso 4: Reiniciar el Servidor
```
/reload confirm  (o reinicia manualmente)
```

## 📚 Guía de Uso

Edita las variables de venta de los minions en `DeluxeMenus/gui_menus/zMinions/minions.yml`:

```yaml
menu_title: "&0&l| &8ᴢAsᴛʀᴏ Lᴀʙ - ᴍɪɴɪᴏɴs • ᴛɪᴇɴᴅᴀ"
open_commands:
  # Sound
  - "[sound] BLOCK_BARREL_OPEN 0.4 1"

  # Placeholders
  - "[meta] set price.collector INTEGER 1500"
  - "[meta] set price.crafter INTEGER 1500"
  - "[meta] set price.farmer INTEGER 1500"
  - "[meta] set price.fisher INTEGER 1500"
  - "[meta] set price.lumber INTEGER 1500"
  - "[meta] set price.miner INTEGER 1500"
  - "[meta] set price.seller INTEGER 1500"
  - "[meta] set price.slayer INTEGER 1500"

close_commands:
  # Sound
  - "[sound] BLOCK_BARREL_CLOSE 0.4 1"
```


---

## ❤️ Créditos

### Desarrollador
- **zBlackDemon** - Creador y desarrollador de AxMinions
  - [BuiltByBit Profile](https://builtbybit.com/creators/zblackdemon.449710)
  - [Discord Support](https://discord.gg/zRtcFWMPfY)

### Dependencias
- **DeluxeMenus** - Para menús
- **Vault** - Para economía
- **Spigot/Paper** - API del servidor

---

## 🐛 Reporte de Errores

Si encuentras algún problema:

1. **Revisa la configuración** - Asegúrate que esté correcta
2. **Consulta el Discord** - El equipo de soporte está activo
3. **Proporciona información**:
   - Versión de Minecraft
   - Versión del plugin
   - Archivo de log relevante
   - Pasos para reproducir el error

---

## 📞 Soporte

¿Tienes preguntas o problemas?

- 💬 **Discord Oficial**: [Únete aquí](https://discord.gg/zRtcFWMPfY)
- 📝 **BuiltByBit**: [Página del plugin](https://builtbybit.com/creators/zblackdemon.449710)

---

## 📝 Notas Importantes

- Los miniones requieren estar en chunks cargados para trabajar
- La durabilidad de herramientas se consume según el trabajo realizado
- Si `can-break-tools` está deshabilitado, el minión se detiene al romper
- Los permisos pueden otorgar límites diferentes a cada jugador
- Guarda tus datos regularmente (auto-save cada 3 minutos por defecto)

---

<div align="center">
</div>


# ⚙️ AxMinions - Minecraft Add-on

<div align="center">

## 📖 Description

This is a configuration for the "AxMinions" add-on. This configuration includes "Spanish" and "English" for free. The "AxMinions" add-on configuration includes: Settings, Language, Menus, and a menu to purchase these minions in-game, created with DeluxeMenus and completely FREE with no extras.


---

# ✨Main Features

### Available Minion Types
- **⛏️ Miner** - Automatically mines ore blocks
- **🌳 Lumberjack** - Efficiently chops down trees and wood
- **👨‍🌾 Farmer** - Automatically harvests crops
- **🎣 Fisherman** - Continuously fishes in bodies of water
- **🐛 Gatherer** - Collects items from the surrounding ground
- **🔨 Artisan** - Automatically creates items
- **💰 Merchant** - Automatically sells items from a container
- **⚔️ Hunter** - Automatically defeats nearby mobs

### 🎮Features
- ✅ Minion limit system per player (configurable)
- ✅ Binding to storage containers
- ✅ User-friendly graphical interface with DeluxeMenus
- ✅ Tool durability system
- ✅ Informative holograms with warnings
- ✅ Bilingual support (English/Spanish)
- ✅ Integrated economy (Vault, PlayerPoints, ShopGUIPlus)
- ✅ Optional charging/fueling system
- ✅ Duel protection with permissions

## 🚀Installation

### Step 1: Download the plugin
Download `AxMinions.jar` from BuiltByBit or your trusted source.

### Step 2: Place the Files
```
1. Copy AxMinions.jar → plugins/
2. Copy the AxMinions/Configuration folder → plugins/AxMinions/
3. Copy the DeluxeMenus folder → plugins/
```

### Step 3: Language Configuration
- For **SPANISH**: Copy the files from `AxMinions/Configuration/ESP/`
- For **ENGLISH**: Copy the files from `AxMinions/Configuration/ENG/`

### Step 4: Restart the Server
```
/reload confirm (or restart manually)
```

## 📚User Guide

Edit the minion sale variables in `DeluxeMenus/gui_menus/zMinions/minions.yml`:

```yaml
menu_title: "&0&l| &8ᴢAstro Lab - Minions • Shop"
open_commands:
# Sound
- "[sound] BLOCK_BARREL_OPEN 0.4 1"

# Placeholders
- "[meta] set price.collector INTEGER 1500"
- "[meta] set price.artisan INTEGER 1500"
- "[meta] set price.farmer INTEGER 1500"
- "[meta] set price.fisherman INTEGER 1500"
- "[meta] set price.wood INTEGER 1500"
- "[meta] set price.miner INTEGER 1500"
- "[meta] set price.seller INTEGER 1500"
- "[meta] set price.slayer INTEGER 1500"

close_commands:
# Sound
- "[sound] BLOCK_BARREL_CLOSE 0.4 1"
```

---

##❤️Credits

### Developer
- **zBlackDemon** - Creator and developer of AxMinions
- [BuildByBit Profile](https://builtbybit.com/creators/zblackdemon.449710)
- [Discord Support](https://discord.gg/zRtcFWMPfY)

### Dependencies
- **Deluxe Menus** - For menus
- **Vault** - For Economy
- **Spigot/Paper** - Server API

---

## 🐛 Bug Reporting

If you encounter any problems:

1. **Check your settings** - Make sure they are correct
2. **Check the Discord** - The support team is active
3. **Information provided**:
- Minecraft version
- Plugin version
- Relevant log file
- Steps to reproduce the bug

---

## 📞 Support

Do you have questions or problems?

- 💬 **Official Discord**: [Join here](https://discord.gg/zRtcFWMPfY)
- 📝 **BuiltByBit**: [Add-on page](https://builtbybit.com/creators/zblackdemon.449710)

---

## 📝 Important Notes

- Minions need to be on charged chunks to work.
- Tool durability is consumed based on the work done.

- If `can-break-tools` is disabled, the minion will stop breaking.
- Permissions may grant different limits to each player.

- Save your data regularly (auto-save every 3 minutes by default).

---

<div align="center">
</div>
