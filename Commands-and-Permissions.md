# Commands and Permissions

Everything is done with one command, `/npc`, with the aliases `/znpc`, `/znpcs` and `/npcs`. Running `/npc` (or
`/npc holo`, `/npc action`, `/npc property`, `/npc storage`) without arguments shows a clickable help list in game.

Arguments in `<angle brackets>` are required, `[square brackets]` are optional. `<id>` is the NPC's ID. Commands marked
**player** must be run by a player in game, not from the console.

## Permissions

| Permission | Default | What it does |
|---|---|---|
| `znpcsplus.command.npc` | op | Use `/npc` and all of its subcommands. There are no separate permissions per subcommand. |
| `znpcsplus.updates` | op | Get a message on join when a new version is available (only when `check-for-updates` is on). |
| `znpcsplus.npc.<id>` | op | See an NPC that has the `permission_required` property set to `true`, unless that NPC sets a custom node (see below). |

None of these is declared in `plugin.yml`'s permissions section, so Bukkit treats them as operator-only by default.
Give them to other groups with your permissions plugin.

Two more permission nodes are set per NPC through properties (see [Key properties](#key-properties)):
`premission_required_perm` replaces `znpcsplus.npc.<id>` for that NPC, and `player_knockback_exempt_permission`
makes players with that node immune to the NPC's knockback.

## Managing NPCs

| Command | |
|---|---|
| `/npc create <id> [type]` | **player** Create an NPC at your position. Without a type it is a `player` NPC. |
| `/npc delete <id>` | Delete the NPC. |
| `/npc changeid <old> <new>` | Rename an NPC's ID. |
| `/npc clone <id> <new id>` | **player** Copy an NPC to your position under a new ID. |
| `/npc toggle <id> [enable\|disable]` | Turn an NPC on or off. Without the last argument it flips the current state. |
| `/npc type <id> <type>` | Change the entity type. |
| `/npc list` | List all NPCs with type, world and position, with a click-to-teleport button. |
| `/npc near <radius>` | **player** List NPCs within `<radius>` blocks of you. |
| `/npc version` | Show the plugin version and build. |
| `/npc reloadconfig` | Reload `config.yaml`. Some settings only apply after a restart (see [Configuration](Configuration)). |

The full list of entity types (and which Minecraft versions have them) is on upstream's
[NPC Types](https://github.com/Pyrbu/ZNPCsPlus/wiki/NPC-Types) page; tab completion lists the types the plugin has
registered on your server.

## Position and rotation

| Command | |
|---|---|
| `/npc move <id>` | **player** Move the NPC to your position. |
| `/npc teleport <id>` | **player** Teleport yourself to the NPC. |
| `/npc center <id>` | Move the NPC to the middle of its block (X and Z), keeping its height. |
| `/npc lookatme <id>` | **player** Turn the NPC to face you. |
| `/npc setlocation <id> <x> <y> <z>` | Set exact coordinates. |
| `/npc setrotation <id> <yaw> <pitch>` | Set exact rotation. |

## Skins

`/npc skin <id> <type> [value]` only works on `player` NPCs.

| Type | Example | |
|---|---|---|
| `static` | `/npc skin shop static Notch` | Fetch the skin of that player name once and keep it. |
| `dynamic` | `/npc skin shop dynamic %player_name%` | Resolve the name for each viewer, so it follows skin changes. The name can contain PlaceholderAPI placeholders. |
| `mirror` | `/npc skin shop mirror` | Every player sees the NPC with their own skin. |
| `url` | `/npc skin shop url classic <url>` | Load a skin image from a URL. The variant is `classic` or `slim`. |
| `file` | `/npc skin shop file myskin.png` | Load a skin image from the `plugins/ZNPCsPlus/skins` folder. Tab completion lists the files there. |

`url` and `file` send the image to [MineSkin](https://mineskin.org/) to get a signed skin, so the server needs
internet access for them (as it does for `static` and `dynamic`, which look the skin up online).

## Holograms

Hologram lines are shown above the NPC. Text accepts [MiniMessage](https://docs.advntr.dev/minimessage/format.html)
tags, `&` colour codes and `&#rrggbb` hex colours, and PlaceholderAPI placeholders when it is installed. Use `%blank%`
for an empty line. Line numbers start at **0**.

| Command | |
|---|---|
| `/npc holo add <id> <text>` | Add a text line after the existing lines. |
| `/npc holo set <id> <line> <text>` | Replace a line. |
| `/npc holo insert <id> <line> <text>` | Insert a line at a position. |
| `/npc holo additem <id>` | **player** Add an item line with the item in your hand. |
| `/npc holo setitem <id> <line>` | **player** Replace a line with the item in your hand. |
| `/npc holo insertitem <id> <line>` | **player** Insert an item line with the item in your hand. |
| `/npc holo delete <id> <line>` | Remove a line. |
| `/npc holo info <id>` | Show the hologram's lines. |
| `/npc holo offset <id> <offset>` | Move the hologram up or down, in blocks. Default `0`. |
| `/npc holo refreshdelay <id> <seconds>` | Re-render the lines every `<seconds>` seconds (for placeholders). By default holograms are not refreshed. |

The line spacing is set globally by `line-spacing` in [Configuration](Configuration).

## Click actions

Actions run when a player clicks the NPC. Indexes start at **0**; `/npc action list <id>` shows them.

| Command | |
|---|---|
| `/npc action add <type> <id> <click> <cooldown> <delay> <value>` | Add an action. |
| `/npc action edit <id> <index> <type> <click> <cooldown> <delay> <value>` | Replace an action. |
| `/npc action delete <id> <index>` | Remove one action. |
| `/npc action clear <id>` | Remove all actions. |
| `/npc action list <id>` | List the actions. |

- `<click>`: `ANY_CLICK`, `LEFT_CLICK` or `RIGHT_CLICK`.
- `<cooldown>`: seconds before the same player can trigger this action again (decimals allowed, `0` for none).
- `<delay>`: ticks to wait before running the action.
- `<value>`: the rest of the line.

| Type | Value | `{player}` / `{uuid}` | PlaceholderAPI |
|---|---|---|---|
| `consolecommand` | A command run by the console (no leading `/`) | yes | yes |
| `playercommand` | A command run as the player (no leading `/`) | yes | yes |
| `playerchat` | A chat message sent as the player | yes | no |
| `message` | A message sent to the player | yes | yes |
| `switchserver` | A server name on the proxy (sent over the BungeeCord plugin channel) | no | no |

Example: `/npc action add switchserver lobby_npc RIGHT_CLICK 1 0 bedwars`

## Properties

| Command | |
|---|---|
| `/npc property set <id> <property> <value>` | Set a property. |
| `/npc property remove <id> <property>` | Remove a property that was set, so the default applies again. |

Which properties exist depends on the NPC type and the server version; tab completion only offers the ones that apply.
Item properties (`hand`, `helmet` and so on) take no value: they are set to the item you are holding, or cleared if your hand is empty (**player**).
The complete list is on upstream's [Properties](https://github.com/Pyrbu/ZNPCsPlus/wiki/Properties) page and in
[`EntityPropertyRegistryImpl.java`](https://github.com/BlockStormHU/mc-znpcsplus-fork/blob/2.X/plugin/src/main/java/lol/pyr/znpcsplus/entity/EntityPropertyRegistryImpl.java).

### Key properties

Defaults are from the code. All of these are available on every NPC type unless noted.

| Property | Default | |
|---|---|---|
| `look` | `FIXED` | `FIXED`, `CLOSEST_PLAYER` (turns to the nearest player) or `PER_PLAYER` (every player sees it looking at them) |
| `look_distance` | `look-property-distance` from the config (10) | How close a player must be for `look` to work, in blocks |
| `look_return` | `false` | Turn back to the original rotation when no player is within `look_distance` |
| `view_distance` | `view-distance` from the config (32) | Distance in blocks at which the NPC is shown |
| `permission_required` | `false` | Only players with `znpcsplus.npc.<id>` see the NPC |
| `premission_required_perm` | none | A custom permission node to use instead of `znpcsplus.npc.<id>`. The name really is spelled `premission` in the code. |
| `player_knockback` | `false` | Push players away when they get too close |
| `player_knockback_distance` | `0.4` | Trigger distance, in blocks |
| `player_knockback_horizontal` / `_vertical` | `0.9` / `0.4` | Push strength |
| `player_knockback_cooldown` | `1500` | Minimum time between pushes for one player, in milliseconds |
| `player_knockback_exempt_permission` | none | Players with this permission are not pushed |
| `player_knockback_sound` | `false` | Play a sound on push (`player_knockback_sound_name`, `_volume`, `_pitch`) |
| `fire`, `invisible`, `silent` | off | Entity flags |
| `glow` | off | Glowing outline (1.9 and newer) |
| `display_name` | none | Name used for `{name}` in `tab-display-name` (see [Configuration](Configuration)) |

## Storage and import

| Command | |
|---|---|
| `/npc storage save` | Save all NPCs now. |
| `/npc storage reload` | Reload all NPCs from storage, dropping unsaved changes. |
| `/npc storage import <importer>` | Import NPCs from another plugin's data (see below). |
| `/npc storage migrate <from> <to> [force]` | Copy NPCs between `YAML`, `SQLITE` and `MYSQL`. NPCs whose ID already exists in the target are skipped. |

> **Known issue:** the `force` argument of `migrate` (meant to overwrite NPCs with the same ID) is never applied in
> this version, because the command checks for it after the two storage types have already been read. Remove the
> conflicting NPCs from the target first if you need to overwrite them.

| Importer | Reads |
|---|---|
| `znpcs` | `plugins/ServersNPC/data.json` (the original ZNPCs plugin) |
| `znpcsplus_legacy` | `plugins/ZNPCsPlusLegacy/data.json` (ZNPCsPlus 1.x; normally done automatically on upgrade) |
| `citizens` | `plugins/Citizens/saves.yml` |
| `fancynpcs` | `plugins/FancyNpcs/npcs.yml` |

See [Configuration](Configuration) for the storage settings.
