This section contains documentation regarding themes.
Note that themes are in active development right now and things are subject to change.
We'll try to update these pages as often as possible to reflect updates.

# Installing themes

Themes can be installed by adding a resource pack containing a theme :
![image](https://user-images.githubusercontent.com/8713616/229900497-bb5fceba-410d-4bd3-a16f-7db5b3f36ebf.png)

This will make the theme appear in the SAOUI options, where it can be activated and deactivated at will :
![image](https://user-images.githubusercontent.com/8713616/229900814-850a6300-7f16-4c3a-a671-db1d10a8bf4d.png)


# Authoring themes

## Table of Contents
 * [Theme structure](#theme-structure)
 * [Theme metadata](#theme-metadata)
 * [Theme localization](#theme-localization)
 * [Theme settings](#theme-settings)
 * [Theme HUD](#theme-hud)
 * [Theme screens](#theme-screens)
 * [Tips for local development](#tips-for-local-development)

## Theme structure
**Note : all folders and files should use only lowercase characters, numbers and underscores as is the case with any Minecraft resource pack (AFAIK)**

The basic resource pack structure is the same as for vanilla resource packs : 
```
<pack root folder>
├── assets
│   ├── saoui_hex_new_format
│   └── wip_test_theme
├── pack.mcmeta
└── pack.png
```

In `assets/`, you can have as many folders as you want. Each of these folders will be considered a separate theme namespace similar to a modid (if it contains themes).
Namespaces can contain one or more themes using the following structure : 
```
<namespace root>
├── lang (1)
│   └── en_us.lang
├── sounds (2)
├── sounds.json (2)
├── textures (3)
│   ├── alo
│   ├── ggo
│   ├── hex
│   ├── hex2
│   ├── os
│   ├── sao
│   ├── sao_json
└── themes (4)
    ├── alo
    ├── ggo
    ├── hex
    ├── hex2
    ├── os
    ├── sao
    └── sao_json
```

1. `lang/` contains translation files (just like regular resource packs). See [here](#theme-localization) for theme-specific options.
2. `sounds/` contains custom sounds. Full theme-specific support for this is not yet implemented.
3. `textures/` contains custom texture files. Common practice and support for several customizations currently rely on using one folder per theme, using the theme's identifier.
4. `themes/` contains the main theme customization files like [metadata](#theme-metadata) and [settings](#theme-settings).

```
themes
├── alo
│   ├── hud.xml
│   └── style.css
├── ggo
│   ├── hud.xml
│   └── style.css
├── hex
│   ├── hud.xml
│   └── style.css
├── hex2
│   ├── hud.xml
│   ├── settings.json
│   └── style.css
├── os
│   ├── hud.xml
│   └── style.css
├── sao
│   ├── hud-schema.xsd
│   ├── hud.xml
│   └── style.css
└── sao_json
    ├── hud.json
    └── style.css
```

## Theme metadata

 (TODO)

## Theme localization

 (TODO)

## Theme settings

 (TODO)

## Theme HUD

 (TODO)

## Theme screens

 (TODO)

## Tips for local development

 (TODO)
