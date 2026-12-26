# lumen-assets

Images the Lumen Glass app loads over the network (jsDelivr, pinned by tag).

| Folder | What |
|---|---|
| `wallpapers/themes`, `wallpapers/ios` | Wallpapers |
| `glass/pirate`, `glass/xmas`, `glass/thor` | Scenes behind the glass widgets |
| `control/<style>/` | Control panel art: `bg`, `backdrop`, `cover`, `preview`; `tiles/` holds the buttons |
| `premium/{covers,xmas,rewards,misc}` | Premium banner stickers |
| `themes` | One picture per theme card (wallpaper, widgets, icons and dock at 09:41), 540x837 (webp q80, about 35 KB each); the Themes tab shows it instead of building the screen |
| `icon_packs` | One picture per icon pack card (its ten sample tiles, webp with transparency); the Icons tab shows it |
| `icons/originals` | The 40 original app icons an icon pack is made for |
| `icons/velvet` | Christmas Red icon pack: the 40 velvet and gold app tiles and a blank tile (lossless webp, 250 px) |
| `icons/blackglass` | Black Glass icon pack: 50 apps and a blank tile, dark and light (`bg_l_*`), 192 px webp; source sheets in `source/blackglass` |
| `labels` | The NEW ribbon |
| `xmas_icons` | Christmas app icons (onboarding phone mock) |
| `flags` | Language flags (language screen) |
| `fonts/<family>` | The widget fonts (loaded at run time; their licences stay in the app) |
| `source/xmas/<category>` | Original Christmas art (not loaded by the app) |

The app maps its own `assets/...` paths to these with `assets/remote_map.json`. After moving or adding a file: re-run the
sync, push, tag a new version, and bump the tag in `lib/core/lumen_assets.dart`.
