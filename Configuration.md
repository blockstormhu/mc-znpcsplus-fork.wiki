# Configuration

## Files

Everything lives in `plugins/ZNPCsPlus/`:

| Path | |
|---|---|
| `config.yaml` | Main settings (note: `.yaml`, not `.yml`). Created with defaults and comments on first start. |
| `messages.yaml` | Loaded on start but has no settings in this version; plugin messages are not configurable. |
| `data/<id>.yml` | One file per NPC when `storage-type` is `YAML`. |
| `znpcsplus.sqlite` | The database when `storage-type` is `SQLITE`. |
| `skins/` | Skin images for `/npc skin <id> <type>` with the type `file`: PNG pictures up to 1 MB. |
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

If the chosen storage can't be opened when the server starts (for example, MySQL is unreachable), the plugin writes the
reason to the console and turns itself off. Nothing is changed. Fix the problem and restart the server. Upstream falls
back to `YAML` instead.

## Changing storage type

1. When moving to MySQL, fill in `database-config` first and run `/npc reloadconfig`.
2. Run `/npc storage migrate <from> <to>`, for example `/npc storage migrate YAML MYSQL`. NPCs whose ID already
   exists in the target are skipped. Add `true` to the end of the command to overwrite them.
3. Set `storage-type` in `config.yaml` to the new type.
4. Restart the server.

## NPCs that can't be loaded

If a file or a database row can't be read, the plugin writes the reason to the console and loads the other NPCs. The
broken one stays as it is: it is not saved over, and its ID can't be used for a new NPC. Fix it by hand, then run
`/npc storage reload`.

MySQL usually sees no difference between letters with and without accents. If there is an NPC called `árus`, a second one
called `arus` can't be saved there. The console tells you to use a different ID.

## Importing from other plugins

Put the other plugin's data file at the path below (only the file is read, the other plugin does not need to be running) and run
`/npc storage import <importer>`:

| Importer | Reads |
|---|---|
| `znpcs` | `plugins/ServersNPC/data.json` |
| `znpcsplus_legacy` | `plugins/ZNPCsPlusLegacy/data.json` |
| `citizens` | `plugins/Citizens/saves.yml` |
| `fancynpcs` | `plugins/FancyNpcs/npcs.yml` |

NPCs whose ID already exists are skipped, and one that can't be read doesn't stop the rest.

Check the imported NPCs afterwards: not every feature of the other plugins has an equivalent in ZNPCsPlus.
