# Configuration

## Files

Everything lives in `plugins/ZNPCsPlus/`:

| Path | |
|---|---|
| `config.yaml` | Main settings (note: `.yaml`, not `.yml`). Created with defaults and comments on first start. |
| `messages.yaml` | Loaded on start but has no settings in this version; plugin messages are not configurable. |
| `data/<id>.yml` | One file per NPC when `storage-type` is `YAML`. |
| `znpcsplus.sqlite` | The database when `storage-type` is `SQLITE`. |
| `skins/` | Skin images for `/npc skin <id> file <name>`. |
| `conversion.log` | Only written if converting 1.x data fails. |

## config.yaml

Reload with `/npc reloadconfig`. Settings marked *restart* are read only when the plugin starts.

| Key | Default | |
|---|---|---|
| `view-distance` | `32` | Default distance in blocks at which NPCs are shown (the `view_distance` property can override it per NPC). *restart* |
| `line-spacing` | `0.3` | Height between hologram lines, in blocks. |
| `check-for-updates` | `true` | Check for new versions and tell players with `znpcsplus.updates`. *restart* |
| `debug-enabled` | `false` | Development only: spawns a test NPC of every type on start. Leave it off. |
| `storage-type` | `YAML` | `YAML`, `SQLITE` or `MYSQL`. *restart* |
| `database-config` | | MySQL connection, only used when `storage-type` is `MYSQL` (see below). |
| `disable-skin-fetcher-warnings` | `false` | Don't log a console warning when a skin can't be fetched. |
| `auto-save-interval` | `300` | Save NPCs every this many seconds. `-1` turns auto-save off. *restart* |
| `look-property-distance` | `10` | Default range in blocks for the `look` property (the `look_distance` property can override it per NPC). *restart* |
| `tab-hide-delay` | `60` | Ticks before a player NPC is removed from the tab list. On 1.19.2 and newer it has almost no effect. Values that are too low can cause problems with player NPCs spawning. |
| `tab-display-name` | `ZNPC[{id}]` | Name used for player NPCs in the tab list. `{id}` is the NPC's entity ID, `{name}` its `display_name` property; PlaceholderAPI placeholders work. |
| `fake-enforce-secure-chat` | `false` | Fake the server's "enforce secure chat" flag to the client, to hide the chat safety popup. |

> **Watch out:** with `auto-save-interval: -1`, NPCs are also **not** saved when the server stops. Save by hand with
> `/npc storage save`.

### database-config

| Key | Default |
|---|---|
| `host` | `localhost` |
| `port` | `3306` |
| `username` | `znpcsplus` |
| `password` | `password` |
| `database-name` | `znpcsplus` |
| `use-ssl` | `false` |

If the chosen storage can't be started (for example, MySQL is unreachable), the plugin logs a warning and falls back
to `YAML`.

## Changing storage type

1. When moving to MySQL, fill in `database-config` first and run `/npc reloadconfig`.
2. Run `/npc storage migrate <from> <to>`, for example `/npc storage migrate YAML MYSQL`. NPCs whose ID already
   exists in the target are skipped (the `force` option does not work in this version, see
   [Commands and Permissions](Commands-and-Permissions#storage-and-import)).
3. Set `storage-type` in `config.yaml` to the new type.
4. Restart the server.

## Importing from other plugins

Put the other plugin's data file at the path below (only the file is read, the other plugin does not need to be running) and run
`/npc storage import <importer>`:

| Importer | Reads |
|---|---|
| `znpcs` | `plugins/ServersNPC/data.json` |
| `znpcsplus_legacy` | `plugins/ZNPCsPlusLegacy/data.json` |
| `citizens` | `plugins/Citizens/saves.yml` |
| `fancynpcs` | `plugins/FancyNpcs/npcs.yml` |

Check the imported NPCs afterwards: not every feature of the other plugins has an equivalent in ZNPCsPlus.
